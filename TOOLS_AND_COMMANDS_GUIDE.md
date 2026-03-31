# Claude Code Tools & Commands 完整指南

> 深度分析 Claude Code 40+ 工具和 50+ 命令系统的实现原理

---

## 目录

1. [Tools 工具系统详解](#tools-工具系统详解)
2. [Commands 命令系统详解](#commands-命令系统详解)
3. [工具执行引擎](#工具执行引擎)
4. [权限与验证](#权限与验证)
5. [进度报告与流式处理](#进度报告与流式处理)
6. [错误处理与重试](#错误处理与重试)
7. [高级特性](#高级特性)

---

## Tools 工具系统详解

### 核心类型系统

```typescript
// Tool 基础接口
export interface Tool {
  name: string
  description: string
  inputSchema: ToolInputJSONSchema
  
  handler(input: unknown, context: ToolUseContext): Promise<ToolResult>
  
  // 可选
  isEnabled?(context: ToolUseContext): boolean
  progressReport?(progress: ToolProgressData): void
  shouldStreamToolOutput?(): boolean
}

// ToolInputJSONSchema - JSON Schema for Claude API
export type ToolInputJSONSchema = {
  type: 'object'
  properties: {
    [key: string]: JSONSchema  // 每个参数的定义
  }
  required: string[]
}

// Tool 结果
export type ToolResult = 
  | { type: 'success', output: string | object, usage?: Usage }
  | { type: 'error', error: string }
  | { type: 'streaming', stream: AsyncIterable<string> }
```

### 文件操作工具详解

#### **FileReadTool** (file_read)

```typescript
// 输入 Schema
{
  type: "file_read",
  input: {
    path: "src/main.tsx"
  }
}

// 实现流程
FileReadTool.handler(input) {
  1. 验证路径权限
     ├─ 检查在允许目录范围内
     ├─ 检查不在禁止目录内 (.git, node_modules)
     └─ 展开相对路径
  
  2. 缓存检查 (FileStateCache)
     ├─ cache.get(canonicalPath)
     ├─ 检查 mtime 是否变化
     └─ 如果有效，返回缓存内容
  
  3. 文件系统读取
     ├─ readFileSync(path, 'utf-8')
     ├─ 处理编码错误
     └─ 限制文件大小 (默认 10MB)
  
  4. 内容规范化
     ├─ 移除 BOM
     ├─ 规范换行符
     └─ 移除尾随空白
  
  5. 更新缓存
     ├─ cache.set(path, {
     │    content,
     │    mtime: stat.mtimeMs,
     │    sha256: hash(content),
     │    isFromEdits: false
     │  })
     └─ 设置 TTL (会话结束或显式清除)
  
  6. 返回结果
     ├─ 内容
     ├─ 行数统计
     ├─ 大小
     └─ 缓存状态指示
}

// 缓存失效条件
├─ 外部修改: mtime 时间戳改变
├─ 用户编辑: isFromEdits=true 标记覆盖
├─ 显式清除: fileHistory 记录变更
└─ 会话结束: cache 完全清空
```

#### **FileEditTool** (file_edit)

最复杂的文件工具，支持块级编辑：

```typescript
// 输入 Schema
{
  type: "file_edit",
  input: {
    path: "src/main.tsx",
    edits: [
      {
        oldText: "const x = 1",
        newText: "const x = 2"
      }
    ]
  }
}

// 实现流程
FileEditTool.handler(input) {
  1. 预处理
     ├─ 规范路径
     ├─ 检查权限
     ├─ 验证路径安全（非 .git 等）
     └─ 创建备份
  
  2. 加载文件
     ├─ cache.get(path) 或 readFile
     ├─ 如果来自编辑，使用缓存版本
     └─ 如果外部修改，警告冲突风险
  
  3. 执行编辑
     for each edit:
       ├─ 在文件中查找 oldText
       │  ├─ 精确匹配（默认）
       │  ├─ 容错匹配（允许空白差异）
       │  └─ 如果找不到，检查相似内容（模糊匹配）
       │
       ├─ 记录找到的位置
       ├─ 执行替换
       │  ├─ 使用 idx = content.indexOf(oldText)
       │  ├─ 替换为 newText
       │  └─ 更新 content
       │
       └─ 如果失败，返回详细错误
          ├─ 显示周围上下文
          ├─ 建议相似位置
          └─ 要求用户重新尝试
  
  4. 后处理
     ├─ 验证语法（如可能）
     ├─ 格式化 (prettier, black, 等)
     ├─ 保存到文件系统
     ├─ 更新缓存
     └─ isFromEdits = true  ← 标记来自编辑
  
  5. 返回结果
     ├─ 编辑的行号范围
     ├─ 修改前后的摘要
     ├─ 任何警告（冲突、格式化）
     └─ 建议的下一步
}

// 高级特性
├─ 自动格式化
│  ├─ 检测 prettier/black 配置
│  └─ 自动应用
│
├─ 多编辑原子性
│  ├─ 所有编辑成功 → 保存
│  ├─ 任何编辑失败 → 回滚整个文件
│  └─ 原子性避免部分修改
│
├─ 冲突检测
│  ├─ 编辑前后 mtime 比较
│  ├─ 哈希变化检测
│  └─ 警告外部更改
│
└─ 历史追踪
   ├─ 记录编辑的行号
   ├─ 支持 undo/redo (via fileHistory)
   └─ 会话结束时保存快照
```

#### **GlobTool** (glob)

```typescript
// 输入 Schema
{
  type: "glob",
  input: {
    pattern: "src/**/*.ts",
    maxResults: 100
  }
}

// 实现
GlobTool.handler() {
  ├─ 使用 ripgrep (ugrep) 的文件枚举
  ├─ 支持 glob 模式
  │  ├─ * 匹配任意字符（单层）
  │  ├─ ** 匹配多层目录
  │  ├─ ? 单字符
  │  └─ [...] 字符集
  │
  ├─ 遵守 .gitignore
  │  ├─ 自动排除 ignored 文件
  │  └─ 支持项目级 .globignore
  │
  ├─ 性能优化
  │  ├─ 使用原生 find/ugrep（比 Node.js fs 快）
  │  ├─ 流式处理大结果集
  │  └─ maxResults 限制防爆炸
  │
  └─ 返回
     ├─ 匹配的文件路径列表
     ├─ 总数
     └─ 是否被截断 (maxResults)
}
```

#### **GrepTool** (grep)

```typescript
// 输入 Schema
{
  type: "grep",
  input: {
    query: "TODO|FIXME",
    paths: ["src/**"],
    isRegex: true,
    maxResults: 50
  }
}

// 实现
GrepTool.handler() {
  ├─ 使用 ripgrep 搜索
  ├─ 正则表达式支持
  ├─ 上下文输出
  │  ├─ 每行匹配前后 N 行
  │  └─ 显示行号
  │
  ├─ 过滤规则
  │  ├─ 遵守 .gitignore
  │  ├─ 排除二进制文件
  │  └─ 排除特定扩展 (.o, .pyc, 等)
  │
  └─ 结果格式
     ├─ "path:line:column:text"
     ├─ 分组依文件
     └─ 行号可点击 (IDE 集成)
}
```

### 代码执行工具

#### **BashTool** (bash)

```typescript
// 输入 Schema
{
  type: "bash",
  input: {
    command: "npm test --watch"
  }
}

// 执行策略
BashTool.handler(input, context) {
  1. 权限检查
     ├─ 检查工具权限模式
     └─ 验证命令不在黑名单
        ├─ rm, sudo, chmod, kill, dd, ...
        └─ 构造的危险模式
  
  2. 沙箱化
     ├─ 在指定 cwd 执行
     ├─ 环境变量隔离
     │  ├─ 传递必要的 PATH, HOME, 等
     │  ├─ 继承项目 .env 变量
     │  └─ 继承所有安全的 process.env
     │
     ├─ 超时保护
     │  ├─ 默认 30 分钟超时
     │  ├─ 用户可配置
     │  └─ 终止进程
     │
     └─ 资源限制
        ├─ 内存: 4GB 限制
        ├─ CPU: 可选限制
        └─ 磁盘: 无限制 (用户 home)
  
  3. 执行
     ├─ spawn(command, options)
     ├─ 流式管道 stdout/stderr
     ├─ 实时进度报告
     └─ 错误处理
        ├─ 非零 exit code
        ├─ SIGTERM (超时)
        ├─ 崩溃信号
        └─ 内存超出
  
  4. 返回结果
     ├─ stdout 内容
     ├─ stderr 内容
     ├─ exit code
     ├─ 执行时间 (ms)
     └─ 成本 (无 token 成本)
}

// 特殊处理
├─ 交互式命令
│  ├─ 检测 stdin 需求
│  ├─ 标记为不支持
│  └─ 建议使用 REPL
│
├─ 长运行命令
│  ├─ 定期转储 stdout
│  ├─ 进度报告
│  └─ 允许用户中断
│
└─ 管道检测
   ├─ 自动转换为 bash -c
   └─ 支持复杂管道
```

#### **REPLTool** (repl, Ant-only)

```typescript
// 交互式 REPL 执行（Python, Node.js, Ruby, 等）

REPLTool.handler() {
  1. 识别语言
     ├─ 从输入代码检测
     ├─ 或显式指定语言
     └─ 支持: Python, Node.js, Ruby, Go, 等

  2. 初始化 REPL
     ├─ 启动解释器进程
     ├─ 加载项目特定配置
     │  ├─ Python: .env, requirements.txt, venv
     │  ├─ Node: package.json, node_modules
     │  └─ Ruby: Gemfile, bundler
     │
     └─ 设置上下文
        ├─ 导入常用库
        ├─ 定义辅助函数
        └─ 设置项目路径

  3. 执行代码
     ├─ 发送代码到 REPL stdin
     ├─ 捕获 stdout/stderr
     ├─ 状态持久化跨查询
     │  ├─ 变量定义
     │  ├─ 导入的模块
     │  └─ 类定义
     │
     └─ 支持 REPL 特定操作
        ├─ %time 计时
        ├─ %debug 调试器
        ├─ %load 加载文件
        └─ ...

  4. 返回结果
     ├─ 代码执行输出
     ├─ 任何侧效应（文件写入）
     └─ REPL 状态（持久化到下一个 turn）
}
```

### Agent 工具

#### **AgentTool** (agent)

生成并协调子 Agent 的核心工具：

```typescript
// 输入 Schema
{
  type: "agent",
  input: {
    subagent_type: "explore",  // explore | github | verify | ...
    request: "搜索项目中所有引用 Redis 的地方"
  }
}

// 执行流程
AgentTool.handler() {
  1. Agent 创建
     ├─ 分配唯一 AgentId
     ├─ 初始化 Agent 状态
     │  ├─ 名字 (自动生成或用户指定)
     │  ├─ 颜色 (随机分配给 UI)
     │  ├─ 上下文 (继承自父 Agent)
     │  └─ 工具集 (根据类型受限)
     │
     └─ 创建专用任务
        ├─ taskId = 新任务
        ├─ 关联 Agent
        └─ 状态 = "pending"

  2. Agent 启动模式
     ├─ FORK (后台)
     │  ├─ 立即返回，不等待完成
     │  ├─ 子 Agent 后台运行
     │  ├─ 结果异步传播
     │  └─ UI 显示后台指示
     │
     ├─ WAIT (前台，default)
     │  ├─ 阻塞等待 Agent 完成
     │  ├─ 实时显示 Agent 输出
     │  ├─ 支持中断 (Ctrl+C)
     │  └─ 返回完整结果
     │
     └─ SDK (异步等待)
        ├─ 返回 Agent 响应句柄
        ├─ 异步查询状态
        └─ 收集结果

  3. Agent 约束
     ├─ 允许工具列表
     │  ├─ file_read (总是)
     │  ├─ glob, grep (总是)
     │  ├─ bash (仅查询，无修改)
     │  ├─ agent (递归子 Agent)
     │  └─ send_message (主 Agent 通信)
     │
     ├─ 禁止工具
     │  ├─ 危险修改: file_edit, bash -c "rm/kill"
     │  ├─ 权限变更: chmod, chown
     │  └─ 某些系统调用
     │
     └─ 上下文限制
        ├─ max_tokens ~50K
        ├─ 自动压缩历史
        └─ 时间限制

  4. 通信
     ├─ MainAgent → SubAgent
     │  ├─ 初始请求
     │  ├─ 中途指令
     │  └─ 中断信号
     │
     └─ SubAgent → MainAgent
        ├─ 进度系统消息
        ├─ tool_call 结果
        ├─ 最终摘要
        └─ 任何问题

  5. 完成
     ├─ 等待 stop_reason !== "tool_use"
     ├─ 收集所有输出
     ├─ 组合成最终答案
     ├─ 更新父 Agent 上下文
     └─ 返回结果给 Claude
}

// 内置 Agent 类型
├─ Explore Agent
│  ├─ 目标：深度代码库探索
│  ├─ 策略：多轮搜索 + 文件读取
│  └─ 用途：大规模代码理解
│
├─ Verify Agent
│  ├─ 目标：验证实现正确性
│  ├─ 策略：运行测试、检查输出
│  └─ 用途：交付前验证
│
├─ GitHub Agent
│  ├─ 目标：GitHub 操作
│  ├─ 策略：PR, Issue, Comment
│  └─ 用途：自动化 GitHub 工作流
│
└─ 自定义 Agent
   ├─ 加载自 ~/claude/agents/
   ├─ 或 .claude/agents/
   └─ 项目特定能力
```

### 任务管理工具

#### **TaskTool 家族** (task_*, todo_write)

```typescript
// TaskCreate
{
  type: "task_create",
  input: {
    title: "实现用户认证",
    description: "添加 OAuth2 login flow",
    depends_on: [task_id_1],  // optional
    effort: "2h"  // optional
  }
}

// 执行 - 创建结构化任务状态
├─ 任务列表存储
│  ├─ 内存: AppState.tasks
│  ├─ 磁盘: ~/.claude/tasks.json
│  └─ 同步机制
│
├─ 任务属性
│  ├─ id (UUID)
│  ├─ title, description
│  ├─ status: pending | running | completed | failed
│  ├─ progress: 0-100%
│  ├─ 创建/修改时间
│  ├─ 依赖关系
│  └─ 关联输出文件
│
└─ 任务层级
   ├─ 平面列表
   └─ 支持子任务 (嵌套)

// TaskList - 列出所有任务
任务分组显示:
├─ 待处理 (pending)
├─ 进行中 (running)
├─ 已完成 (completed)
└─ 失败 (failed)

// TaskUpdate - 更新状态
更新可用字段:
├─ status 转换
├─ progress 更新
├─ 注释添加
└─ 重新估算时间

// TodoWrite - 轻量级清单
保存纯文本清单:
├─ [] 未完成项
├─ [x] 已完成项
└─ - 注释行
```

### 高级工具

#### **SkillTool** (skill)

```typescript
// 执行来自 /skills/ 目录的 prompt 技能

{
  type: "skill",
  input: {
    skillName: "/commit",
    skillArgs: "improve error handling"
  }
}

// 执行流程
SkillTool.handler() {
  1. 查找技能
     ├─ 搜索 /skills/ 目录
     ├─ 搜索插件技能
     └─ 搜索 MCP 技能

  2. 加载技能定义
     ├─ 解析 YAML 前言
     │  ├─ description
     │  ├─ parameters
     │  ├─ system_prompt
     │  └─ tools (可选子集)
     │
     └─ 获取技能内容 (prompt)

  3. 构建请求
     ├─ 验证参数 schema
     ├─ 注入系统提示词 (if skill定义)
     ├─ 替换参数占位符
     └─ 构建消息

  4. 执行 query()
     ├─ 如果 prompt 技能：expanding 为完整 prompt
     ├─ 传递给 Claude
     └─ 返回结果

  5. 后处理
     ├─ 格式化输出
     ├─ 捕获工具调用 (if 技能允许)
     └─ 返回结果
}

// 技能文件格式
/*
---
name: commit
description: Generate a meaningful commit message
parameters:
  changes: The specific changes made (string)
  scope: The scope of changes (optional)
---

Given these code changes:
{changes}

Generate a clear, atomic commit message following conventional commits.
Include the scope if provided: {scope}
*/
```

#### **SendMessageTool** (send_message, 内部)

```typescript
// Agent 间通信

{
  type: "send_message",
  input: {
    target_agent: "research-bot",  // Agent 名字或 ID
    message: "已找到 3 个相关文件，摘要如下..."
  }
}

// 执行
├─ 解析目标 Agent
│  ├─ 按名字查找
│  ├─ 按 ID 查找
│  └─ 如果不存在，报错
│
├─ 验证消息
│  ├─ 非空
│  ├─ 长度限制 ~10KB
│  └─ 无危险内容
│
├─ 入队消息
│  └─ 放入 Agent 的 message queue
│
└─ 异步传递
   └─ 下一个 turn 接收
```

#### **SyntheticOutputTool** (synthetic_output)

```typescript
// 强制结构化 JSON 输出

{
  type: "synthetic_output",
  input: {
    format: {
      type: "object",
      properties: {
        analysis: { type: "string" },
        score: { type: "number", minimum: 0, maximum: 100 },
        recommendations: { 
          type: "array",
          items: { type: "string" }
        }
      }
    },
    content: "..."
  }
}

// 机制
├─ 接收结构化 schema
├─ 强制 Claude 返回有效 JSON
│  ├─ Structured Output API
│  ├─ 验证 schema 合规
│  └─ 重试生成（如失败）
│
└─ 返回验证的 JSON
   └─ 下游消费无需再验证
```

---

## Commands 命令系统详解

### 命令类型与分类

```typescript
export type Command = promptCommand | localCommand | localJsxCommand

type promptCommand = {
  type: 'prompt'
  name: string
  description: string
  contentLength?: number        // 提示词长度
  progressMessage?: string      // 执行时的状态显示
  source: 'builtin' | 'plugin' | 'skills' | 'bundled' | 'mcp' | 'commands_DEPRECATED'
  loadedFrom: 'skills' | 'plugin' | 'bundled' | 'commands_DEPRECATED' | 'mcp'
  aliases?: string[]
  
  // 获取扩展的提示词
  getPromptForCommand(args: any[], context: CommandContext): Promise<string>
  
  // 可选
  hasUserSpecifiedDescription?: boolean
  whenToUse?: string
  disableModelInvocation?: boolean
  pluginInfo?: { pluginManifest }
}

type localCommand = {
  type: 'local'
  name: string
  description: string
  
  // 同步执行
  handler(args: any[], context: CommandContext): void
  
  source: 'builtin'
}

type localJsxCommand = {
  type: 'local-jsx'
  name: string
  description: string
  
  // 返回 Ink React 组件
  handler(args: any[], context: CommandContext): Promise<JSX.Element>
  
  source: 'builtin'
}
```

### 命令加载流程

```
getCommands(cwd)
    ├─ 缓存检查 (memoized by cwd)
    │
    ├─ 并行加载
    │  ├─ getSkills(cwd)  ← /skills/ 目录
    │  ├─ getPluginCommands()  ← 插件
    │  ├─ getMcpSkillCommands()  ← MCP
    │  └─ getWorkflowCommands()  ← Workflow
    │
    ├─ COMMANDS()  ← 内置命令列表
    │
    ├─ 过滤
    │  ├─ meetsAvailabilityRequirement()
    │  │  ├─ 'claude-ai': 仅 Claude.ai 用户
    │  │  ├─ 'console': 仅 API 用户
    │  │  └─ 其他...
    │  │
    │  └─ isCommandEnabled()
    │     ├─ feature gates (编译时)
    │     ├─ GrowthBook 功能开关
    │     └─ 用户设置
    │
    ├─ 去重
    │  └─ 同名命令保留优先级高的
    │
    └─ 返回有序列表
       └─ [dynamic skills, plugins, bundled, workflows, mcp, builtin]
```

### 内置命令详解 (50+)

#### 核心交互命令

```
/help
  - 显示可用命令列表
  - 支持搜索 (/help read 显示所有 read 相关)
  - 按类别分组显示

/init
  - 初始化项目
  - 创建 .claude/ 配置目录
  - 生成初始配置

/clear
  - 清除消息历史
  - 清除缓存 (FileStateCache)
  - 保留 MEMORY.md

/compact
  - 手动触发压缩
  - 摘要所有消息
  - 创建压缩边界
  - 显示节省的 token
```

#### 会话管理

```
/session
  - 列出活跃会话
  - 支持恢复会话
  - 创建新命名会话
  - 导出会话记录

/resume <sessionId>
  - 恢复之前的会话
  - 保留完整历史
  - 支持分支构建 (从中间点恢复)

/share
  - 上传会话到 Anthropic 服务器
  - 生成可共享 URL
  - 用于 bug 报告、示例共享
  - 隐私选项 (仅消息或含工具输出)
```

#### 配置命令

```
/config
  - 编辑 config.json
  - 支持 UI (jsx) 编辑
  - 验证 schema
  - 热重载设置

/settings <key> <value>
  - 快速设置单个选项
  - Tab 完成
  - 即时生效

/login / /logout
  - 认证管理
  - 支持多种认证方式
  ├─ 浏览器 OAuth
  ├─ API 密钥
  └─ 企业 SSO

/model <name>
  - 切换主循环模型
  - 读取可用模型
  - 验证模型有效性
  - 显示模型能力 (上下文, 输出 token)
```

#### Git 工作流命令

```
/commit
  - 生成提交消息
  - 分析 git diff
  - 建议原子性拆分
  - 支持自动 commit (--auto)

/review
  - 代码审查
  - 分析 PR diff
  - 返回反馈与改进建议

/branch <name>
  - 创建并切换分支
  - 基于当前分支
```

#### 文件操作命令

```
/files
  - 列出项目文件
  - 按文件大小排序
  - 显示修改时间
  - 完整路径

/diff [file]
  - 显示 git diff
  - 指定文件的改动
  - 颜色高亮 (彩色输出)

/copy
  - 复制最后 Assistant 消息
  - 支持 markdown / plaintext
  - 自动去除格式化符号
```

#### 成本与使用

```
/cost
  - 当前会话成本
  - 模型与 token 明细
  - 当月累计
  - 与配额比较

/usage
  - 详细使用统计
  - 按模型汇总
  - 按日期汇总
  - 趋势分析

/passes
  - 查询 pass 额度 (如有)
  - 显示有效期
  - 剩余次数
```

#### 任务与规划

```
/plan
  - 进入规划模式
  - 编辑工作计划
  - 支持结构化计划
  - 权限提升 → bypass

/tasks
  - 任务面板
  - 显示进度
  - 快速编辑
  - 排序与过滤

/exit-plan-mode
  - 离开规划模式
  - 恢复原权限
  - 保存计划
```

#### 诊断与调试

```
/doctor
  - 系统诊断
  - 检查环境
  ├─ Git 状态
  ├─ Node.js 版本
  ├─ 依赖完整性
  └─ 配置有效性

/status
  - 快速状态概览
  - 当前模型、会话、权限

/context
  - 显示系统上下文
  - Git 信息
  - 环境变量 (安全的)
  - 工作目录
```

#### 高级功能

```
/skills
  - 管理技能库
  - 显示可用技能
  - 刷新技能索引
  - 创建新技能

/mcp
  - 管理 MCP 服务器
  - 添加/移除配置
  - 列表连接的 MCP
  - 测试连接

/memory
  - 编辑 MEMORY.md
  - 查看当前记忆
  - 管理记忆文件

/theme
  - 切换颜色主题
  - 预览主题
  - 保存偏好

/vim
  - 切换 Vim 模式
  - 配置 Vim 键绑定
```

---

## 工具执行引擎

### Tool 匹配与验证

```typescript
// src/services/api/claude.ts

function toolMatchesName(requestedName: string, tools: Tools): Tool | undefined {
  // 精确名字匹配 (claude API 返回的工具名)
  
  // 1. 直接匹配
  for (const tool of tools) {
    if (tool.name === requestedName) {
      return tool
    }
  }
  
  // 2. 如果未找到，尝试别名
  for (const tool of tools) {
    if (tool.aliases?.includes(requestedName)) {
      return tool
    }
  }
  
  return undefined
}

// JSON Schema 验证
function validateToolCall(toolUse: ToolUseBlock): {
  valid: boolean
  errors?: string[]
} {
  const tool = toolMatchesName(toolUse.name, tools)
  if (!tool) {
    return { 
      valid: false, 
      errors: [`Unknown tool: ${toolUse.name}`]
    }
  }
  
  // 使用 ajv 验证输入 schema
  const validator = ajv.compile(tool.inputSchema)
  const valid = validator(toolUse.input)
  
  if (!valid) {
    return {
      valid: false,
      errors: validator.errorsText().split('\n')
    }
  }
  
  return { valid: true }
}
```

### 权限检查与执行

```typescript
// QueryEngine.ts 工具执行流程

async executeToolCall(toolUse: ToolUseBlock) {
  1. 工具匹配与验证
     ├─ toolMatchesName(toolUse.name)
     ├─ validateToolCall(toolUse)
     └─ 失败 → 返回 error tool_result
  
  2. 权限检查
     ├─ getPermissionResult(toolUse, context)
     │
     ├─ 权限模式检查
     │  ├─ 'default': 进入用户确认流程
     │  ├─ 'auto': 运行 ML 分类器自动判断
     │  ├─ 'bypass': 直接允许
     │  └─ 'custom': 检查规则
     │
     ├─ 权限钩子
     │  ├─ 执行 user-defined hook
     │  ├─ hook 可以拒绝
     │  └─ hook 输出作为下一步依据
     │
     └─ 用户对话框
        ├─ 显示工具名、参数
        ├─ 用户选择 Y/N
        └─ 返回决定
  
  3. 权限被拒
     ├─ 创建 tool_result (type: "object", content: "permission denied...")
     ├─ 记录拒绝 (permissionDenials)
     └─ 继续查询循环
  
  4. 权限允许 → 执行工具
     ├─ 查找工具的 handler
     ├─ 构建 ToolUseContext
     │  ├─ options: 工具选项
     │  ├─ abortController: 中断信号
     │  ├─ readFileState: 文件缓存
     │  ├─ getAppState/setAppState: 状态
     │  └─ ...
     │
     ├─ result = tool.handler(input, context)
     │
     ├─ 处理异步结果
     │  ├─ 等待 Promise
     │  ├─ 流式处理 (如支持)
     │  └─ 超时保护
     │
     ├─ 成本追踪
     │  └─ updateUsage(result.usage)
     │
     ├─ 创建 tool_result message
     │  ├─ type: 'object' | 'text'
     │  ├─ content: 结果内容
     │  └─ is_error: false (成功)
     │
     └─ 添加到消息历史
        └─ addToMessages(toolResultMessage)
}
```

---

## 权限与验证

### 权限规则引擎

```typescript
// src/utils/permissions/permissions.js

type ToolPermissionRule = {
  tool: string                 // 工具名
  paths?: string[]            // 路径 glob
  commands?: string[]         // bash 命令
  domains?: string[]          // URL 域名
  allowPartial?: boolean      // 允许部分匹配
}

// 规则来源
type ToolPermissionRulesBySource = {
  cli?: ToolPermissionRule[]   // --allow-tool, --deny-tool
  config?: ToolPermissionRule[]  // config.json
  policy?: ToolPermissionRule[]  // 企业政策 (MDM)
}

// 规则匹配逻辑
function checkPermissionRule(
  toolUse: ToolUseBlock,
  rule: ToolPermissionRule
): boolean {
  1. 工具匹配
     ├─ rule.tool === '*' → 匹配所有
     ├─ rule.tool === 'bash' && toolUse.name === 'bash' → 匹配
     └─ 否则 → 不匹配，返回 false
  
  2. 参数匹配 (如规则提供)
     ├─ 路径规则 (glob match)
     │  ├─ rule.paths = ['src/**']
     │  ├─ input.path = 'src/main.ts'
     │  └─ minimatch(input.path, rule.paths)
     │
     ├─ 命令规则 (regex 匹配)
     │  ├─ rule.commands = ['npm', 'git']
     │  ├─ input.command = 'npm install'
     │  └─ 检查开头
     │
     └─ 返回匹配结果
}

// 决策流程
function getPermissionResult(
  toolUse: ToolUseBlock,
  mode: PermissionMode,
  rules: ToolPermissionRules
): 'allow' | 'deny' | 'ask' {
  
  // 1. 检查 always_allow 规则
  for (const rule of rules.alwaysAllow) {
    if (checkPermissionRule(toolUse, rule)) {
      return 'allow'
    }
  }
  
  // 2. 检查 always_deny 规则
  for (const rule of rules.alwaysDeny) {
    if (checkPermissionRule(toolUse, rule)) {
      return 'deny'
    }
  }
  
  // 3. 按权限模式决策
  switch (mode) {
    case 'default':
      return 'ask'  // 总是问用户
    
    case 'auto':
      return await classifyToolUse(toolUse)  // ML 分类
    
    case 'bypass':
      return 'allow'  // 直接允许
    
    case 'custom':
      for (const rule of rules.alwaysAsk) {
        if (checkPermissionRule(toolUse, rule)) {
          return 'ask'
        }
      }
      return 'allow'  // 默认允许
  }
}
```

### 自动权限分类 (Auto Mode)

```typescript
// 基于 ML 模型的自动分类

async function classifyToolUse(toolUse): Promise<'allow' | 'deny'> {
  // 输入特征
  const features = {
    tool_name: toolUse.name,
    input_keys: Object.keys(toolUse.input),
    input_values_digest: hash(JSON.stringify(toolUse.input)),
    
    // 上下文
    recent_tool_calls: getRecentToolCalls(5),
    has_permission_denials: context.permissionDenials.length > 0,
    mode: context.toolPermissionContext.mode,
    
    // 危险信号
    contains_dangerous_command: checkDangerousPatterns(toolUse),
    affects_git_dir: toolUse.name === 'bash' && input.command?.includes('.git'),
    affects_home_dir: toolUse.name === 'bash' && input.command?.includes('~'),
  }
  
  // 调用分类模型
  const prediction = await classificationModel.predict(features)
  
  // 阈值决策
  if (prediction.confidence < confidence_threshold) {
    // 不确定 → 询问用户
    return 'ask'
  }
  
  return prediction.label === 'safe' ? 'allow' : 'deny'
}

// 模型特征重要性（示例）
feature weights:
  ├─ dangerous_command: 0.95  (最重要)
  ├─ tool_name: 0.85
  ├─ affects_git_dir: 0.80
  ├─ recent_denials: 0.70
  ├─ input_values: 0.50
  └─ context_info: 0.30
```

---

## 进度报告与流式处理

### 工具进度报告

```typescript
// Tool 可以报告进度

interface Tool {
  progressReport?(progress: ToolProgressData): void
}

// 进度类型
type ToolProgressData = 
  | BashProgress         // bash: percentage, current_command
  | FileReadProgress    // file_read: bytes_read, total_bytes
  | WebFetchProgress    // web_fetch: status, headers_received
  | AgentToolProgress   // agent: status, message_count
  | MCPProgress        // mcp: tool_calls, duration
  | ...

// 报告实现
BashTool.handler() {
  const proc = spawn(command)
  
  let bytes_processed = 0
  proc.stdout.on('data', (chunk) => {
    bytes_processed += chunk.length
    
    // 报告进度
    context.progressReport?.({
      type: 'bash',
      status: 'running',
      percentage: (bytes_processed / total_size) * 100,
      current_output_lines: output.split('\n').length
    })
  })
}

// UI 显示进度
ProgressBar 组件
  ├─ 显示百分比
  ├─ 预计剩余时间
  ├─ 当前状态文本
  └─ 允许中断 (Ctrl+C)
```

### 流式工具结果

某些工具支持流式输出：

```typescript
// WebFetchTool 可以流式返回大文件

type ToolResult =
  | { type: 'success', output: string }
  | { type: 'streaming', stream: AsyncIterable<string> }
  | { type: 'error', error: string }

// 消费流式结果
async for (const chunk of toolResult.stream) {
  // 增量处理每个块
  accumulate(chunk)
  
  // 可以中断
  if (shouldStop) break
}
```

---

## 错误处理与重试

### 工具执行错误分类

```typescript
// src/services/api/errors.ts

type ToolExecutionError = 
  | ValidationError        // Schema 不符
  | PermissionDeniedError // 权限拒绝
  | TimeoutError          // 执行超时
  | ResourceError         // 内存/磁盘满
  | InterruptedError      // 用户中止
  | InternalError         // 工具内部错误

// 错误响应
function buildToolResultForError(error: Error): ToolResultBlock {
  const errorType = categorizeError(error)
  
  // 不同错误类型的消息
  switch (errorType) {
    case 'validation':
      return {
        type: 'object',
        content: {
          error: 'Invalid input',
          details: error.message
        },
        is_error: true
      }
    
    case 'permission_denied':
      return {
        type: 'object',
        content: {
          error: 'Permission denied',
          request_user_confirmation: true
        },
        is_error: true
      }
    
    // ... 其他类型
  }
}
```

### 工具重试策略

```typescript
// 哪些错误可以重试

const RETRYABLE_TOOL_ERRORS = [
  'ECONNREFUSED',      // 连接拒绝 (MCP 服务器未就绪)
  'ECONNRESET',        // 连接重置
  'ETIMEDOUT',         // 连接超时
  'EHOSTUNREACH',      // 无法到达主机
  'ENOTFOUND',         // DNS 解析失败
]

// 重试配置
retry_config = {
  max_attempts: 3,
  initial_delay_ms: 500,
  backoff_multiplier: 2,  // 1s, 2s, 4s, ...
  max_delay_ms: 10000
}

// 实现
async executeToolWithRetry(tool, input, config) {
  for (let attempt = 1; attempt <= config.max_attempts; attempt++) {
    try {
      return await tool.handler(input, context)
    } catch (error) {
      if (!isRetryable(error) || attempt === config.max_attempts) {
        throw error
      }
      
      // 计算延迟
      const delay = Math.min(
        config.initial_delay_ms * Math.pow(config.backoff_multiplier, attempt - 1),
        config.max_delay_ms
      )
      
      // 等待后重试
      await sleep(delay)
    }
  }
}
```

---

## 高级特性

### 1. MCP 工具集成

MCP 工具通过动态加载外部工具扩展 Claude Code：

```
MCP 服务器 (Python, Node.js, ...)
    ├─ 定义一些工具
    └─ 通过 stdio/http 暴露
    ↓
MCPTool (claude_code 中)
    ├─ 连接 MCP 服务器
    ├─ 获取 listTools()
    └─ 每个 MCP 工具转为 Tool interface
    ↓
Claude API
    ├─ 调用 MCPTool with tool_name
    └─ MCPTool 内部调用 callTool(name, input)
    ↓
结果
    └─ 返回给 Claude
```

### 2. 工具权限规则链

支持来自多个来源的权限规则：

```
优先级 (高 → 低):

1. 明确拒绝规则 (always_deny)
   └─ 任何来源 (CLI > config > policy)

2. 明确允许规则 (always_allow)
   └─ 任何来源

3. 权限模式逻辑
   ├─ auto: 分类器决定
   ├─ default: 询问用户
   ├─ bypass: 直接允许
   └─ custom: 应用 always_ask 规则

4. 最终决定
   └─ 综合上述规则
```

### 3. 工具输出后处理

某些工具的输出会被自动处理：

```
工具执行完成
    ↓
OutputProcessing
    ├─ 格式化 (去除 ANSI 转义码)
    ├─ 截断 (超过限制)
    ├─ 缓存 (如需要)
    └─ 编码为 tool_result
    ↓
添加到消息历史
    └─ 继续查询循环
```

### 4. 工具发现与菜单

```
ToolSearchTool
    ├─ 全文搜索工具
    ├─ 按名字/描述
    └─ 返回匹配工具列表

用途:
├─ 模型发现新工具
├─ 用户搜索工具
└─ 推荐相关工具
```

---

## 常见模式与最佳实践

### Tool 编写最佳实践

```typescript
// ✅ 好的工具实现

export const MyTool: Tool = {
  name: 'my_tool',
  description: '一句话描述工具做什么',
  
  inputSchema: {
    type: 'object',
    properties: {
      required_param: {
        type: 'string',
        description: '清晰说明用途'
      },
      optional_param: {
        type: 'number',
        description: '...',
        default: 10
      }
    },
    required: ['required_param']
  },
  
  async handler(input, context) {
    try {
      // 1. 验证输入 (schema 已由 API 验证，但可额外检查)
      if (input.required_param.length === 0) {
        throw new Error('required_param 不能为空')
      }
      
      // 2. 权限检查 (可选，如需自定义)
      const canExecute = await context.canUseTool('my_tool')
      if (!canExecute) {
        throw new Error('Permission denied')
      }
      
      // 3. 主逻辑
      const result = await doWork(input)
      
      // 4. 成本追踪 (如适用)
      const usage = estimateUsage(input)
      
      // 5. 返回结果
      return {
        type: 'success',
        output: JSON.stringify(result),
        usage
      }
    } catch (error) {
      // 6. 错误处理
      return {
        type: 'error',
        error: error.message
      }
    }
  }
}

// ❌ 常见错误

// 错误 1: 未验证输入
handler(input) {
  return input.data.toUpperCase()  // 可能 null
}

// 错误 2: 同步阻塞操作
handler(input) {
  return fs.readFileSync(input.path)  // 应该用 async
}

// 错误 3: 忽略错误
handler(input) {
  const file = require(input.module_path)  // 可能抛异常
  return file.result
}

// 错误 4: 返回错误格式
handler(input) {
  return 'some result'  // 应该返回 ToolResult 类型
}
```

### Command 编写最佳实践

```typescript
// ✅ 好的 Prompt Command

export const mySkill: Command = {
  type: 'prompt',
  name: 'my_skill',
  description: '做什么的一句话',
  contentLength: 500,  // 提示词 token 数
  
  async getPromptForCommand(args, context) {
    // 1. 验证参数
    if (args.length === 0) {
      throw new Error('缺少必要参数')
    }
    
    // 2. 收集上下文信息
    const cwd = getCwd()
    const gitStatus = await getGitStatus()
    
    // 3. 构建清晰的提示词
    return `
你是一个代码审查专家。

当前项目: ${cwd}
Git 状态:
\`\`\`
${gitStatus}
\`\`\`

用户请求: ${args.join(' ')}

请进行代码审查并提供建议。
`.trim()
  }
}

// ✅ 好的 Local Command

export const myClear: Command = {
  type: 'local',
  name: 'my_clear',
  description: '清除某些状态',
  
  handler(args, context) {
    // 1. 验证参数
    const target = args[0] ?? 'cache'
    
    // 2. 执行操作
    if (target === 'cache') {
      context.readFileState.clear()
      console.log('✓ 缓存已清除')
    }
  }
}

// ✅ 好的 Local JSX Command

export const myConfig: Command = {
  type: 'local-jsx',
  name: 'my_config',
  description: '通过 UI 编辑配置',
  
  async handler(args, context) {
    const [section] = args
    
    return (
      <Box flexDirection="column">
        <Text>配置编辑: {section}</Text>
        <ConfigEditor section={section} context={context} />
      </Box>
    )
  }
}
```

---

## 总结

Claude Code 的 Tool 和 Command 系统设计的精妙之处：

1. **工具不仅仅是 API 包装器** - 每个工具都有权限检查、进度报告、错误恢复逻辑
2. **命令提供了多种扩展方式** - prompt (AI 可调用) / local (同步执行) / local-jsx (UI 渲染)
3. **权限系统多层防护** - 规则引擎 + ML 分类 + 用户确认 + 钩子脚本
4. **无限扩展能力** - MCP、插件、技能、工作流都能添加新工具与命令
5. **与 Claude API 紧密集成** - 工具直接转为 JSON Schema，无需额外适配层

这使得 Claude Code 不仅是一个 AI 助手，而是一个完整的开发平台，支持用户和第三方无限扩展其能力。
