# Claude Code MCP & 权限系统深度指南

> 深度分析 Model Context Protocol 集成、权限管理架构和服务层设计

---

## 目录

1. [MCP 集成完全指南](#mcp-集成完全指南)
2. [权限管理详解](#权限管理详解)
3. [服务层架构](#服务层架构)
4. [状态管理详解](#状态管理详解)
5. [API 集成与错误处理](#api-集成与错误处理)

---

## MCP 集成完全指南

### 什么是 MCP？

Model Context Protocol (MCP) 是 Anthropic 的标准协议，允许外部服务（Python、Node.js、Go、Rust 等）通过标准接口与 Claude 通信：

```
外部工具 (Python/Node.js/Go/Rust)
    ├─ 实现 MCP Server
    ├─ 定义 tools (JSON Schema)
    ├─ 定义 resources (只读数据源)
    ├─ 定义 prompts (可重用提示词片段)
    └─ 实现 methods: call_tool, read_resource, etc.
    ├─ stdio 交互 (JSON-RPC 2.0)
    └─ HTTP 交互 (可选)
         ↓
Claude Code MCP Client
    ├─ src/services/mcp/client.ts
    ├─ src/services/mcp/protocol.ts (protocol impl)
    ├─ src/services/mcp/server.ts (server connections)
    └─ src/bridge/codeSessionApi.ts (IDE Bridge)
         ↓
Claude Code 内部
    ├─ AppState.mcpClients (活跃连接)
    ├─ AppState.mcpTools (已注册工具)
    ├─ AppState.mcpResources (可用资源)
    └─ MCPTool 包装类
         ↓
Claude API
    └─ 像普通工具一样调用 MCP 工具
```

### MCP 配置

MCP 服务器在 `config.json` 中配置：

```json
{
  "mcp_servers": {
    "web_search": {
      "command": "npx",
      "args": ["@anthropic-ai/mcp-server-web-search"],
      "description": "网络搜索 MCP",
      "env": {
        "LOG_LEVEL": "debug"
      }
    },
    "file_server": {
      "command": "python3",
      "args": ["/path/to/file_server.py"],
      "description": "项目文件系统访问",
      "cwd": "/path/to/project"
    },
    "github_api": {
      "command": "node",
      "args": ["/path/to/github_mcp.js"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"  // 支持环保变量
      }
    }
  }
}
```

### MCP 连接生命周期

```typescript
// src/services/mcp/client.ts

class MCPClient {
  // 连接状态机
  state: 'disconnected' | 'connecting' | 'connected' | 'failed' | 'reconnecting'
  
  async connect(serverConfig: MCPServerConfig) {
    1. 前置检查
       ├─ 验证配置有效性
       ├─ 检查命令存在性
       └─ 验证权限
    
    2. 启动进程
       ├─ spawn(command, args, options)
       ├─ 连接 stdio
       └─ timeout 保护
    
    3. 协议握手
       ├─ 发送 initialize request
       │  {
       │    "jsonrpc": "2.0",
       │    "method": "initialize",
       │    "params": {
       │      "protocolVersion": "2024-11-05",
       │      "capabilities": { ... },
       │      "clientInfo": { "name": "claude-code", "version": "x.y.z" }
       │    }
       │  }
       │
       └─ 获取初始化响应
          {
            "result": {
              "protocolVersion": "2024-11-05",
              "capabilities": {
                "tools": { },
                "resources": { },
                "prompts": { }
              },
              "serverInfo": { ... }
            }
          }
    
    4. 获取能力
       ├─ 如果支持 tools → list_tools()
       ├─ 如果支持 resources → list_resources()
       └─ 如果支持 prompts → list_prompts()
    
    5. 状态转换
       └─ state = 'connected'
    
    6. 错误恢复
       ├─ 连接失败 → 重试 (exponential backoff)
       ├─ 握手失败 → 报错，标记不兼容
       └─ 运行时错误 → 自动重连
  }
  
  // 工具调用
  async callTool(toolName: string, input: unknown) {
    1. 验证工具存在
    2. 构建请求
       {
         "jsonrpc": "2.0",
         "method": "tools/call",
         "params": {
           "name": toolName,
           "arguments": input
         }
       }
    3. 发送请求
    4. 等待响应 (timeout ~30s)
    5. 返回结果
       {
         "content": [ ... ],
         "isError": false
       }
  }
  
  // 资源访问 (只读)
  async readResource(uri: string) {
    // resources:// URI 格式
    // 例: resources://github.com/file_contents?repo=...&path=...
    
    const response = await sendRequest({
      method: 'resources/read',
      params: { uri }
    })
    
    return response.contents  // 字符串或二进制
  }
  
  // 获取提示词模板
  async listPrompts() {
    const response = await sendRequest({
      method: 'prompts/list'
    })
    
    return response.prompts  // PromptTemplate[]
  }
  
  // 重连逻辑
  reconnect() {
    state = 'reconnecting'
    const delay = exponentialBackoff(attemptCount)
    setTimeout(() => connect(), delay)
  }
  
  // 清理资源
  async disconnect() {
    process.kill()
    state = 'disconnected'
    cleanup()
  }
}
```

### MCP 工具转换为 Claude Code Tool

```typescript
// 当 MCP 工具被集成时，自动转换为 Claude Code Tool

interface MCPTool extends Tool {
  name: string                    // 来自 MCP tool 的名字
  description: string             // 来自 MCP tool 的描述
  inputSchema: JSONSchema          // 来自 MCP tool 的输入 schema
  
  // MCP 特定的
  mcpServerId: string             // 连接的 MCP client ID
  mcpServerInfo: MCPServerInfo
  
  // Handler 实现：调用 MCP
  async handler(input: unknown, context: ToolUseContext) {
    try {
      const client = context.mcpClients.get(this.mcpServerId)
      if (!client) {
        throw new Error(`MCP server ${this.mcpServerId} 未连接`)
      }
      
      const result = await client.callTool(this.name, input)
      
      return {
        type: 'success',
        output: formatMCPResult(result),
        usage: calculateUsage(result)  // 可能有 token 成本
      }
    } catch (error) {
      return {
        type: 'error',
        error: error.message
      }
    }
  }
}

// 格式化 MCP 结果为字符串或对象
function formatMCPResult(result: MCPResult): string | object {
  if (result.isError) {
    return {
      error: true,
      message: result.content[0]?.text
    }
  }
  
  // 处理多种内容类型
  const content = result.content[0]
  
  switch (content.type) {
    case 'text':
      return content.text
    
    case 'image':
      return {
        type: 'image',
        mimeType: content.mimeType,
        data: content.data  // base64
      }
    
    case 'resource':
      return {
        type: 'resource',
        uri: content.uri,
        mimeType: content.mimeType
      }
    
    default:
      return content
  }
}
```

### MCP 资源与提示词

#### 资源 (Resources)

```
resources:// 协议的只读数据源

例子:
├─ resources://git/commit?hash=abc123
│  └─ 返回特定 commit 的内容
│
├─ resources://github.com/file?repo=owner/repo&path=README.md
│  └─ 返回 GitHub 文件内容
│
├─ resources://database?query=SELECT%20...
│  └─ 返回数据库查询结果
│
└─ resources://internal/knowledge_base?q=...
   └─ 返回知识库条目

Claude Code 中的集成:

AppState.mcpResources
  ├─ 每个已连接 MCP 的资源列表
  ├─ 缓存已读资源内容
  └─ 支持 @ 符号快速引用

在消息中:
  用户: "@resources://github/file?..."
  → Claude Code 自动 readResource()
  → 内容包含在上下文中
```

#### 提示词模板 (Prompts)

```
MCP 提供的可重用提示词片段

例子:
├─ 代码审查提示词模板
├─ 性能分析提示词模板
├─ 文档生成提示词模板
└─ 测试编写提示词模板

使用方式:
  用户: /use_prompt code_review
  → Claude Code 调用 prompts/getPrompt({"name": "code_review"})
  → 获取参数化模板
  → 填充用户参数
  → 注入系统提示词

动态加载:
  AppState.mcpPrompts
    ├─ 定期列表 MCP 提示词
    ├─ 融合到 /skills 中
    └─ 支持 Tab 完成
```

### MCP 错误处理与重试

```typescript
// MCP 特定的错误场景

class MCPError extends Error {
  type: 'connection' | 'timeout' | 'protocol' | 'tool_error' | 'server_error'
  retryable: boolean
  delay: number  // 建议重试延迟
}

// 错误分类与恢复

function getMCPErrorRecovery(error: MCPError): RecoveryStrategy {
  switch (error.type) {
    case 'connection':
      // MCP 服务器进程崩溃或无法启动
      return {
        action: 'reconnect',
        maxAttempts: 3,
        delay: exponentialBackoff
      }
    
    case 'timeout':
      // 工具调用超时
      return {
        action: 'retry',
        maxAttempts: 2,
        delay: 5000
      }
    
    case 'protocol':
      // 协议不兼容
      return {
        action: 'mark_incompatible',
        message: 'MCP 服务器不兼容，禁用此连接'
      }
    
    case 'tool_error':
      // 工具执行失败（但 MCP 响应正确）
      return {
        action: 'user_feedback',
        message: error.message
      }
    
    case 'server_error':
      // MCP 服务器内部错误
      return {
        action: 'reconnect_and_retry',
        message: '服务器内部错误，尝试重连'
      }
  }
}
```

### MCP 性能优化

```typescript
// MCP 工具缓存和批处理

type MCPCacheStrategy = {
  // 1. 结果缓存
  ttl: number              // 缓存有效期（ms）
  keyFn: (input) => string  // 缓存键生成
  
  // 2. 批处理
  batchSize: number
  batchDelayMs: number
  
  // 3. 连接池
  maxConnections: number
  connectionTimeout: number
  
  // 4. 速率限制
  requestsPerSecond: number
  burstSize: number
}

// 示例配置
mcp_optimization = {
  web_search: {
    ttl: 3600000,  // 1 小时
    requestsPerSecond: 10,
    batchSize: 5
  }
}

// 缓存实现
async function callToolWithCache(toolName, input, strategy) {
  // 生成缓存键
  const cacheKey = strategy.keyFn(input)
  
  // 检查缓存
  const cached = mcpCache.get(cacheKey)
  if (cached && !expired(cached)) {
    return cached.value
  }
  
  // 速率限制
  await rateLimiter.acquire(strategy.requestsPerSecond)
  
  // 调用 MCP
  const result = await mcpClient.callTool(toolName, input)
  
  // 缓存结果
  mcpCache.set(cacheKey, { value: result, timestamp: now() })
  
  return result
}
```

---

## 权限管理详解

### 权限架构全景

```
权限决策树

  用户请求执行工具
       ↓
  [1] 工具权限规则引擎
       ├─ always_deny 规则检查
       │  └─ 匹配 → 立即拒绝
       │
       ├─ always_allow 规则检查
       │  └─ 匹配 → 立即允许
       │
       └─ 其他规则 → [2]
       ↓
  [2] 权限模式决策
       ├─ default 模式
       │  └─ 询问用户确认
       │
       ├─ auto 模式
       │  ├─ 危险度分类 (ML)
       │  ├─ 高危 → 拒绝
       │  ├─ 低风险 → 允许
       │  └─ 不确定 → 询问
       │
       ├─ bypass 模式
       │  └─ 直接允许
       │
       └─ custom 模式
          └─ 应用自定义规则 → [3]
       ↓
  [3] 权限钩子 (hooks)
       ├─ 用户自定义脚本
       ├─ 返回 allow/deny/ask
       └─ 覆盖模式决策
       ↓
  [4] 最终决定
       ├─ allow → 执行工具
       ├─ deny → 返回权限错误
       └─ ask → 显示确认对话框
            ├─ 用户同意 → 执行
            └─ 用户拒绝 → 返回拒绝
```

### 危险工具识别

```typescript
// src/utils/permissions/dangerousTools.ts

const DANGEROUS_TOOLS = {
  'bash': {
    severity: 'CRITICAL',
    patterns: [
      /\brm\s+-rf/,           // rm -rf
      /\bsudo\b/,             // sudo
      /\bkill\b/,             // kill
      /\bchmod\b/,            // chmod
      /\bmkfs/,               // mkfs
      /\bdd\b/,               // dd
      /\b>(>)?\s*\/dev\/null/, // 输出重定向到 null
      /\b\|\s*sh\b/,          // pipe to sh
      /`[^`]*\$\(/,           // 命令替换
    ],
    description: '可发起危险系统命令'
  },
  
  'file_edit': {
    severity: 'HIGH',
    patterns: [
      {
        path: /\/etc\//,
        description: '系统配置文件'
      },
      {
        path: /\.ssh\/|\.aws\/|\.git\/config/,
        description: '认证或 VCS 配置'
      },
      {
        path: /(package\.json|setup\.py|Dockerfile)$/,
        description: '项目配置文件'
      }
    ]
  },
  
  'bash': {
    severity: 'HIGH',
    patterns: [
      /\bcurl\b.*\|\s*bash/,    // curl | bash
      /\bwget\b.*-O\s*-\s*\|\s*bash/, // wget pipe
      /exec\s+/,                // exec
    ]
  }
}

// 危险度评分
function assessToolDangerousness(
  toolUse: ToolUseBlock,
  dangerousTools: DangerousToolsMap
): {
  severity: 'CRITICAL' | 'HIGH' | 'MEDIUM' | 'LOW'
  riskFactors: string[]
  score: number  // 0-100
} {
  const tool = dangerousTools[toolUse.name]
  if (!tool) {
    return {
      severity: 'LOW',
      riskFactors: [],
      score: 0
    }
  }
  
  // 匹配危险模式
  const matchedPatterns = []
  for (const pattern of tool.patterns) {
    if (typeof pattern === 'string') {
      if (pattern.test(JSON.stringify(toolUse.input))) {
        matchedPatterns.push(pattern.source)
      }
    } else if (pattern.path) {
      if (pattern.path.test(toolUse.input.path)) {
        matchedPatterns.push(pattern.description)
      }
    }
  }
  
  // 计算得分
  const baseScore = severityToScore(tool.severity)
  const score = Math.min(100, baseScore + matchedPatterns.length * 10)
  
  return {
    severity: tool.severity,
    riskFactors: matchedPatterns,
    score
  }
}

// 分类阈值
const DANGER_THRESHOLDS = {
  'CRITICAL': 90,  // 需要总是拒绝或询问
  'HIGH': 70,
  'MEDIUM': 50,
  'LOW': 20
}
```

### 钩子系统 (Hooks)

```typescript
// 用户可自定义的权限逻辑

// ~/.claude/hooks/tool-permissions.js

module.exports = {
  // 工具执行前钩子
  beforeToolCall: async (toolUse, context) => {
    const { tool, input } = toolUse
    
    // 示例：禁止编辑敏感文件
    if (tool === 'file_edit' && input.path.includes('credentials')) {
      return {
        decision: 'deny',
        reason: '敏感文件不能编辑'
      }
    }
    
    // 示例：bash 命令需要额外确认
    if (tool === 'bash' && input.command.includes('rm')) {
      return {
        decision: 'ask',
        message: '你正在执行 rm 命令，继续吗？'
      }
    }
    
    // 默认：不干涉
    return { decision: 'proceed' }
  },
  
  // 工具执行后钩子
  afterToolCall: async (toolUse, result, context) => {
    // 例：日志记录
    console.log(`Executed: ${toolUse.tool}`)
  },
  
  // 权限被拒绝时
  onPermissionDenied: async (toolUse, context) => {
    // 例：通知用户
    console.warn(`Permission denied for: ${toolUse.tool}`)
  }
}

// 实现
async function executeWithHooks(toolUse, context) {
  // 加载钩子
  const hooks = await loadHooks()
  
  // 执行前钩子
  if (hooks.beforeToolCall) {
    const result = await hooks.beforeToolCall(toolUse, context)
    if (result.decision === 'deny') {
      return { type: 'error', error: result.reason }
    }
    if (result.decision === 'ask') {
      // 显示确认对话
      const confirmed = await askUser(result.message)
      if (!confirmed) {
        return { type: 'error', error: '用户拒绝' }
      }
    }
  }
  
  // 执行工具
  const toolResult = await tool.handler(toolUse.input, context)
  
  // 执行后钩子
  if (hooks.afterToolCall) {
    await hooks.afterToolCall(toolUse, toolResult, context)
  }
  
  return toolResult
}
```

### 权限规则配置

```json
{
  "tool_permissions": {
    "mode": "auto",
    
    "rules": {
      "always_allow": [
        {
          "tool": "*",
          "paths": ["src/**", "tests/**"],
          "mode": "always"
        },
        {
          "tool": "file_read",
          "description": "总是允许读取"
        }
      ],
      
      "always_deny": [
        {
          "tool": "bash",
          "commands": ["rm -rf /", "sudo", "kill -9"],
          "reason": "危险命令"
        },
        {
          "tool": "file_edit",
          "paths": [".env*", "credentials*"],
          "reason": "敏感文件"
        }
      ],
      
      "always_ask": [
        {
          "tool": "bash",
          "patterns": ["^sudo", "^git push --force"],
          "reason": "这是一个关键操作"
        }
      ]
    },
    
    "default_mode": "auto",
    "auto_mode_confidence_threshold": 0.85,
    
    "hooks": {
      "enabled": true,
      "path": "~/.claude/hooks/tool-permissions.js"
    }
  }
}
```

---

## 服务层架构

### 服务注册表

```
src/services/ 包含 18+ 主要服务类别
├─ api/                    # Claude API 包装
│  ├─ claude.ts           # 主 API 接口
│  ├─ errors.ts           # 错误类型
│  └─ streaming.ts        # 流式处理
│
├─ compact/               # 上下文压缩
│  ├─ compact.ts          # 主压缩逻辑
│  ├─ snippets.ts         # 消息片段化
│  └─ hooks.ts            # 压缩中间件
│
├─ lsp/                   # 语言服务器协议
│  ├─ lsp.ts              # LSP 客户端
│  ├─ providers/          # Go to Definition, Hover, etc.
│  └─ cache.ts            # 符号缓存
│
├─ mcp/                   # Model Context Protocol
│  ├─ client.ts           # MCP 客户端
│  ├─ protocol.ts         # 协议实现
│  └─ server.ts           # 连接管理
│
├─ plugins/               # 插件管理
│  ├─ loader.ts           # 插件加载器
│  ├─ validator.ts        # 插件验证
│  └─ registry.ts         # 插件注册表
│
├─ tokenEstimation/       # Token 计算
│  ├─ estimator.ts        # Token 估计器
│  └─ cache.ts            # 本地 tokenizer 缓存
│
├─ tools/                 # 工具管理
│  ├─ registry.ts         # 工具注册表
│  ├─ handler.ts          # 工具执行
│  └─ permissions.ts      # 权限检查
│
├─ SessionMemory/         # 会话级持久存储
│  ├─ Memory.ts           # 内存数据库
│  ├─ persistence.ts      # 磁盘同步
│  └─ migration.ts        # 升级迁移
│
├─ analytics/             # 分析与遥测
│  ├─ tracking.ts         # 事件追踪
│  ├─ growthBook.ts       # AB 测试
│  └─ metrics.ts          # 性能指标
│
├─ policyLimits/          # 企业政策
│  ├─ enforcer.ts         # 政策执行
│  └─ limits.ts           # 限制定义
│
└─ ...更多服务
```

### API 服务详解 (claude.ts)

```typescript
// src/services/api/claude.ts - 核心 API 交互

class ClaudeAPIService {
  // 配置
  baseUrl = 'https://api.anthropic.com/v1'
  model = 'claude-3-5-sonnet-20241022'
  
  // 缓存与优化
  private promptCacheEnabled = true
  private thinkingEnabled = false
  private budgetTokens = 50000
  
  /**
   * 主要 API 调用方法
   */
  async queryModelWithStreaming(
    messages: ContentBlockParam[],
    systemPrompt: SystemPromptConfig,
    tools: Tool[],
    options: APIOptions
  ): Promise<APIResponse> {
    
    // 1. 系统提示词准备
    const systemBlocks = await assembleSystemPrompt(
      systemPrompt,
      this.promptCacheEnabled
    )
    
    // 核心: prompt cache 分割
    // 在 SYSTEM_PROMPT_DYNAMIC_BOUNDARY 处分割
    // → 静态部分 (缓存) + 动态部分
    
    // 2. JSON Schema 转换
    const toolSchema = tools.map(t => ({
      name: t.name,
      description: t.description,
      input_schema: t.inputSchema
    }))
    
    // 3. 构建请求
    const request = {
      model: this.model,
      max_tokens: options.maxTokens || 4096,
      system: systemBlocks,
      tools: toolSchema.length > 0 ? toolSchema : undefined,
      messages: messages,
      
      // Beta 特性
      thinking: this.thinkingEnabled ? {
        type: 'enabled',
        budget_tokens: this.budgetTokens
      } : undefined,
      
      betas: [
        'interleaved-thinking-2025-05-14',
        'prompt-caching-2024-07-16',
        'pdfs-2024-09-25'  // PDF 支持
      ]
    }
    
    // 4. 流式调用
    const stream = this.client.messages.create({
      ...request,
      stream: true
    })
    
    // 5. 流处理
    let response = {
      stopReason: null,
      content: [],
      usage: null
    }
    
    for await (const event of stream) {
      switch (event.type) {
        case 'content_block_start':
          response.content.push({
            type: event.content_block.type,
            text: '',
            thinking: ''
          })
          break
        
        case 'content_block_delta':
          const block = response.content[response.content.length - 1]
          if (event.delta.type === 'text_delta') {
            block.text += event.delta.text
          } else if (event.delta.type === 'thinking_delta') {
            block.thinking += event.delta.thinking
          } else if (event.delta.type === 'input_json_delta') {
            block.toolCall += event.delta.partial_json
          }
          break
        
        case 'message_delta':
          response.stopReason = event.delta.stop_reason
          response.usage = event.usage  // final usage
          break
      }
      
      // 实时产出回调
      if (options.onProgress) {
        options.onProgress(event)
      }
    }
    
    return response
  }
  
  /**
   * Prompt Caching 优化
   */
  private async assembleSystemPrompt(
    config: SystemPromptConfig,
    cacheEnabled: boolean
  ): Promise<SystemPromptBlock[]> {
    
    // 获取所有提示词段
    const sections = await getSystemPromptSections(config)
    
    // 分割请求
    return sections.map((section, idx) => {
      const isDynamic = section.mtime > this.lastCompileTime
      
      return {
        type: 'text',
        text: section.content,
        
        // 缓存策略
        cache_control:
          cacheEnabled && !isDynamic
            ? { type: 'ephemeral' }  // 缓存此块
            : undefined
      }
    })
  }
  
  /**
   * Thinking 支持（推理预算）
   */
  async queryWithThinking(
    messages: Message[],
    systemPrompt: string,
    thinkingBudget: number = 10000
  ): Promise<{
    thinkingOutput: string
    responseOutput: string
    thinkingTokens: number
  }> {
    
    const response = await this.queryModelWithStreaming(
      messages,
      systemPrompt,
      [],
      {
        thinking: {
          enabled: true,
          budgetTokens: thinkingBudget
        }
      }
    )
    
    // 分离 thinking 和 response
    let thinkingOutput = ''
    let responseOutput = ''
    
    for (const block of response.content) {
      if (block.type === 'thinking') {
        thinkingOutput += block.thinking
      } else if (block.type === 'text') {
        responseOutput += block.text
      }
    }
    
    return {
      thinkingOutput,
      responseOutput,
      thinkingTokens: response.usage?.input_tokens_details?.thinking || 0
    }
  }
  
  /**
   * 日志记录与重试
   */
  private async withRetry<T>(
    fn: () => Promise<T>,
    maxAttempts: number = 3
  ): Promise<T> {
    let lastError
    
    for (let attempt = 1; attempt <= maxAttempts; attempt++) {
      try {
        return await fn()
      } catch (error) {
        lastError = error
        
        // 分类错误
        if (!isRetryable(error)) {
          throw error
        }
        
        // 指数退避
        const delay = Math.min(
          1000 * Math.pow(2, attempt - 1),
          10000
        )
        
        console.log(
          `API 调用失败 (${error.status}), ${delay}ms 后重试...`
        )
        
        await sleep(delay)
      }
    }
    
    throw lastError
  }
}
```

### Token 估计服务

```typescript
// src/services/tokenEstimation/estimator.ts

class TokenEstimator {
  // 使用本地 tokenizer 而非 API 调用
  private tokenizer: TikTokenTokenizer
  
  estimateMessage(content: string, model: string): number {
    // 1. 使用本地 tokenizer
    const tokens = this.tokenizer.encode(content)
    
    // 2. 添加开销
    // - 每条消息固定 4 token 开销
    // - 每个工具调用 100 token 开销
    
    return tokens.length + overheadTokens
  }
  
  estimatePrompt(system: string, messages: Message[]): number {
    let total = 0
    
    // 系统提示词
    total += this.estimateMessage(system, this.model)
    
    // 所有消息
    for (const msg of messages) {
      total += this.estimateMessage(msg.content, this.model)
    }
    
    return total
  }
  
  calculateTokenBudget(
    remainingBudget: number,
    assumedResponseLength: number = 4096
  ): {
    inputBudget: number
    outputBudget: number
    maxMessages: number
  } {
    const outputTokens = Math.min(assumedResponseLength, remainingBudget / 2)
    const inputBudget = remainingBudget - outputTokens
    
    return {
      inputBudget,
      outputBudget: outputTokens,
      maxMessages: Math.floor(inputBudget / 500)  // 平均 500 token/message
    }
  }
}
```

---

## 状态管理详解

### AppState 完整结构

```typescript
// src/state/AppState.tsx

interface AppState {
  // ===== 会话信息 =====
  sessionId: string
  sessionStartTime: number
  currentWorkingDirectory: string
  
  // ===== 模型配置 =====
  selectedModel: string  // 'claude-3-5-sonnet-20241022'
  availableModels: Model[]
  modelCapabilities: {
    contextWindow: number
    outputTokens: number
    supportsThinking: boolean
    supportsPromptCache: boolean
  }
  
  // ===== 设置 =====
  settings: {
    defaultPromptBudget: number
    enableThinking: boolean
    enablePromptCache: boolean
    autoCompactThreshold: number  // token 数
    autoCompactStrategy: 'smart' | 'aggressive' | 'minimal'
    theme: 'light' | 'dark' | 'auto'
    vimMode: boolean
    showMemory: boolean
  }
  
  // ===== UI 状态 =====
  uiState: {
    isLoading: boolean
    spinner: {
      enabled: boolean
      frames: string[]
      currentFrame: number
    }
    expandedView: boolean  // 全屏模式
    showMemoryPanel: boolean
    showTasksPanel: boolean
    selectedTaskId?: string
    confirming?: {
      message: string
      options: string[]
      callback: (index: number) => void
    }
  }
  
  // ===== 工具与权限 =====
  toolPermissions: {
    mode: 'default' | 'auto' | 'bypass' | 'custom'
    rules: {
      always_allow: ToolPermissionRule[]
      always_deny: ToolPermissionRule[]
      always_ask: ToolPermissionRule[]
    }
    permissionDenials: {
      toolName: string
      timestamp: number
      reason: string
    }[]
    hooks: {
      enabled: boolean
      path: string
    }
  }
  
  // ===== MCP (Model Context Protocol) =====
  mcpServers: {
    [serverId: string]: {
      id: string
      name: string
      status: 'disconnected' | 'connecting' | 'connected' | 'failed'
      error?: string
      capabilities: {
        tools: boolean
        resources: boolean
        prompts: boolean
      }
      lastConnectAttempt?: number
    }
  }
  
  mcpTools: Tool[]  // 来自所有已连接 MCP 的工具
  mcpResources: {
    uri: string
    description: string
    mimeType: string
    cached?: string | Buffer
  }[]
  
  mcpPrompts: {
    name: string
    description: string
    arguments?: JSONSchema
  }[]
  
  // ===== 文件状态 =====
  fileState: {
    readFileCache: {
      [path: string]: {
        content: string
        mtime: number
        sha256: string
        isFromEdits: boolean
      }
    }
    editHistory: {
      [path: string]: {
        edits: FileEdit[]
        lastEditTime: number
      }
    }
    pendingEdits: {
      [path: string]: string  // 待写入的内容
    }
  }
  
  // ===== 插件系统 =====
  plugins: {
    [pluginId: string]: {
      id: string
      name: string
      version: string
      enabled: boolean
      error?: string
      manifest: PluginManifest
      exports: Record<string, any>
    }
  }
  
  // ===== 任务管理 =====
  tasks: {
    [taskId: string]: TaskState
  }
  currentTaskId?: string
  
  // ===== 远程会话 (Bridge) =====
  bridgeState?: {
    isConnected: boolean
    sessionId: string
    idxUrl: string
    idxToken: string
    capabilities: string[]
    metrics: {
      latency: number
      lastMessageTime: number
    }
  }
  
  // ===== 内存管理 =====
  memory: {
    content: string  // 序列化的 MEMORY.md
    lastUpdated: number
    autoExtractionEnabled: boolean
    extractedFacts: Map<string, Fact>
  }
  
  // ===== 成本追踪 =====
  usage: {
    inputTokens: number
    outputTokens: number
    costDollars: number
    byModel: {
      [model: string]: {
        inputTokens: number
        outputTokens: number
        cost: number
      }
    }
    sessionStartTokens: number  // 当前会话开始时的总 token
  }
  
  // ===== 思考与规划 =====
  thoughtProcess: {
    enabled: boolean
    reasoningBudget: number
    currentThinking?: string
  }
  
  planMode: {
    enabled: boolean
    plan: PlanNode[]
    completedSteps: string[]
    currentStep?: string
  }
  
  // ===== 命令与技能 =====
  commands: Command[]
  availableSkills: Skill[]
  skillSearchIndex: Map<string, Skill[]>  // FTS 索引
  
  // ===== 消息历史 =====
  messages: Message[]
  lastMessage?: Message
  compressingHistory: boolean
}
```

### 状态更新模式

```typescript
// 使用 Zustand store 管理状态

interface AppStore {
  state: AppState
  
  // Action
  getMessage: (id: string) => Message | undefined
  addMessage: (message: Message) => void
  updateTask: (taskId: string, updates: Partial<TaskState>) => void
  setSettings: (settings: Partial<AppState['settings']>) => void
  
  // 高级操作
  compactMessages: (strategy: 'smart' | 'aggressive') => Promise<void>
  executeToolWithPermissions: (tool, input) => Promise<any>
  connectMCPServer: (config) => Promise<void>
  
  // 订阅
  subscribe: (
    selector: (state: AppState) => any,
    listener: () => void
  ) => () => void  // 返回取消订阅函数
}

// 使用示例
const useAppState = create<AppStore>((set, get) => ({
  state: initialState,
  
  addMessage: (message) => set(state => ({
    state: {
      ...state,
      messages: [...state.messages, message],
      usage: {
        ...state.usage,
        inputTokens: state.usage.inputTokens + estimateTokens(message)
      }
    }
  })),
  
  compactMessages: async (strategy) => {
    const state = get().state
    set(s => ({ state: { ...s, compressingHistory: true } }))
    
    try {
      const compressed = await compactMessages(state.messages, strategy)
      set(s => ({
        state: {
          ...s,
          messages: compressed,
          usage: {
            ...s.usage,
            inputTokens: estimateTokens(compressed)
          }
        }
      }))
    } finally {
      set(s => ({ state: { ...s, compressingHistory: false } }))
    }
  }
}))

// React 组件中使用
export function StatusBar() {
  const model = useAppState(s => s.state.selectedModel)
  const tokens = useAppState(s => s.state.usage.inputTokens)
  
  return (
    <Text>
      Model: {model} | Tokens: {tokens}
    </Text>
  )
}
```

---

## API 集成与错误处理

### 错误分类与恢复

```typescript
// src/services/api/errors.ts

class APIError extends Error {
  statusCode: number
  type: 'validation' | 'auth' | 'rate_limit' | 'server' | 'connection'
  retryable: boolean
  retryAfter?: number
}

function classifyError(error: any): APIError {
  if (error.status === 400) {
    return {
      type: 'validation',
      statusCode: 400,
      message: error.message,
      retryable: false
    }
  }
  
  if (error.status === 401 || error.status === 403) {
    return {
      type: 'auth',
      statusCode: error.status,
      message: '认证失败或权限不足',
      retryable: false
    }
  }
  
  if (error.status === 429) {
    return {
      type: 'rate_limit',
      statusCode: 429,
      message: '请求过于频繁',
      retryable: true,
      retryAfter: parseInt(error.headers['retry-after'] || '60')
    }
  }
  
  if (error.status >= 500) {
    return {
      type: 'server',
      statusCode: error.status,
      message: 'API 服务器错误',
      retryable: true
    }
  }
  
  if (error.code === 'ECONNREFUSED' || error.code === 'ENOTFOUND') {
    return {
      type: 'connection',
      statusCode: 0,
      message: '无法连接到 API',
      retryable: true
    }
  }
  
  return {
    type: 'server',
    statusCode: 0,
    message: error.message,
    retryable: true
  }
}

// 用户友好错误消息
function getUserMessage(error: APIError): string {
  switch (error.type) {
    case 'validation':
      return '请求格式错误，请检查输入'
    
    case 'auth':
      return '认证失败，请重新登录'
    
    case 'rate_limit':
      return `请求过于频繁，${error.retryAfter}秒后重试`
    
    case 'server':
      return 'API 服务暂时不可用，请稍后重试'
    
    case 'connection':
      return '无法连接到服务器，请检查网络'
    
    default:
      return error.message
  }
}
```

### 成本追踪

```typescript
// src/services/costTracker.ts

class CostTracker {
  // 单位成本 (美元 per token)
  private PRICING = {
    'claude-3-5-sonnet-20241022': {
      input: 0.003 / 1000,      // $3 per 1M input tokens
      output: 0.015 / 1000,     // $15 per 1M output tokens
      caching: 0.00075 / 1000   // 缓存 token: 75% 折扣
    },
    'claude-3-opus-20250219': {
      input: 0.015 / 1000,
      output: 0.075 / 1000,
      caching: 0.00375 / 1000
    }
  }
  
  calculateCost(usage: {
    inputTokens: number
    outputTokens: number
    cacheCreationTokens?: number
    cacheReadTokens?: number
  }, model: string): {
    inputCost: number
    outputCost: number
    cacheCost: number
    total: number
  } {
    const pricing = this.PRICING[model]
    
    const inputCost = usage.inputTokens * pricing.input
    const outputCost = usage.outputTokens * pricing.output
    const cacheWriteCost = (usage.cacheCreationTokens || 0) * pricing.input
    const cacheReadCost = (usage.cacheReadTokens || 0) * pricing.caching
    const cacheCost = cacheWriteCost + cacheReadCost
    
    return {
      inputCost,
      outputCost,
      cacheCost,
      total: inputCost + outputCost + cacheCost
    }
  }
  
  trackUsage(usage: Usage, model: string): void {
    const cost = this.calculateCost(usage, model)
    
    // 更新状态
    this.appState.usage.inputTokens += usage.inputTokens
    this.appState.usage.outputTokens += usage.outputTokens
    this.appState.usage.costDollars += cost.total
    
    // 按模型汇总
    if (!this.appState.usage.byModel[model]) {
      this.appState.usage.byModel[model] = {
        inputTokens: 0,
        outputTokens: 0,
        cost: 0
      }
    }
    
    this.appState.usage.byModel[model].inputTokens += usage.inputTokens
    this.appState.usage.byModel[model].outputTokens += usage.outputTokens
    this.appState.usage.byModel[model].cost += cost.total
    
    // 检查配额
    if (this.appState.usage.costDollars > this.dailyBudget) {
      console.warn('⚠️ 今日 API 配额已超')
    }
  }
}
```

---

## 总结

Claude Code 的 MCP、权限和服务架构设计的精妙之处：

1. **MCP 集成是真正的开放生态** - 任何语言的任何服务都能通过标准协议扩展 Claude Code
2. **权限系统是多层防护** - 从规则引擎到 ML 分类到钩子脚本再到用户确认
3. **服务层高度模块化** - 每个服务独立职责，通过清晰接口交互
4. **状态管理规范化** - Zustand + React hooks，状态变更可追踪和推理
5. **成本可见化** - 每次 API 调用都被追踪、计算、报告，用户完全控制花费

这些设计使 Claude Code 既强大又安全，既完全可扩展又清晰可维护。
