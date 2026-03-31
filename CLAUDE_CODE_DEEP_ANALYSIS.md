# Claude Code 深度架构分析报告

> 本文档是对 Claude Code 源码（2026年3月31日泄露版本）的深度分析，包含完整的架构图、关键模块详解、数据流、设计模式等。

**项目规模**：~1,900 个文件 | 512,000+ 行代码 | TypeScript + React | 运行时：Bun

---

## 目录

1. [系统整体架构](#系统整体架构)
2. [核心启动流程](#核心启动流程)
3. [Tool 工具系统](#tool-工具系统)
4. [Command 命令系统](#command-命令系统)
5. [Query 引擎与查询循环](#query-引擎与查询循环)
6. [状态管理与数据流](#状态管理与数据流)
7. [API 层与 Claude 集成](#api-层与-claude-集成)
8. [Bridge 与 IDE 集成](#bridge-与-ide-集成)
9. [MCP 与外部服务](#mcp-与外部服务)
10. [消息压缩与上下文管理](#消息压缩与上下文管理)
11. [权限与安全机制](#权限与安全机制)
12. [记忆系统](#记忆系统)
13. [特性向量与 Feature Gates](#特性向量与-feature-gates)
14. [性能优化](#性能优化)

---

## 系统整体架构

### 分层设计

```
┌─────────────────────────────────────────────────────────────────┐
│                      CLI / REPL 交互层                          │
│  (main.tsx → REPL.tsx / renderAndRun)                           │
│  - 用户输入处理                                                  │
│  - React + Ink UI 渲染                                          │
│  - 命令执行与反馈                                                │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Query Engine 层                               │
│  (QueryEngine.ts)                                               │
│  - 多轮对话管理                                                  │
│  - 消息处理与验证                                                │
│  - 工具权限检查                                                  │
│  - 中断与错误恢复                                                │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   工具执行与命令分发                             │
│  ┌──────────────┬──────────────┬──────────────┬─────────────┐  │
│  │  Tool 系统   │ Command 系统 │  Agent Tool  │  MCP/Skill  │  │
│  │ (40+ 工具)   │ (50+ 命令)   │ (协调器)     │  (扩展)     │  │
│  └──────────────┴──────────────┴──────────────┴─────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       API 层                                     │
│  ┌──────────────┬──────────────┬──────────────┐                │
│  │ Claude API   │  MCP Protocol│  IDE Bridge  │                │
│  │  (messages)  │  Servers     │  (CCR)       │                │
│  └──────────────┴──────────────┴──────────────┘                │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                状态管理与持久化                                  │
│  ┌──────────────┬──────────────┬──────────────┐                │
│  │  AppState    │ SessionMemory│  FileSystem  │                │
│  │  (React)     │  (.claude/)  │   (.git)     │                │
│  └──────────────┴──────────────┴──────────────┘                │
└─────────────────────────────────────────────────────────────────┘
```

---

## 核心启动流程

### 启动优化关键策略

Claude Code 的启动性能优化是其设计的亮点：

```typescript
// src/main.tsx 核心启动序列

1. profileCheckpoint('main_tsx_entry')
   └─ 标记启动开始，用于性能分析

2. startMdmRawRead()  // 并行启动 MDM 配置读取
   └─ macOS: plutil 读取 MDM 配置
   └─ Windows: reg query 读取策略

3. startKeychainPrefetch()  // 并行启动密钥链读取
   └─ macOS: 读取 OAuth token + 遗留 API key
   └─ Windows: DPAPI 解密

4. [阻塞] 加载所有其他模块 (~135ms)
   └─ imports, config, plugins, git 状态...

5. try: ensureKeychainPrefetchCompleted()
   └─ 等待上面并行的 keychain 读取完成
```

**时间节省**：通过并行化，总启动时间减少 ~65-75ms

### 启动流程详解

```
main() {
  ├─ 并行化阶段 (耗时 I/O)
  │  ├─ profileCheckpoint()
  │  ├─ startMdmRawRead()
  │  └─ startKeychainPrefetch()
  │
  ├─ 初始化阶段
  │  ├─ init()  // 加载配置、设置、数据库
  │  ├─ initializeGrowthBook()  // 功能开关
  │  ├─ loadPolicyLimits()  // 企业策略
  │  ├─ loadRemoteManagedSettings()  // 远程配置
  │  ├─ initBuiltinPlugins()  // 内置插件
  │  └─ initBundledSkills()  // 打包的技能
  │
  ├─ 权限检查阶段
  │  ├─ checkHasTrustDialogAccepted()
  │  ├─ initializeToolPermissionContext()  // 权限模式
  │  ├─ getAutoModeEnabledStateIfCached()  // 自动权限
  │  └─ verifyAutoModeGateAccess()  // 验证
  │
  ├─ 模型与能力阶段
  │  ├─ getDefaultMainLoopModel()  // 模型选择
  │  ├─ refreshModelCapabilities()  // 模型能力
  │  ├─ getContextWindowForModel()  // 上下文窗口
  │  └─ getMaxOutputTokensForModel()  // 输出限制
  │
  ├─ 代理与协调器
  │  ├─ getAgentDefinitionsWithOverrides()
  │  ├─ getActiveAgentsFromList()
  │  └─ [if COORDINATOR_MODE] loadCoordinatorMode()
  │
  ├─ 启动模式判断
  │  ├─ isRemoteMode() → 远程会话模式
  │  ├─ isAssistantMode() → 助手模式 (KAIROS)
  │  ├─ isNonInteractiveSession() → 无交互模式 (-p)
  │  └─ else → REPL 交互模式
  │
  └─ 模式入口
     ├─ [REMOTE] createRemoteSessionConfig() → launchRemoteSession()
     ├─ [ASSISTANT] launchAssistantSessionChooser()
     ├─ [HEADLESS] runHeadless() → query() → process results
     └─ [REPL (默认)] renderAndRun(AppStateProvider + REPL)
}
```

### 关键配置来源

| 来源 | 优先级 | 位置 | 说明 |
|------|--------|------|------|
| CLI 参数 | 🔴 最高 | `process.argv` | 直接覆盖其他配置 |
| 环境变量 | 🟠 高 | `process.env` | 包括 NODE_OPTIONS 等 |
| 远程管理设置 | 🟡 中 | Anthropic 服务器 | 企业政策、功能开关 |
| 本地配置文件 | 🟡 中 | `~/.claude/config.json` | 用户设置、密钥、模型 |
| 默认值 | 🟢 最低 | 代码常量 | 后备值 |

---

## Tool 工具系统

### 工具架构概览

```typescript
// src/Tool.ts - 核心类型定义

export type Tool = {
  name: string                           // 工具唯一标识
  description: string                    // 一句话描述
  inputSchema: ToolInputJSONSchema      // JSON Schema (Claude API 格式)
  handler: (input: any, context: ToolUseContext) => Promise<any>
  isEnabled?: (context: ToolUseContext) => boolean
  progressReport?: (progress: ToolProgressData) => void
}

export type ToolUseContext = {
  options: {
    commands: Command[]
    mainLoopModel: string
    tools: Tools
    mcpClients: MCPServerConnection[]
    mcpResources: Record<string, ServerResource[]>
    agentDefinitions: AgentDefinitionsResult
    appendSystemPrompt?: string
    customSystemPrompt?: string
  }
  abortController: AbortController
  readFileState: FileStateCache
  getAppState(): AppState
  setAppState(f: AppState => AppState): void
  setAppStateForTasks?: (f: AppState => AppState) => void  // 任务基础设施
  handleElicitation?: (serverName, params) => Promise<ElicitResult>
}
```

### 工具分类一览表

#### 📁 文件操作工具（6 个）

| 工具名 | 功能 | 自动允许 | 说明 |
|-------|------|---------|------|
| `file_read` | 读取文件 | ✅ | 使用 FileStateCache 缓存 |
| `file_edit` | 编辑文件 (块编辑) | ❌ | 原子性修改，支持多文件交互编辑 |
| `file_write` | 写入新文件 | ❌ | 创建文件，警告覆盖 |
| `glob` | 文件搜索 | ✅ | File vs Dir matching, 支持 .gitignore |
| `grep` | 内容搜索 | ✅ | 正则表达式，性能优化 |
| `notebook_edit` | Jupyter 编辑 | ❌ | 单元格执行与修改 |

#### 🔧 系统执行工具（4 个）

| 工具名 | 功能 | 用途 | 约束 |
|-------|------|------|------|
| `bash` | Shell 命令 | 系统操作 | 禁用危险命令 regex |
| `repl` | 交互式 REPL | 编程语言 | Ant-only, 侵入式 |
| `powershell` | PowerShell 命令 | Windows | 功能门控 |
| `web_fetch` | URL 获取 | HTTP | 超时 30s, 无重定向 |

#### 🤖 Agent 与协调工具（3 个）

| 工具名 | 功能 | 模式 | 说明 |
|-------|------|------|------|
| `agent` | 生成子 Agent | Fork/子代理/验证 | 支持多用户等待/后台运行 |
| `team_create` | 创建 Teammate | 内部工具 | Agent Swarm 模式 |
| `team_delete` | 删除 Teammate | 内部工具 | 清理资源 |

#### 🎯 任务与流程工具（5 个）

| 工具名 | 功能 | 说明 |
|-------|------|------|
| `task_create` | 创建待办任务 | 结构化工作追踪 |
| `task_list` | 列出任务 | 分组显示 |
| `task_update` | 更新任务状态 | 完成/失败标记 |
| `task_get` | 获取任务详情 | 日志查看 |
| `task_stop` | 停止运行任务 | SIGTERM → SIGKILL |
| `todo_write` | 待办清单 | 轻量级追踪 |

#### 📡 外部服务工具（3 个）

| 工具名 | 功能 | API | 说明 |
|-------|------|-----|------|
| `web_search` | 网络搜索 | E2B SearchAPI | 网页搜索结果 |
| `mcp` | MCP 工具调用 | Model Context Protocol | 动态工具扩展 |
| `ask_user_question` | 提问用户 | 权限检查 | 同步阻塞 |

#### 🛠️ 高级工具（5+ 个）

| 工具名 | 功能 | 功能门控 | 说明 |
|-------|------|---------|------|
| `skill` | 技能执行 | - | 执行 /skills/ 目录中的 Prompt 技能 |
| `synthetic_output` | 结构化输出 | SYNTHETIC_OUTPUT | JSON Schema 强制 |
| `send_message` | 发送消息 | 内部 | Teammate 间通信 |
| `exit_plan_mode` | 退出规划 | - | 退出 `/plan 模式 |
| `enter_plan_mode` | 进入规划 | - | 进入规划模式 |
| `enter_worktree` | 进入工作树 | - | 分支沙箱执行 |
| `exit_worktree` | 退出工作树 | - | 恢复主分支 |
| `lsp` | 语言服务器 | - | 代码智能（定义、完成等） |
| `config` | 配置管理 | - | 读写 `config.json` |
| `monitor` | 监视器 | MONITOR_TOOL | 后台进程监视 |

### 工具权限模式

```typescript
type PermissionMode = 
  | 'default'           // 每个工具单独询问
  | 'auto'              // ML 分类器自动允许安全操作
  | 'bypass'            // 无条件允许（高风险）
  | 'custom'            // 用户定义规则 (allow/deny)

// 权限上下文
type ToolPermissionContext = {
  mode: PermissionMode
  additionalWorkingDirectories: Map<string, ...>
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  isAutoModeAvailable?: boolean
  shouldAvoidPermissionPrompts?: boolean  // 后台 Agent
  awaitAutomatedChecksBeforeDialog?: boolean  // Coordinator 等待分类器
}
```

### 工具执行流程

```
用户输入 "读取 src/main.ts"
    ↓
QueryEngine.submitMessage()
    ↓
processUserInput() → 解析命令与 Slash 命令
    ↓
query() → 调用 Claude API
    ↓
Claude 返回 tool_use block
    ↓
executeToolCall()
    ├─ getPermissionResult()  ← 权限检查
    │  ├─ checkAutoMode() (如果启用)
    │  ├─ executeHooks() (如果启用)
    │  └─ showPermissionDialog() (如果必要)
    │
    └─ [权限通过] 执行 handler
       ├─ FileReadTool.handler(filepath, context)
       │  ├─ readFileState.get(filepath) 缓存检查
       │  ├─ 文件系统读取
       │  ├─ 文本规范化
       │  └─ 返回内容 + 元数据
       │
       └─ 发送 tool_result 回 API
          ├─ 进度报告 (streaming)
          ├─ 成本追踪
          └─ 错误处理 + 重试
```

---

## Command 命令系统

### 命令分类

```typescript
// src/commands.ts

export type Command = 
  | {
      type: 'prompt'  // AI 调用的技能
      name: string
      description: string
      contentLength: number
      progressMessage?: string
      source: 'builtin' | 'plugin' | 'skills' | 'bundled' | 'mcp' | 'commands_DEPRECATED'
      loadedFrom: 'skills' | 'plugin' | 'bundled' | 'commands_DEPRECATED' | 'mcp'
      getPromptForCommand(args, context): Promise<string>
      hasUserSpecifiedDescription?: boolean
      whenToUse?: string
      disableModelInvocation?: boolean
      pluginInfo?: { pluginManifest: ... }
    }
  | {
      type: 'local'  // 同步本地执行
      name: string
      description: string
      handler(args, context): void
      source: 'builtin'
    }
  | {
      type: 'local-jsx'  // React Ink UI 渲染
      name: string
      description: string
      handler(): Promise<{ jsx: ReactNode }>
      source: 'builtin'
    }
```

### 命令来源与优先级

```
┌──────────────────────────────────────────────────────┐
│  用户可调用的命令优先级                              │
├──────────────────────────────────────────────────────┤
│  1. 动态技能 (discovered during operations)          │
│  2. 插件技能 (from installed plugins)                │
│  3. /skills/ 目录技能 (user-authored)               │
│  4. 工作流脚本 (feature: WORKFLOW_SCRIPTS)          │
│  5. 插件命令 (additional capabilities)              │
│  6. MCP 命令 (Model Context Protocol)               │
│  7. 内置命令 (core CLI commands)                    │
└──────────────────────────────────────────────────────┘
```

### 50+ 内置命令速览

| 命令 | 类型 | 功能 |
|-----|------|------|
| `/init` | local | 初始化项目 |
| `/help` | local | 帮助 |
| `/login`, `/logout` | local | 认证管理 |
| `/commit`, `/review` | prompt | Git 工作流 |
| `/plan` | local-jsx | 规划模式 |
| `/clear`, `/compact` | local | 清理上下文 |
| `/memory` | local-jsx | 记忆管理 |
| `/tasks` | local-jsx | 任务面板 |
| `/session` | local-jsx | 会话管理 |
| `/cost`, `/usage` | local | 成本查看 |
| `/config` | local-jsx | 配置 |
| `/skills` | local-jsx | 技能管理 |
| `/theme` | local-jsx | 主题切换 |
| `/vim` | local | Vim 模式 |
| `/status`, `/doctor` | local | 诊断 |
| `/...` 等 40+ 个 | 各种 | ... |

### 命令执行流程

```
用户输入 "/commit"
    ↓
parseSlashCommand(input)
    ├─ 提取 / 前缀
    ├─ 匹配命令名
    └─ 解析参数
    ↓
findCommand(name, commands)
    ├─ 检查内置命令
    ├─ 检查插件命令
    ├─ 检查技能
    └─ 检查 MCP
    ↓
[如果是 prompt 命令]
    command.getPromptForCommand(args, context)
        ↓
    message = 扩展为完整 prompt
        ↓
    query(message)  → 由 QueryEngine 处理
    ↓
[如果是 local-jsx 命令]
    command.handler()
        ↓
    setToolJSX(jsx)  → Ink 组件渲染
    ↓
[如果是 local 命令]
    command.handler(args, context)
        ↓
    直接执行，无 AI 参与
```

---

## Query 引擎与查询循环

### QueryEngine 类设计

```typescript
// src/QueryEngine.ts

export class QueryEngine {
  private config: QueryEngineConfig
  private mutableMessages: Message[]
  private abortController: AbortController
  private permissionDenials: SDKPermissionDenial[]
  private totalUsage: NonNullableUsage
  private readFileState: FileStateCache
  private discoveredSkillNames: Set<string>
  
  constructor(config: QueryEngineConfig)
  
  async submitMessage(
    userInput: string | UserMessage,
    skipPermissionPrompt?: boolean
  ): Promise<QueryResult>
  
  private async ask(): Promise<void>
  private processToolCall(toolUse): Promise<void>
  private snipCheckpoint(message): void
}

type QueryEngineConfig = {
  cwd: string
  tools: Tools
  commands: Command[]
  mcpClients: MCPServerConnection[]
  agents: AgentDefinition[]
  canUseTool: CanUseToolFn
  getAppState: () => AppState
  setAppState: (f: AppState => AppState) => void
  customSystemPrompt?: string
  appendSystemPrompt?: string
  userSpecifiedModel?: string
  maxTurns?: number
  maxBudgetUsd?: number
  jsonSchema?: Record<string, unknown>
}
```

### 完整查询循环

```
┌─────────────────────────────────────────────────────────┐
│  submitMessage(userInput)                               │
└─────────────────────────────────────────────────────────┘
    ↓ 1️⃣ 输入处理
    ├─ processUserInput()
    │  ├─ parseSlashCommand()
    │  ├─ 处理 @mentions (attachments)
    │  ├─ 处理 @ 前缀 (引用)
    │  ├─ 收集所有 attachment (文件、图片、提及)
    │  ├─ executeUserPromptSubmitHooks()  ← 钩子
    │  └─ 构建 UserMessage
    │
    ├─ addToMessages(userMessage)
    └─ 记录到历史记录
    ↓ 2️⃣ 系统提示词构建
    ├─ fetchSystemPromptParts()
    │  ├─ getSystemPrompt()  [如果无 customSystemPrompt]
    │  │  ├─ getSimpleIntroSection()
    │  │  ├─ getSimpleSystemSection()
    │  │  ├─ getActionsSection()
    │  │  ├─ getUsingYourToolsSection()
    │  │  ├─ getSessionSpecificGuidanceSection()
    │  │  ├─ getLanguageSection()
    │  │  ├─ [DYNAMIC_BOUNDARY]
    │  │  └─ 各个系统提示词分片
    │  │
    │  ├─ getUserContext()  [环境信息]
    │  │  ├─ Git 分支/状态/日志
    │  │  ├─ 项目配置
    │  │  ├─ 工作目录
    │  │  └─ 环境变量
    │  │
    │  └─ getSystemContext()  [系统信息]
    │     ├─ OS, Node.js 版本
    │     ├─ 当前时间
    │     └─ 工作目录
    │
    ├─ [如果 Coordinator 模式] getCoordinatorUserContext()
    │
    ├─ loadMemoryPrompt()  ← MEMORY.md
    │
    ├─ resolveSystemPromptSections()  ← 计算动态分片
    │
    └─ asSystemPrompt([...parts])
    ↓ 3️⃣ 消息规范化与准备
    ├─ normalizeMessagesForAPI()
    │  ├─ stripAdvisorBlocks()  [移除顾问块]
    │  ├─ stripToolReferenceBlocks()
    │  ├─ ensureToolResultPairing()
    │  ├─ normalizeContentFromAPI()
    │  └─ 应用文件状态缓存
    │
    ├─ computeFingerprint(messages)
    │  └─ 用于 prompt cache 匹配
    │
    └─ 构建请求体
    ↓ 4️⃣ Claude API 调用
    ├─ buildSystemPromptBlocks()
    │  ├─ 分割缓存前缀 [BOUNDARY]
    │  ├─ 第一个块: cacheScope='global'
    │  ├─ 后续块: cacheScope=none (动态内容)
    │  └─ 返回 { block, cacheControl? }
    │
    ├─ 发送 BetaMessageStreamParams
    │  ├─ model: Claude 模型
    │  ├─ max_tokens: 基于模型和预算
    │  ├─ system: [...systemPromptBlocks]
    │  ├─ tools: [工具 JSON Schema]
    │  ├─ messages: [...messages]
    │  ├─ betas: [FAST_MODE, PROMPT_CACHING, ...]
    │  └─ headers: [ATTRIBUTION_HEADER, ...]
    │
    └─ queryModelWithStreaming()
       └─ 流式接收响应
    ↓ 5️⃣ 工具调用循环
    ├─ 迭代处理 tool_use blocks
    │
    ├─ [for each tool_use]
    │  ├─ validateToolCall()
    │  │  ├─ 验证 tool_name
    │  │  ├─ 验证 input schema
    │  │  └─ 返回 ValidationResult
    │  │
    │  ├─ getPermissionResult()
    │  │  ├─ 检查权限模式
    │  │  ├─ 运行自动模式分类器 [可选]
    │  │  ├─ 运行权限钩子 [可选]
    │  │  └─ 显示权限对话框 [如果前两个都允许]
    │  │
    │  ├─ [权限被拒] 记录拒绝
    │  │  └─ 构建 tool_result (permission denied)
    │  │
    │  └─ [权限通过] 执行工具
    │     ├─ targetTool = toolMatchesName(tool_name, tools)
    │     ├─ result = targetTool.handler(input, context)
    │     ├─ progressReport() [可选: 内嵌进度]
    │     ├─ 积累成本: updateUsage(result.usage)
    │     └─ 构建 tool_result block
    │
    ├─ addToMessages(assistantMessage)  ← 添加 assistant 消息
    ├─ addToMessages(toolResultMessage)  ← 添加 tool_result
    └─ updateUsage()  ← 成本追踪
    ↓ 6️⃣ 循环控制
    ├─ 检查停止条件
    │  ├─ stop_reason === 'end_turn' → 结束
    │  ├─ stop_reason === 'tool_use' → 循环继续
    │  ├─ maxTurns 达到 → 结束
    │  ├─ maxBudgetUsd 超出 → 结束
    │  └─ abortController.signal 取消 → 中止
    │
    ├─ [如果结束] 
    │  ├─ flushSessionStorage()
    │  ├─ recordTranscript(messages)
    │  ├─ notifyCompaction() [prompt cache break]
    │  └─ return QueryResult
    │
    └─ [如果继续] → 回到 3️⃣ (规范化消息，继续调用)
```

### 关键概念详解

#### Prompt Cache 策略

```
系统提示词结构:

├─ 静态前缀 (全局可缓存)
│  ├─ 简介 "You are Claude Code..."
│  ├─ 系统说明 (权限模式、工具使用等)
│  ├─ 执行指南
│  ├─ 音调与风格
│  └─ [SYSTEM_PROMPT_DYNAMIC_BOUNDARY]  ← 缓存分割点
│
└─ 动态后缀 (会话特定)
   ├─ 会话指导
   ├─ MEMORY.md
   ├─ 环境信息
   ├─ 语言设置
   ├─ 输出风格
   ├─ MCP 指导
   └─ ...动态分片

缓存效果:
- 首次请求:
  请求 {
    system: [
      { text: "静态", cache_control: { type: "ephemeral" } },
      { text: "前缀前" },
      ...
      { text: 动态内容, cache_control: None }
    ]
  }
  ↓
  生成 cache_creation_tokens (计费)

- 后续请求:
  请求 {
    system: [...相同的前缀, {新的动态内容}]
  }
  ↓
  读取 cache_read_tokens (计费少, 速度快)
```

#### 工具权限流程

```
用户调用工具
    ↓
PermissionMode 检查
    ├─ 'default': 询问用户
    ├─ 'auto': 转到自动分类器
    ├─ 'bypass': 直接允许
    └─ 'custom': 检查规则
    ↓ [auto 模式下]
自动分类 (ML 模型)
    ├─ 分析工具名 + 输入参数
    ├─ 分类为 "safe" 或 "unsafe"
    └─ [safe] 允许, [unsafe] 转到下一步
    ↓
执行钩子 (可选)
    ├─ user-prompt-submit-hook (用户自定义 shell 脚本)
    ├─ 读取输出，判断允许/拒绝
    └─ 结果作为最后是否询问用户的决定
    ↓
权限对话框 (如果需要)
    ├─ 显示工具名、输入参数
    ├─ [Y] 允许
    └─ [N] 拒绝
    ↓
执行或拒绝
    ├─ [允许] handler() 执行
    └─ [拒绝] 返回 tool_result (permission denied)
```

---

## 状态管理与数据流

### AppState 数据结构

```typescript
// src/state/AppStateStore.ts

type AppState = DeepImmutable<{
  // 用户与会话配置
  settings: SettingsJson
  verbose: boolean
  mainLoopModel: ModelSetting
  mainLoopModelForSession: ModelSetting
  
  // UI 状态
  statusLineText?: string
  expandedView: 'none' | 'tasks' | 'teammates'
  isBriefOnly: boolean
  spinnerTip?: string
  
  // Agent 与协调
  selectedIPAgentIndex: number
  agent?: string
  coordinatorTaskIndex: number
  viewSelectionMode: 'none' | 'selecting-agent' | 'viewing-agent'
  footerSelection: FooterItem | null
  
  // 权限与策略
  toolPermissionContext: ToolPermissionContext
  
  // 远程与 Bridge
  remoteSessionUrl?: string
  remoteConnectionStatus: 'connecting' | 'connected' | 'reconnecting' | 'disconnected'
  remoteBackgroundTaskCount: number
  replBridgeEnabled: boolean
  replBridgeConnected: boolean
  replBridgeSessionActive: boolean
  replBridgeError?: string
  
  // 助手模式 (KAIROS)
  kairosEnabled: boolean
  
  // MCP 与插件
  mcp: {
    clients: MCPServerConnection[]
    tools: Tool[]
    commands: Command[]
    resources: Record<string, ServerResource[]>
    pluginReconnectKey: number
  }
  plugins: {
    enabled: LoadedPlugin[]
    disabled: LoadedPlugin[]
    commands: Command[]
    errors: PluginError[]
  }
}> & {
  // 可变部分 (任务、Agent 等)
  tasks: { [taskId: string]: TaskState }
  agentNameRegistry: Map<string, AgentId>
  foregroundedTaskId?: string
  viewingAgentTaskId?: string
  companionReaction?: string
}
```

### 状态管理模式

```typescript
// src/state/store.ts - Redux-like Store

type Store<T> = {
  getState: () => T
  subscribe: (listener: (state: T) => void) => () => void
  setState: (f: (prev: T) => T) => void
}

// 创建和订阅
const store = createStore(initialState, onChangeCallback)
const unsubscribe = store.subscribe((newState) => {
  // React 组件自动重渲染
})

// 更新模式
store.setState((prev) => ({
  ...prev,
  settings: {
    ...prev.settings,
    model: 'claude-opus-4.6'
  }
}))
```

### React Hooks 与选择器

```typescript
// 组件中使用

function MyComponent() {
  const store = useContext(AppStoreContext)
  
  // 方式 1: useSyncExternalStore (全状态订阅)
  const state = useSyncExternalStore(
    store.subscribe,
    store.getState,
    getInitialState  // SSR fallback
  )
  
  // 方式 2: useAppState (选择器)
  const model = useAppState((s) => s.mainLoopModel)  // 仅订阅此字段变化
  const tasks = useAppState((s) => Object.values(s.tasks))
  
  // 更新状态
  const updateModel = (newModel) => {
    store.setState((prev) => ({
      ...prev,
      mainLoopModel: newModel
    }))
  }
  
  return <div>{model}</div>
}
```

### 消息存储与历史

```typescript
// QueryEngine 管理的消息列表

type Message = 
  | UserMessage
  | AssistantMessage
  | SystemMessage
  | ToolResultMessage
  | SystemLocalCommandMessage (bash 输出等)
  | AttachmentMessage (文件/图片附件)
  | ProgressMessage (工具进度)
  | HookResultMessage (钩子输出)

// 序列化与持久化
sessionStorage → 当前会话 ~100MB 缓存
transcriptFile (~/.claude/sessions/) → 完整历史记录 (gzip)

// 会话恢复
loadTranscriptFromFile(sessionId)
    ↓
[反序列化] extractMemories, sessionMemory, fileHistory
    ↓
[恢复状态] processResumedConversation()
    ↓
QueryEngine 初始化与完整消息历史
```

---

## API 层与 Claude 集成

### Claude API 集成

```typescript
// src/services/api/claude.ts

export async function queryModelWithStreaming(
  params: BetaMessageStreamParams,
  options: {
    onStream?: (event: BetaRawMessageStreamEvent) => void
    onUsage?: (usage: BetaUsage) => void
    onError?: (error: Error) => void
    retryConfig?: RetryConfig
  }
): Promise<BetaMessage> {
  
  // 1. 构建请求
  const request = {
    model: params.model,
    system: params.system,  // 包含缓存控制
    tools: params.tools,    // JSON Schema
    messages: params.messages,
    max_tokens: params.max_tokens,
    betas: params.betas,    // [FEATURE_FLAGS]
    // ... 其他参数
  }
  
  // 2. 发送流式请求
  const stream = client.messages.stream(request)
  
  // 3. 处理流事件
  for await (const event of stream) {
    onStream?.(event)
    
    if (event.type === 'content_block_start') {
      // 工具调用开始
    }
    if (event.type === 'content_block_delta') {
      // 增量更新 (token)
    }
    if (event.type === 'message_delta') {
      // 消息统计 (usage)
      onUsage?.(event.delta.usage)
    }
  }
  
  // 4. 返回完整消息
  return stream.finalMessage()
}
```

### 支持的特性与 Betas

```
Prompt Caching (缓存)
├─ cache_control: { type: "ephemeral" }
├─ cache_creation_input_tokens (计费)
└─ cache_read_input_tokens (优惠50%)

Thinking (思考模块)
├─ budgetTokens: 10000..100000
├─ 在 thinking block 中进行长期推理
└─ 可通过 REDACT_THINKING 隐藏

Fast Mode (快速模式)
├─ 降低延迟与成本
├─ 适合简单任务
└─ 通过 FAST_MODE_BETA_HEADER 启用

Context Management (上下文管理)
├─ 动态分配 tokens
├─ 优化长对话效率
└─ 通过 CONTEXT_MANAGEMENT_BETA_HEADER 启用

Structured Output (结构化输出)
├─ 强制 JSON Schema 合规
├─ outputFormat: { type: "json_schema", schema: {...} }
└─ 通过 STRUCTURED_OUTPUTS_BETA_HEADER 启用

Token Budget (Token 预算)
├─ 让 AI 填充预算时的工作
├─ 规定最小/最大 tokens
└─ feature: TOKEN_BUDGET

Task Budgets (任务预算)
├─ 为每项任务限制成本
└─ feature: TASK_BUDGETS
```

### 错误处理与重试

```typescript
export function categorizeRetryableAPIError(error: Error)
  : { isRetryable: boolean, category: string }
  
// 可重试的错误:
├─ APIConnectionTimeoutError
├─ 429 Rate Limit
├─ 500/502 Server Error
├─ ECONNRESET
├─ 其他网络错误
└─ 重试策略: Exponential backoff (1s, 2s, 4s, ...)

// 不可重试的错误:
├─ 401 Authentication Failed
├─ 400 Bad Request
├─ 403 Forbidden
├─ Invalid API Key
└─ Model Not Found

// 费用相关:
├─ Overages (超额)
├─ Quota exhausted (配额用尽)
├─ Billing issues (账单问题)
└─ 特殊处理 (从 response headers 提取)
```

---

## Bridge 与 IDE 集成

### Bridge 架构

Claude Code 通过 Bridge 系统实现与 IDE 的双向通信：

```
┌─────────────────┐                    ┌──────────────────┐
│  IDE (VSCode)   │◄────WebSocket────►│  Claude Code CLI │
│  (客户端)       │     持久连接       │  (服务器)        │
└─────────────────┘                    └──────────────────┘
     │                                        │
     ├─ 接收用户输入                         ├─ /remote-control 启动
     ├─ 显示响应                             ├─ 侦听 CCR API
     ├─ 编程用户交互                         ├─ SessionRunner 产生
     └─ 管理远程会话                         └─ replBridge 轮询
```

### replBridge 状态机

```
[disabled] ──/remote-control──► [connecting]
                                     │
                                     ├─ 注册环境
                                     ├─ 创建会话
                                     └─ 获取连接 URL
                                     ↓
                            [connected] ◄─────────┐
                                 │                │
                                 ├─→ [ready] ────┤
                                 │  (等待用户)   │
                                 │               │
                                 └─ 轮询进展    │
                                     │          │
                                     └─ 错误 ──→ [reconnecting]
                                               (backoff)
                                                 │
                                                 └─ 重连
```

### Bridge 消息协议

```typescript
// 入站 (IDE → CLI)
{
  type: 'user_input',
  sessionId: 'session-123',
  message: '读取 main.ts',
  timestamp: 1234567890
}

{
  type: 'permission_response',
  toolName: 'file_edit',
  approved: true
}

// 出站 (CLI → IDE)
{
  type: 'assistant_message',
  content: '我会读取这个文件',
  formatting: 'markdown'
}

{
  type: 'tool_call',
  toolName: 'file_read',
  input: { path: 'main.ts' }
}

{
  type: 'tool_result',
  result: { content: '...' },
  cost: { inputTokens: 100, outputTokens: 50 }
}

{
  type: 'permission_prompt',
  toolName: 'bash',
  input: { command: 'rm -rf /' },
  explanation: '危险命令'
}

{
  type: 'session_status',
  status: 'running' | 'idle' | 'error',
  errorMessage?: 'Connection lost'
}
```

### CCR (Claude Code Remote) API

```typescript
// Bridge API 端点

POST /api/envs/{environmentId}/sessions
  ↓ 创建新会话
  { sessionId, sessionUrl, connectUrl }

POST /api/sessions/{sessionId}/messages
  ↓ 发送消息到会话
  { message: string }

GET /api/sessions/{sessionId}/messages?since=...
  ↓ 轮询消息
  { messages: [...], lastTimestamp: ... }

DELETE /api/sessions/{sessionId}
  ↓ 关闭会话

WebSocket /api/sessions/{sessionId}/events
  ↓ 事件流 (替代轮询的更高效方式)
```

---

## MCP 与外部服务

### Model Context Protocol 集成

```
Claude Code 支持通过 MCP 扩展功能:

MCP 服务器配置 (config.json)
    ↓
启动 MCP 子进程 (stdio/http/sse)
    ↓
MCP SDK 客户端连接
    ↓
listTools(), listResources(), listPrompts()
    ↓
动态工具/资源/提示词注入到 Claude Code
    ↓
用户调用 → MCPTool 包装 → callTool() RPC
```

### 支持的 MCP 传输

| 传输 | 用途 | 配置 |
|------|------|------|
| **stdio** | 本地子进程 | `{ type: 'stdio', command: '...' }` |
| **HTTP** | 远程服务器 | `{ type: 'http', url: '...' }` |
| **SSE** | 事件流 (长轮询) | `{ type: 'sse', url: '...' }` |

### 内置 MCP 工具

```
MCPTool
├─ 动态列出所有 MCP 提供的工具
├─ 调用 MCP 工具 (callTool)
├─ 处理 URL 引发 (-32042 错误)
└─ 权限模式: 继承主权限

ListMcpResourcesTool
├─ 列出 MCP 资源
└─ 支持资源浏览/搜索

ReadMcpResourceTool
├─ 读取 MCP 资源内容
└─ 自动缓存

McpAuthTool
├─ 处理 MCP 认证
└─ 存储凭证
```

---

## 消息压缩与上下文管理

### 自动上下文压缩 (Compact)

```
检测条件:
├─ 消息数 > 阈值 (e.g., 100 条)
├─ Token 使用 > 阈值 (e.g., 80K tokens)
├─ 用户明确 /compact
└─ 上下文窗口接近满

压缩流程:
    ↓
stripImagesFromMessages(messages)
    ├─ 移除所有图片/文档
    └─ 替换为 [image] / [document]
    ↓
executePreCompactHooks()
    └─ 用户自定义 hook
    ↓
创建压缩请求
    ├─ getCompactPrompt()
    ├─ 前 N 条消息 (最新的)
    ├─ 后 M 条消息 (最早的)
    └─ 中间消息被替换为摘要
    ↓
发送给 Claude (separate API call)
    └─ "总结以下对话..." + 消息
    ↓
返回摘要
    ├─ 文本摘要
    ├─ 关键文件列表
    └─ Compact 边界标记
    ↓
重建消息列表
    ├─ [原始消息 1..N]
    ├─ [SystemCompactBoundaryMessage]
    ├─ [摘要作为 SystemMessage]
    ├─ [后续消息 ...]
    └─ ↓ 继续查询
    
特色功能:
├─ Snip (历史片段): 自动移除非关键消息中的冗余行
├─ 后压缩恢复: 重新注入最多 5 个关键文件
└─ 成本节省: 摘要通常能减少 30-50% 的输入 token
```

### 文件状态缓存

```typescript
// src/utils/fileStateCache.ts

type FileStateCache = {
  [filepath: string]: {
    content: string
    mtime: number  // 最后修改时间
    sha256: string  // 内容哈希
    isFromEdits: boolean  // 来自于本会话的编辑
  } | undefined
}

// 过期策略
缓存条目在以下情况失效:
├─ 文件被外部修改 (mtime 变化)
├─ 用户手动清除缓存 (/clear)
├─ 会话结束 (新 session)
└─ 显式调用 cache.clear(path)

// 优化好处
├─ 避免重复读取相同文件
├─ 检测用户编辑与外部更改的冲突
├─ FileEdit 工具的块编辑知晓上下文
└─ 减少文件系统 I/O
```

---

## 权限与安全机制

### 权限模式详解

#### 1. Default 模式 (用户确认)

```
工具调用 → 权限对话框 → [Y] 允许 / [N] 拒绝
```

#### 2. Auto 模式 (自动分类)

```
工具调用
    ↓
ML 分类器输入: {
  tool_name: "bash",
  input: { command: "ls -la" },
  context: { cwd, recentActions, ...}
}
    ↓
分类模型判断: "safe" 或 "unsafe"
    ├─ Safe 示例: file_read, glob, grep, web_search
    ├─ Unsafe 示例: bash (rm -rf), file_edit (删改), 危险命令
    └─ 阈值: 可配置可信度
    ↓
[Safe] 自动允许 → 执行
[Unsafe] 询问用户 → 用户决定
```

#### 3. Custom 模式 (规则引擎)

```typescript
// ~/.claude/config.json

"toolPermissions": {
  "allow": [
    { tool: "file_read", paths: ["src/**", "docs/**"] },
    { tool: "bash", commands: ["npm", "git"] }
  ],
  "deny": [
    { tool: "bash", commands: ["rm", "sudo", "curl"] }
  ],
  "ask": [
    { tool: "file_edit" }  // 总是询问
  ]
}
```

#### 4. Bypass 模式 (高风险)

```
所有工具无条件允许 → 跳过权限对话框
警告: 仅在受信环境使用
```

### 危险工具识别

```typescript
const DANGEROUS_TOOLS = [
  'bash',           // 任意 shell 命令
  'powershell',     // Windows cmd
  'file_edit',      // 修改代码
  'file_write',     // 创建文件
]

const DANGEROUS_BASH_COMMANDS = /rm|sudo|chmod|chown|kill|dd|format|mkfs/i

// 额外的触发点
├─ 修改 .git/ 目录 → 警告
├─ 删除超过 10 个文件 → 警告
├─ 修改 package.json → 警告
├─ force-push 分支 → 警告
└─ 发送 Slack/Email → 警告
```

### 钩子系统 (Hooks)

```typescript
// 用户可配置的 shell 脚本钩子

module.exports = {
  hooks: {
    'user-prompt-submit-hook': {
      enabled: true,
      command: '~/.claude/hooks/validate-input.sh'
    },
    'pre-tool-call-hook': {
      enabled: true,
      command: '~/.claude/hooks/check-tool.sh'
    }
  }
}

// 钩子输入: JSON 格式
// 钩子输出: exit code + stdout
//   0 = 允许
//   1 = 拒绝
//   其他 = 显示错误信息
```

### 孤立权限处理

```
场景: 会话在显示权限对话框时中断

问题:
├─ 用户未做出选择
├─ 工具调用悬而未决
└─ 会话恢复时状态不明确

解决:
├─ OrphanedPermission 状态
├─ 自动进度追踪
├─ 恢复时重新提示用户
└─ 或根据 auto-mode 规则决定
```

---

## 记忆系统

### MEMORY.md 机制

```
~/.claude/MEMORY.md (最多 200 行 或 25KB)
    ↓
loadMemoryPrompt()
    ├─ 解析 frontmatter 元数据
    ├─ 提取 MEMORY.md 主体
    ├─ 截断过长内容 (超过 200 行或 25KB)
    └─ 返回作为系统提示词一部分
    ↓
包含在每次 API 请求中
    ├─ 之前: cacheScope: 'global'
    ├─ 之后: cacheScope: 'none' (动态)
    └─ 大小: ~2-5KB 的 token

更新机制:
├─ 用户手动编辑 MEMORY.md
├─ 自动内存系统 (feature: AUTO_MEMORY)
│  ├─ 每个会话结束时运行
│  ├─ 总结关键信息
│  └─ 追加/更新内存文件
└─ 团队内存 (feature: TEAMMEM)
   ├─ 共享团队级记忆
   └─ 同步到多个工作区
```

### 内存内容示例

```markdown
# MEMORY.md

## 项目架构
- Backend: Node.js Express + PostgreSQL
- Frontend: React 18 + TypeScript
- Key directories: src/api/, src/ui/, database/migrations/

## 风格约定
- 函数名: camelCase
- 组件名: PascalCase
- 常量: UPPER_SNAKE_CASE

## 已知 Bug
- Issue #234: 内存泄漏在长运行查询中
  解决方案: 使用连接池，见 src/db/pool.ts

## 部署相关
- Prod 环境: AWS Lambda + RDS
- Staging: Heroku
- CI/CD: GitHub Actions (/.github/workflows/)
```

### 自动内存提取

```
convertationLogSession(会话历史)
    ↓
extractMemories.ts
    ├─ 分析每条消息和工具调用
    ├─ 识别关键信息:
    │  ├─ 发现的新架构元素
    │  ├─ 项目特定约定
    │  ├─ 遇到的问题及解决方案
    │  ├─ 用户指定的首选项
    │  └─ 重复出现的代码模式
    │
    ├─ 按类别分组
    └─ 格式化为 MEMORY.md 片段
    ↓
合并到现有 MEMORY.md
    ├─ 追加新信息
    ├─ 更新已有部分
    └─ 去重
    ↓
标记关键段落
├─ 最高优先级: 安全关键、修复建议
├─ 高优先级: 架构、约定
└─ 低优先级: 上下文信息
```

---

## 特性向量与 Feature Gates

Claude Code 使用 Bun 的 `feature()` 编译时宏实现死代码消除（DCE）：

```typescript
// src/commands.ts

const briefCommand = feature('KAIROS') || feature('KAIROS_BRIEF')
  ? require('./commands/brief.js').default
  : null

// 编译时:
// - feature('KAIROS') = true → 包含 brief 命令代码
// - feature('KAIROS') = false → 完全去除代码 (0 字节开销)
```

### 主要特性门控

| 特性 | 默认 | 说明 |
|------|------|------|
| **KAIROS** | ❌ | 助手模式 (持续运行后台agent) |
| **PROACTIVE** | ❌ | 主动代理 (自主工作模式) |
| **COORDINATOR_MODE** | ❌ | 多Agent协调 |
| **VOICE_MODE** | ❌ | 语音输入/输出 |
| **BRIDGE_MODE** | ❌ | IDE Bridge (CCR) |
| **DAEMON** | ❌ | 后台守护进程 |
| **TRANSCRIPT_CLASSIFIER** | ❌ | 自动权限分类 |
| **WORKFLOW_SCRIPTS** | ❌ | Workflow 脚本系统 |
| **EXPERIMENTAL_SKILL_SEARCH** | ❌ | 技能发现工具 |
| **CACHED_MICROCOMPACT** | ❌ | 缓存压缩配置 |
| **HISTORY_SNIP** | ❌ | 历史片段化 |
| **VERIFICATION_AGENT** | ❌ | 自主代码验证 Agent |
| **TOKEN_BUDGET** | ❌ | Token 预算模式 |
| **AGENT_TRIGGERS** | ❌ | Cron/触发器系统 |
| **UDS_INBOX** | ❌ | 统一消息系统 |

### 条件导入与模块加载

```typescript
// 特性门控导入示例

/* eslint-disable @typescript-eslint/no-require-imports */
const assistantModule = feature('KAIROS')
  ? require('./assistant/index.js') as typeof import('./assistant/index.js')
  : null

const coordinatorModeModule = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js') as typeof import('./coordinator/coordinatorMode.js')
  : null
/* eslint-enable @typescript-eslint/no-require-imports */

// 条件调用
if (assistantModule && isAssistantMode()) {
  assistantModule.initializeAssistant()
}
```

### GrowthBook 功能门控

```typescript
// 运行时 GrowthBook 门控

const isAutoModeEnabled = await checkGate_CACHED_OR_BLOCKING('tengu_auto_permission_mode')
//                                         │                  │
//                                         │                  └─ 门控 ID
//                                         └─ 首选检查缓存(快)/更新版本(必要)

// 支持
├─ 属性目标 (属于哪个用户/组织)
├─ 百分比汇总 (50% → 50% 用户启用)
├─ A/B 测试 (variant A, B, C, ...)
└─ 规则引擎 (if-else 条件)

// 常见门控:
├─ tengu_auto_permission_mode (自动权限)
├─ tengu_fast_mode (快速模式)
├─ tengu_coordinator_mode (协调器)
├─ tengu_scratch (Scratchpad)
├─ tengu_hive_evidence (验证 Agent)
└─ ... 频繁更新
```

---

## 性能优化

### 启动性能优化

我们已经在[核心启动流程](#核心启动流程)中讨论过并行化。额外的优化包括：

| 优化策略 | 效果 | 实现 |
|---------|------|------|
| **Lazy 模块加载** | 减少初始 JS 包 | 条件 require()，延迟导入 |
| **Bun 编译** | 更快启动 vs Node.js | 原生 TypeScript 运行时 |
| **MDM 预读** | 避免同步阻塞 | startMdmRawRead() 并行 |
| **Keychain 预读** | 避免密钥链延迟 | startKeychainPrefetch() 并行 |
| **插件缓存** | 避免重新加载 | loadAllPluginsCacheOnly() |

### Query 性能优化

| 优化 | 原理 | 收益 |
|------|------|------|
| **Prompt Cache** | 缓存静态系统提示词 + 工具 | 减少 50% 输入输出成本 |
| **FileStateCache** | 避免重复文件 I/O | 节省磁盘访问 |
| **Token 预估** | 快速预测输出大小 | 更好的错误处理 |
| **上下文压缩** | 自动摘要旧消息 | 支持长会话 (无限) |
| **Snip 压缩** | 片段化删除冗余行 | 减少30-50% tokens |

### 内存管理

```typescript
// 长会话内存管理

消息超过 N 条 → AutoCompact
Query 结束 → flushSessionStorage() → gzip 压缩
会话结束 → 清空内存中的任务、工具、事件监听器

监测指标:
├─ HeapUsed / HeapMax
├─ 消息数 / 平均大小
├─ 文件缓存条目数
└─ 后台任务数
```

### AI 成本优化

```
1. 快速模式 (Fast Mode)
   - 较低成本模型或较低设置
   - 用于简单查询: ~50% 成本节省

2. 努力级别 (Effort)
   - user: 用户指定最小工作量
   - auto: 系统自适应
   - max: 使用全部能力

3. 缓存
   - 系统提示词缓存
   - 工具定义缓存
   - 最多节省成本 50-70%

4. 上下文管理
   - 自动压缩旧消息
   - 移除冗余 token
   - 长会话无额外成本

成本追踪:
├─ cost-tracker.ts
├─ 每次 API 调用更新
└─ 实时展示给用户
```

---

## 总结：Claude Code 的智能设计哲学

### 架构核心原则

1. **分层设计** - CLI/REPL → QueryEngine → 工具 → API
2. **工具优先** - 40+ 工具让 AI 主动完成任务（不只是聊天）
3. **可扩展性** - MCP 支持无限扩展功能，Skill 支持预定义操作
4. **安全权限** - 多层权限系统（自动、钩子、用户确认）
5. **上下文感知** - 自动收集项目信息、Git 状态、环境变量
6. **记忆持久化** - MEMORY.md 让 Claude "记住"项目跨会话
7. **成本优化** - Prompt cache、压缩、快速模式大幅降低成本
8. **IDE 一体化** - Bridge 系统与 VSCode 无缝集成

### 为什么这么聪明

| 因素 | 作用 |
|------|------|
| **多轮推理 + 工具反馈** | 不是一次性推理，而是迭代改进 |
| **权限确认** | 防止错误操作，安全无虞 |
| **记忆系统** | 跨会话学习，个性化工作 |
| **上下文管理** | AI 理解整个代码库的架构 |
| **自动分类** | 学习什么操作是安全的 |
| **并行与异步** | 利用 I/O 间隙加速启动 |
| **成本意识** | 自我约束，避免过度调用 API |

---

## 参考

- **源代码版本**: 2026 年 3 月 31 日泄露版
- **项目规模**: ~1,900 个文件 | 512,000+ 行代码
- **关键技术**: TypeScript | React | Bun | Claude API
- **主要贡献者**: Anthropic 团队

**文档生成时间**: 2026 年 3 月 31 日

---

*本文档是对 Claude Code 源码的深度分析，包含架构、设计模式、性能优化等方面的全球观点。*
