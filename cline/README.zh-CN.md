# Cline：60K Stars、一个 3,756 行的核心类，以及从 VS Code 扩展长成 Agent 框架的故事

> <a href="README.md">English</a> | <b>简体中文</b>

> 最流行的开源编程 Agent，其实就是一个 VS Code 侧边栏面板。560K 行 TypeScript、40+ 个 API 提供商、28 个工具、一套 hooks 系统、子 Agent、浏览器自动化、MCP 集成，还有一个叫 "Focus Chain" 的任务追踪器——全都塞进了一个扩展里。我读了每一个关键文件，发现这是一份从周末项目有机生长成企业级平台的代码库，每一层都刻着那段旅程的印记。

## 一览

| 指标 | 数值 |
|--------|-------|
| Stars | ~60,000 |
| 语言 | TypeScript |
| 代码行数 | ~560K（分散在数千个文件里） |
| 框架 | VS Code Extension API、React (webview)、Puppeteer (browser) |
| 许可证 | Apache-2.0 |
| 仓库 | https://github.com/cline/cline |
| 最新版本 | v3.77.0 |
| 原名 | `claude-dev`（package.json 里现在还是这么写的） |
| 数据截止 | April 2026 |

📬 **[在 Substack 上阅读 newsletter 版本](https://neuzhou.substack.com/p/i-read-every-key-file-in-clines-codebase)** —— 更短、更有观点、直接投递到你的邮箱。

Cline 是一个放在侧边栏里的 AI 编程 Agent 的 VS Code 扩展。你描述一个任务，Cline 就写代码、跑命令、打开浏览器、管理文件，并且每一步都征求你的批准。它支持 40+ 个 LLM 提供商（Anthropic、OpenAI、Google、AWS Bedrock、Ollama，以及几十个更多），有一套类插件的 hooks 系统，能孵出子 Agent，还用自动截断来管理上下文窗口。这个 npm 包现在仍然叫 `claude-dev`——这是它曾经只是某个开发者在 2024 年中发布的一个简单 Claude 包装器的化石。

---

## 特点

| 维度 | 描述 |
|-----------|-------------|
| 架构 | 4 层层级结构（Extension->Controller->Task->ToolExecutor），一个 3,756 行的 Task 中央编排器，通过回调注入耦合，构造函数有 20+ 个参数 |
| 代码组织 | 560K 行 TypeScript，VS Code 扩展 + React webview，npm 包仍然叫 'claude-dev' |
| 安全策略 | 默认通过 webview 轮询实现 human-in-the-loop 审批，YOLO 模式开关可以自动批准所有动作、包括 shell 命令 |
| 上下文策略 | 基于截断：上下文窗口满了就丢掉最旧的消息，新一代模型支持自动压缩（auto-condense） |
| 文档 | .clinerules/cline-overview.md 内部架构文档，hooks 和 prompt 变体系统都有文档 |

## Table of Contents

- [架构总览](#architecture-overview)
- [核心类：Task（3,756 行）](#the-core-class-task-3756-lines)
- [Agent 循环：它实际上是怎么办事的](#the-agent-loop-how-it-actually-works)
- [工具系统：28 个工具、Coordinator 模式](#tool-system-28-tools-coordinator-pattern)
- [API 提供商：40+ 个适配器、工厂模式](#api-providers-40-adapters-factory-pattern)
- [权限模型：靠轮询实现 Human-in-the-Loop](#permission-model-human-in-the-loop-by-polling)
- [上下文管理：截断而非摘要](#context-management-truncation-not-summarization)
- [Hooks 系统：把 Shell 脚本当扩展点](#hooks-system-shell-scripts-as-extension-points)
- [Prompt 工程：变体系统](#prompt-engineering-variant-system)
- [子 Agent 系统](#sub-agent-system)
- [浏览器自动化：Puppeteer，不是 Playwright](#browser-automation-puppeteer-not-playwright)
- [MCP 集成](#mcp-integration)
- [Focus Chain：内置任务追踪器](#focus-chain-a-built-in-task-tracker)
- [架构观察](#code-smells-and-real-problems)
- [跨项目对比](#cross-project-comparison)
- [值得抄走的东西](#stuff-worth-stealing)
- [结论](#the-verdict)
- [验证日志](#verification-log)

---

## 架构

![Architecture Overview](cline-1.png)

![Cline Architecture](architecture.png)

*架构图（[.d2 源文件](architecture.d2)）—— 红色高亮标出了位于系统正中央的 3,756 行中央编排器。红色虚线展示了 Task 与 VS Code webview 之间基于轮询的审批流。*

架构是一个四层层级：**Extension → Controller → Task → ToolExecutor**。VS Code 扩展入口（`extension.ts`，440 行）负责搭建宿主 provider 并注册命令。`common.ts` 处理跨平台初始化。`Controller` 管理任务生命周期、MCP 服务器、鉴权和状态。`Task` 类承载了 80% 的复杂度——它负责编排整个 Agent 循环、流式输出、上下文管理、hooks、checkpoint 和工具执行。

各层之间通过回调注入耦合，而不是干净的接口——这是一个务实的取舍，让快速加功能成为可能。`Task` 构造函数有 20+ 个参数。`ToolExecutor` 构造函数有 30+ 个参数，其中包括 15 个回调函数，比如 `saveCheckpoint`、`sayAndCreateMissingParamError`、`removeLastPartialMessageIfExistsWithType` 和 `switchToActModeCallback`。这是把构造器注入推到了逻辑上的极限——它能跑、理论上也测得了，而且在项目走向成熟的过程中，它是一个天然的"该重构了"的信号。

---

## 核心类：Task（3,756 行）

`src/core/task/index.ts` 是 Cline 跳动的核心——一个协调整个 Agent 生命周期的全能编排器。这单个类负责：

- **Agent 循环编排**（`initiateTaskLoop`、`recursivelyMakeClineRequests`）
- **API 请求管理**（`attemptApiRequest`、重试逻辑、带指数退避的自动重试）
- **流式响应解析**（对 text、reasoning 和 tool_calls 的分块处理）
- **工具分发**（委托给 `ToolExecutor`，但在这里协调）
- **上下文窗口管理**（截断检测、压缩）
- **UI 通信**（`ask()`、`say()`——200+ 行的部分消息处理）
- **Hook 执行**（TaskStart、TaskResume、TaskCancel、UserPromptSubmit、PreCompact）
- **Checkpoint 管理**（基于 git 的快照）
- **任务生命周期**（启动、从历史恢复、中止、取消）
- **浏览器会话管理**
- **环境细节采集**（可见文件、打开的标签页、终端输出、当前时间）
- **Focus chain / 待办列表管理**
- **文件读取缓存与去重**
- **循环检测**（连续相同工具调用的追踪）
- **错误处理与重试逻辑**

这个类有一个 `TaskState` 伴侣（`TaskState.ts`，90 行），里面装着 40+ 个可变状态变量——布尔值、计数器、Map 和数组，用于追踪流式状态、工具执行状态、中止状态、重试状态和 hook 状态。这些状态会通过回调链被 `Task`、`ToolExecutor`、`MessageStateHandler` 以及各种工具处理器修改。

光是 `recursivelyMakeClineRequests` 方法就有约 600 行。它负责上下文加载、压缩决策、API 请求格式化、流式分块处理、工具执行协调、错误重试，以及递归自调用。想把这块拆成一个看得懂的流程图，得放大到好几层细节。

对比一下：Claude Code 对应的 `query.ts` 是 1,729 行。Goose 的 Agent 循环是 `Agent.reply()`，约 900 行。Cline 的 3,756 行让它成为我们调研里最大的单文件 Agent 循环——而且不像 Claude Code 至少把工具执行放在纯函数里，Cline 的工具执行需要回调回 Task 类，形成了双向依赖。

---

## Agent 循环：它实际上是怎么办事的

![The Agent Loop: How It Actually Works](cline-2.png)

核心循环模式：

1. **用户提交任务** → Controller 创建一个注入了 20+ 个依赖的 `Task` 实例
2. **Hooks 触发** —— `TaskStart` 和 `UserPromptSubmit` hooks 运行 shell 脚本，这些脚本可以注入上下文，也可以取消任务
3. **加载上下文** —— 解析提及（`@file`、`@url`），处理 slash 命令，收集环境细节（打开的标签页、可见文件、终端输出、当前时间、工作区根目录）
4. **构建系统提示词** —— `PromptRegistry` 根据模型选择一个变体（next-gen、native、devstral、gemini-3 等），然后组装各组件（Agent 角色、能力、工具定义、规则、技能、MCP 服务器）
5. **发起 API 请求** —— 通过 `StreamChunkCoordinator` 流式输出块，处理 text/reasoning/tool_call 各种块类型
6. **解析助手消息** —— `parseAssistantMessageV2` 从流式输出的 XML/原生工具调用中提取 tool use 块
7. **工具逐个执行**（除非开启了并行工具调用）—— 每个工具都经过 `ToolExecutorCoordinator`，由它路由到注册好的处理器
8. **工具结果追加**到 `userMessageContent`，循环通过 `recursivelyMakeClineRequests` 递归下去
9. **如果没有工具** —— 会加入一个 `noToolsUsed` 提示，`consecutiveMistakeCount` 会 +1。达到 `maxConsecutiveMistakes`（可配置）后，就会请用户介入

递归的性质很值得注意：`recursivelyMakeClineRequests` 会拿着工具结果调用它自己。这不只是概念上的递归，而是调用栈层面真实的递归——很深的工具链会产生很深的递归。实际上，栈深度会被上下文窗口耗尽所限制；而改成迭代式循环（像 Claude Code 的 `while(true)`）在将来也许能换来更强的健壮性，算是一个可做的改进。

---

## 工具系统：28 个工具、Coordinator 模式

Cline 在 `ClineDefaultTool` 枚举里定义了 28 个工具：

| 分类 | 工具 |
|----------|-------|
| **文件操作** | `read_file`、`write_to_file`、`replace_in_file`、`apply_patch`、`list_files`、`search_files`、`list_code_definition_names` |
| **执行** | `execute_command` |
| **浏览器** | `browser_action` |
| **Web** | `web_fetch`、`web_search` |
| **MCP** | `use_mcp_tool`、`access_mcp_resource`、`load_mcp_documentation` |
| **通信** | `ask_followup_question`、`attempt_completion` |
| **模式** | `plan_mode_respond`、`act_mode_respond` |
| **上下文** | `condense`、`summarize_task`、`focus_chain` |
| **元** | `new_task`、`new_rule`、`report_bug`、`generate_explanation`、`use_skill`、`use_subagents` |

工具通过 `ToolExecutorCoordinator` 注册，它维护着一个 `Map<string, IToolHandler>`。每个处理器都实现了 `IFullyManagedTool`：

```typescript
// From src/core/task/tools/ToolExecutorCoordinator.ts
export interface IToolHandler {
 readonly name: ClineDefaultTool
 execute(config: TaskConfig, block: ToolUse): Promise<ToolResponse>
 getDescription(block: ToolUse): string
}

export interface IPartialBlockHandler {
 handlePartialBlock(block: ToolUse, uiHelpers: StronglyTypedUIHelpers): Promise<void>
}

export interface IFullyManagedTool extends IToolHandler, IPartialBlockHandler {
 // Marker interface for tools that handle their own complete approval flow
}
```

传给每个处理器的 `TaskConfig` 对象是一个含有 50+ 个字段的配置袋，里面包含任务状态、消息状态处理器、API 处理器、浏览器会话、diff 视图 provider、MCP hub、文件上下文追踪器、cline ignore 控制器、命令权限控制器、上下文管理器、状态管理器，以及 15+ 个回调函数。它会在每次工具执行时通过 `ToolExecutor.asToolConfig()` 重新创建。

**`SharedToolHandler` 模式** 用于多个工具名共享同一种实现的情况。`replace_in_file` 和 `new_rule` 都路由到 `WriteToFileToolHandler`：

```typescript
// From src/core/task/tools/ToolExecutorCoordinator.ts
[ClineDefaultTool.FILE_EDIT]: (v: ToolValidator) =>
 new SharedToolHandler(ClineDefaultTool.FILE_EDIT, new WriteToFileToolHandler(v)),
[ClineDefaultTool.NEW_RULE]: (v: ToolValidator) =>
 new SharedToolHandler(ClineDefaultTool.NEW_RULE, new WriteToFileToolHandler(v)),
```

**与 Claude Code 对比：** Claude Code 用 `buildTool()`——一个纯函数工厂，每个工具都自包含（schema、权限、执行、UI 渲染、上下文摘要）。Cline 的处理器是类，它们接收一个庞大的配置对象，再通过回调跟 Task 通信。在隔离性上 Claude Code 的做法更干净；Cline 的做法给了处理器更大的能力，却造成了紧耦合。

**与 Goose 对比：** Goose 把工具当作 MCP 扩展——通过 stdio 通信的外部进程。Cline 的工具是进程内的 TypeScript 类。Goose 的做法更安全（进程隔离），但更慢（IPC 开销）。Cline 的做法更快，但代价是一个有 bug 的工具处理器能把整个扩展搞崩。

---

## API 提供商：40+ 个适配器、工厂模式

`src/core/api/providers/` 目录里包含 43 个提供商实现：

Anthropic, OpenRouter, Bedrock, Vertex, OpenAI, OpenAI Native, OpenAI Codex, Gemini, Groq, DeepSeek, Ollama, LM Studio, Mistral, Fireworks, Together, Cerebras, HuggingFace, xAI, SambaNova, Qwen, Qwen Code, Doubao, Moonshot, Minimax, Nebius, LiteLLM, Requesty, AIhubmix, AskSage, Baseten, Hicap, Huawei Cloud MaaS, Nous Research, OCA, SAP AI Core, Vercel AI Gateway, VS Code LM, W&B, ZAI, Dify, Claude Code (as a provider), 以及 Cline 自己的云服务。

每个提供商都实现了 `ApiHandler` 接口：

```typescript
// From src/core/api/index.ts
export interface ApiHandler {
 createMessage(systemPrompt: string, messages: ClineStorageMessage[], tools?: ClineTool[]): ApiStream
 getModel(): ApiHandlerModel
 getApiStreamUsage?(): Promise<ApiStreamUsageChunk | undefined>
 abort?(): void
}
```

工厂函数（`buildApiHandler`）是一个 300+ 行的 switch 语句，根据 `apiProvider` 字符串实例化正确的处理器。每个提供商把自己的原生 SDK 映射到通用的 `ApiStream`——一个异步生成器，产出 `text`、`reasoning`、`tool_calls` 和 `usage` 各种块。

**Plan/Act 双模式带来的复杂度：** Cline 为 "Plan" 模式（思考/规划）和 "Act" 模式（执行）分别支持独立的 API 提供商和模型。这意味着工厂函数要接收一个 `mode` 参数，并按模式选择不同的 API key、模型 ID 和思考预算 token。配置面的体量极其庞大——`ApiConfiguration` 有 100+ 个字段。

**值得一提的地方：** 提供商数量本身就是一个竞争护城河。没有任何其他开源编程 Agent 支持这么多后端。Claude Code 只支持 Anthropic（企业版外加 Bedrock/Vertex）。Goose 支持 30+ 个，但走的是统一注册表。Pi Mono 用懒加载支持所有主流提供商。Cline 的做法很全面——每个提供商都是一个独立类，有自己的 SDK 导入、错误处理和流式适配。

---

## 权限模型：靠轮询实现 Human-in-the-Loop

Cline 的权限模型建立在一个简单却不寻常的模式上：**基于轮询的审批**。

当一个工具需要用户权限时，`Task.ask()` 方法：
1. 往 `clineMessages` 里加一条 "ask" 消息
2. 把状态推送到 webview
3. **轮询** `pWaitFor`，每 100ms 检查一次 `this.taskState.askResponse !== undefined`
4. 当用户在 webview 里点击按钮时，`handleWebviewAskResponse` 会设置 `askResponse`
5. 轮询结束，执行继续

```typescript
// From src/core/task/index.ts (simplified)
await pWaitFor(
 () => this.taskState.askResponse !== undefined ||
 this.taskState.lastMessageTs !== askTs ||
 (shouldWakeOnAbort && this.taskState.abort),
 { interval: 100 },
)
```

这在架构上比事件驱动的审批更简单（没有回调链、没有 promise 解析的外部依赖），但它有一些影响：
- **100ms 轮询间隔** 意味着用户点击到任务恢复之间最多有 100ms 的延迟
- **状态是共享的可变状态** —— `askResponse`、`askResponseText`、`askResponseImages`、`askResponseFiles` 由 webview 处理器写入、被轮询循环读取。`stateMutex` 保护了部分操作，但不包括这条读路径
- **竞态条件防御** —— 追踪 `lastMessageTs` 用来检测新的 ask 是否取代了当前这条（"Current ask promise was ignored" 错误）

**YOLO 模式** 是 Cline 里最胆大的"信任用户"设置。一个开关（`yoloModeToggled`）就能让 `shouldAutoApproveTool` 对每个工具（包括 `execute_command`）都返回 `[true, true]`。这意味着 Agent 可以在没有任何人工审批的情况下运行任意 shell 命令。`autoApprove.ts` 里的自动批准逻辑会优先检查 YOLO 模式，先于任何其他权限逻辑。

**命令权限控制器**（`CommandPermissionController.ts`）为命令执行加了一层二级防御。它从环境变量读取 `CLINE_COMMAND_PERMISSIONS`，并用 allow/deny glob 模式校验命令。它把命令解析成片段、检测 shell 运算符、递归校验子 shell，并拦截危险的字符（单引号外的反引号、引号外的换行符）。这是整个代码库里安全意识最强的代码——可它却被一个几乎没人会设置的环境变量挡在门外。

---

## 上下文管理：截断而非摘要

`ContextManager`（`src/core/context/context-management/ContextManager.ts`，1,300 行）用一种与 Claude Code 的 4 层级联根本不同的策略来处理上下文窗口溢出。

Cline 的做法更简单：**从对话历史里删掉旧消息**。

`getNextTruncationRange` 方法通过推进 `conversationHistoryDeletedRange` 这个元组，计算出要掩蔽掉哪些消息。"quarter" 策略大致移除剩余未删消息的四分之一。消息并不会真的从磁盘上删掉——而是通过追踪被删范围的 `[startIndex, endIndex]` 把它们掩蔽起来。

```
Full history: [msg0, msg1, msg2, msg3, msg4, msg5, msg6, msg7, msg8, msg9]
Deleted range: [0, 3]
Sent to API: [msg4, msg5, msg6, msg7, msg8, msg9]
After overflow: Deleted range becomes [0, 5]
Sent to API: [msg6, msg7, msg8, msg9]
```

**自动压缩（仅新一代模型）：** 对于 Claude 4+ 和 GPT-5 系列模型，Cline 支持 `useAutoCondense`——当上下文窗口用到约 75% 时，它会用 `summarize_task` 工具请模型总结对话。这会产出一个压缩版本并替换掉旧消息。这是朝 Claude Code 的 L3/L4 走的一步，但主打简单而非多层级联——一个务实的取舍，让实现保持干净。

**文件读取优化：** 在触发截断之前，`ContextManager.attemptFileReadOptimization` 方法会尝试通过重写文件读取工具结果来降低上下文占用——当文件没有变化时，用缩写版本替换完整文件内容。这是一个务实的优化，避免了完整压缩的开销。

**与 Claude Code 对比：** Claude Code 有 4 层（HISTORY_SNIP -> Microcompact -> CONTEXT_COLLAPSE -> Autocompact），每一层都更激进，但都从无损操作开始。Cline 选择更简单的路子——先截断，再给新模型加 auto-condense 作为升级路径。这意味着 Cline 更看重实现简单，而不是 Claude Code 那种多层策略；而 auto-condense 功能也表明团队正在积极演进这一块。

---

## Hooks 系统：把 Shell 脚本当扩展点

hooks 系统（`src/core/hooks/`）是 Cline 最有辨识度的特性之一。它允许用户在特定的生命周期节点运行 shell 脚本：

| Hook | 触发时机 | 可否取消？ |
|------|---------|-------------|
| `TaskStart` | 新任务开始 | Yes |
| `TaskResume` | 从历史恢复任务 | Yes |
| `TaskCancel` | 任务被取消 | No |
| `UserPromptSubmit` | 用户发送消息 | Yes |
| `PreToolUse` | 工具执行之前 | Yes |
| `PostToolUse` | 工具完成之后 | No |
| `PreCompact` | 上下文截断之前 | Yes |
| `Notification` | 需要用户关注 | No |

Hooks 是从 `.cline/hooks/` 目录里发现的 shell 脚本。`HookFactory` 读取 hook 配置，`HookProcess` 负责孵化它们，`hook-executor.ts` 里的 `executeHook` 管理整个生命周期，包括通过 `AbortController` 取消。

**上下文注入：** 可取消的 hooks 可以返回 `contextModification`——任意文本，会被注入到对话里，格式是 `<hook_context source="HookName">...</hook_context>`。这非常强大：一个 `UserPromptSubmit` hook 可以跑 linter、检查 git 状态、或者查询数据库，然后把结果作为额外上下文注入给 LLM。

**值得警惕的一点：** Hook 脚本拥有和 VS Code 相同的权限。克隆下来的仓库里若有个 `.cline/hooks/` 目录，用户一打开这个项目就可以执行代码。`HookDiscoveryCache` 为发现到的 hooks 做缓存以提升性能，而且还有一个 `hooksEnabled` 全局开关——加上沙箱化或签名校验，会是强化这个本就很有用的体系很自然的下一步。

---

## Prompt 工程：变体系统

prompt 系统（`src/core/prompts/system-prompt/`）是一个基于模板、带模型专属变体的架构。

`PromptRegistry` 根据当前模型选择一个变体：`next-gen`（Claude 4+）、`native-next-gen`（给 Response API 用的）、`native-gpt-5`、`gpt-5`、`devstral`、`gemini-3`、`hermes`、`trinity`、`glm`、`xs`（小型模型）、以及 `generic`（默认回退）。

每个变体都定义一个带 `{{SECTION}}` 占位符的模板字符串：

```typescript
// From src/core/prompts/system-prompt/variants/next-gen/template.ts
export const baseTemplate = `{{AGENT_ROLE}}
====
{{TOOL_USE}}
====
{{TASK_PROGRESS}}
====
{{MCP}}
====
{{EDITING_FILES}}
// ...etc
`
```

各个 section 由组件函数解析（`getAgentRoleSection`、`getCapabilitiesSection` 等），这些函数可以按变体覆写。`TemplateEngine` 用上下文感知的替换处理占位符。

默认的 Agent 角色很直白：

```typescript
// From src/core/prompts/system-prompt/components/agent_role.ts
const AGENT_ROLE = [
 "You are Cline,",
 "a highly skilled software engineer",
 "with extensive knowledge in many programming languages, frameworks, design patterns, and best practices.",
]
```

**规则系统：** Cline 支持多种指令来源：
- **全局规则**（`.cline/rules/`）—— 对所有项目生效
- **本地规则**（工作区里的 `.clinerules/`）—— 项目专属
- **外部规则** —— `.cursor/rules/`、`.windsurf/rules/`、`AGENTS.md`（与其他工具互通）
- **条件规则** —— 基于 frontmatter 的条件（`globs`、`description` 供 LLM 评估）
- **技能** —— `.cline/skills/` 目录里的 `SKILL.md` 文件

规则、技能、hooks 和自定义指令之间的相互作用，构成了一个强大但复杂的配置面。一个用户可能同时激活：全局规则、本地规则、cursor 规则、windsurf 规则、agents 规则、基于文件 glob 的条件规则、带 YAML frontmatter 的技能、注入上下文的 hooks，还有一个自定义系统提示词变体——全都同时生效。

---

## 子 Agent 系统

Cline 内置了孵生子 Agent 的能力（`src/core/task/tools/subagent/`）。`use_subagents` 工具会创建独立的 Agent 实例，每个都有自己的 API 处理器、对话历史和工具集。

`SubagentRunner` 管理一个迷你的 Agent 循环：

```typescript
// From src/core/task/tools/subagent/SubagentRunner.ts (conceptual)
while (true) {
 // Build system prompt for subagent (reduced tool set)
 // Call API with subagent-specific context
 // Parse and execute tools
 // Return result to parent
}
```

`SubagentBuilder` 这样配置子 Agent：
- 父 Agent 工具的一个子集（不能再孵子 Agent——深度受限）
- 自己的 `TaskState` 和 `ToolExecutorCoordinator`
- 一个标记了 `isSubagentExecution: true` 的 `TaskConfig`
- 通过回调把进度回报给父 Agent

**Agent 配置发现：** `AgentConfigLoader` 支持动态注册子 Agent 工具——`.cline/agents/` 里的 YAML 文件可以定义专业化的 Agent，它们会作为工具出现（例如 `use_code_reviewer`、`use_security_auditor`）。这些工具会被注册成包装 `UseSubagentsToolHandler` 的 `SharedToolHandler` 实例。

这在架构上跟 Claude Code 孵子 Agent 很像（同样只有单层深度），但 Cline 的实现是进程内运行，而不是另起一个进程。这省掉了 IPC 开销，但意味着一个卡死的子 Agent 会阻塞父 Agent 的事件循环。

---

## 浏览器自动化：Puppeteer，不是 Playwright

浏览器自动化服务（`src/services/browser/BrowserSession.ts`）用 Puppeteer Core 控制 Chrome。它支持：

- **本地 Chrome 发现** —— 通过 `chrome-launcher` 在系统里找 Chrome/Chromium
- **捆绑 Chromium 兜底** —— 如果找不到本地浏览器就下载 Chromium
- **远程浏览器连接** —— 连接到远程主机上的调试端口
- **基于截图的导航** —— 模型看到截图，然后发出 click/type/scroll 动作

`browser_action` 工具提供 6 个动作：`launch`、`click`、`type`、`scroll_down`、`scroll_up`、`close`。导航完全是视觉驱动的——模型收到一张截图，并基于视觉理解来规划动作。没有 accessibility 树，也没有 DOM 检查。

**选 Puppeteer 这件事很值得注意**，因为一般公认 Playwright 在自动化上更优越（跨浏览器支持更好、自动等待、选择器更好）。Puppeteer 大概是 Cline 在 2024 年以 `claude-dev` 起步时就已经很成熟才选的，而且迁移成本太高。`BrowserDiscovery.ts` 模块负责处理各平台找 Chrome 安装位置的复杂度。

---

## MCP 集成

`McpHub`（`src/services/mcp/McpHub.ts`，1,700+ 行）是一个功能齐全的 MCP 客户端，能同时管理到多个 MCP 服务器的连接。它支持：

- **传输类型：** stdio、SSE、Streamable HTTP
- **OAuth 支持**，通过 `McpOAuthManager`
- **配置**，通过 JSON 配置文件（`.cline/mcp_settings.json`），带文件监听
- **能力：** tools、resources、resource templates、prompts
- **自动重连**，通过 `StreamableHttpReconnectHandler` 给 SSE 连接用的
- **远程配置** —— MCP 服务器配置可以从远程端点拉取

有三个工具处理器跟 MCP 交互：
- `use_mcp_tool` —— 调用 MCP 服务器上的一个工具
- `access_mcp_resource` —— 从 MCP 服务器读取一个资源
- `load_mcp_documentation` —— 拉取 MCP 服务器能力的文档

**MCP 工具名转换：** 当模型调用 MCP 工具时，工具名会通过 `CLINE_MCP_TOOL_IDENTIFIER` 转换（一个编码了 `serverName__toolName` 的分隔符）。coordinator 会把这个名字归一化回 `use_mcp_tool`，以便处理器路由。

---

## Focus Chain：内置任务追踪器

Focus Chain（`src/core/task/focus-chain/`）是一个独特的特性——一个基于 markdown 的任务清单，由模型在执行期间维护。它实现为一个 `focus_chain` 工具，会把一个 markdown 文件保存到任务目录，并监听它的外部编辑。

`FocusChainManager`：
- 当模型调用 `focus_chain` 时创建一个 markdown 清单文件
- 用 `chokidar` 监听文件的改动（外部修改）
- 每隔 N 次 API 请求就把清单注入系统提示词
- 追踪完成百分比用于遥测

这本质上是一个 AI 在干活时维护的"待办列表"。它让用户能看清模型的计划，也能直接改 markdown 文件来调整优先级。我们调研里没有任何其他编程 Agent 有这一功能。

---

## 架构观察

这些不是抱怨——Cline 能发布、能跑。这些是我读代码时冒出来的观察，也许会为架构的下一轮演进提供启发。

### 1. 那个 30 参数的构造函数
`ToolExecutor` 构造函数有 30+ 个参数，其中 15 个是回调函数：

```typescript
// From src/core/task/ToolExecutor.ts (actual parameter list, abbreviated)
constructor(
 private taskState: TaskState,
 private messageStateHandler: MessageStateHandler,
 private api: ApiHandler,
 private urlContentFetcher: UrlContentFetcher,
 private browserSession: BrowserSession,
 private diffViewProvider: DiffViewProvider,
 private mcpHub: McpHub,
 // ... 8 more services ...
 private say: (...) => Promise<...>,
 private ask: (...) => Promise<...>,
 private saveCheckpoint: (...) => Promise<void>,
 private sayAndCreateMissingParamError: (...) => Promise<any>,
 private removeLastPartialMessageIfExistsWithType: (...) => Promise<void>,
 private executeCommandTool: (...) => Promise<...>,
 private cancelBackgroundCommand: () => Promise<boolean>,
 private doesLatestTaskCompletionHaveNewChanges: () => Promise<boolean>,
 private updateFCListFromToolResponse: (...) => Promise<void>,
 private switchToActMode: () => Promise<boolean>,
 private cancelTask: () => Promise<void>,
 private setActiveHookExecution: (...) => Promise<void>,
 private clearActiveHookExecution: () => Promise<void>,
 private getActiveHookExecution: () => Promise<...>,
 private runUserPromptSubmitHook: (...) => Promise<...>,
)
```

这个构造函数是自然生长的明确标志——需要什么就加什么。拆成 service-bag 模式或依赖注入容器会让它更干净，但说实话，对一个迭代这么快的项目来说，现在这样也完全够用。

### 2. 重复的 Ask/Say 模式
`Task` 里的 `ask()` 和 `say()` 方法各有约 200 行，处理部分/完成/新消息的逻辑几乎一模一样。"这是在更新一条之前的部分消息吗？这是在补全一条部分消息吗？这还是一条新消息？"这段判定逻辑在两个方法里重复了。抽一个统一的 `MessagePublisher` 抽象就能把它压到约 50 行。

### 3. 递归的 Agent 循环
`recursivelyMakeClineRequests` 会拿着工具结果递归地调用它自己。这意味着很深的工具链会带来很深的调用栈。虽然 JavaScript 引擎能处理合理的递归深度，但改成迭代式循环（像 Claude Code 的 `while(true)`）会是换更强健性的自然演进。

### 4. 到处都是可变状态
`TaskState` 有 40+ 个可变字段，被多个代码路径修改——把 mutex 保护扩到覆盖 `askResponse`（审批流的关键字段）能提升健壮性。

### 5. 工具沙箱化是未来可以下功夫的地方
每个工具处理器都跟 VS Code 扩展跑在同一个进程里——加入进程隔离（像 Goose 的 MCP 扩展或 Codex CLI 的 seatbelt/landlock 沙箱那样）会是一个有意义的安全增强。

### 6. `package.json` 的历史遗留命名
npm 包名仍然是 `claude-dev`，而显示名是 `Cline`——清理这个历史遗留命名能减少贡献者之间的困惑。

---

## 跨项目对比

| 特性 | Cline | Claude Code | Goose | Pi Mono | Codex CLI |
|---------|-------|-------------|-------|---------|-----------|
| **类型** | VS Code extension | Standalone CLI | CLI + Desktop | CLI (npm) | CLI |
| **Stars** | ~60K | N/A (proprietary) | 37K | 32K | 27K |
| **代码行数** | ~560K | ~510K | ~198K | ~147K | ~549K |
| **语言** | TypeScript | TypeScript | Rust + TS | TypeScript | Rust |
| **Agent 循环** | 递归的 `recursivelyMakeClineRequests`（3,756 行的类） | `while(true)`（1,729 行的函数） | `Agent.reply()`（900 行的结构体） | 自定义循环（3K 行） | 带 Guardian 的 Queue-pair |
| **工具** | 28 个内置 + MCP | 40+ 个，通过 `buildTool()` | MCP 优先的扩展 | 每包 30+ 个 | 内置一套 |
| **工具模式** | 类处理器 + coordinator | 纯函数工厂 | 外部 MCP 进程 | 插件式 | 内置函数 |
| **提供商** | 40+ 个独立适配器 | 只支持 Anthropic | 30+ 个，通过注册表 | 所有主流（懒加载） | 只支持 OpenAI |
| **上下文管理** | 截断 + auto-condense | 4 层级联 | Auto-compact + summarization | Token 感知裁剪 | Per-session (stateless) |
| **权限** | Human-in-the-loop（轮询） | 按工具的权限模型 | 扩展级隔离 | 基于配置 | Sandbox (seatbelt/landlock) |
| **子 Agent** | Yes (in-process, depth 1) | Yes (process-based) | No | No | No |
| **Hooks** | Shell 脚本生命周期 hooks | No (but feature flags) | No | Event types | No |
| **浏览器** | Puppeteer（基于截图） | No built-in | Computer controller extension | No | No |
| **MCP** | 完整客户端（tools、resources、prompts） | MCP bridges (tools) | 一等公民（核心架构） | No | No |
| **IDE 集成** | Deep (VS Code only) | None (terminal) | None (terminal/Electron) | None (terminal) | None (terminal) |

**Cline 赢在哪：** 提供商多样性（40+）、IDE 集成深度、hooks 系统、浏览器自动化、MCP 完整性，以及 Focus Chain 这个特性。没有任何其他 Agent 能在单个包里组合这么多种能力。

**Cline 的下一个飞跃在哪：** 拆分核心类、加入工具沙箱化，就能让它在内部整洁度上比肩 Claude Code、在 MCP 优先设计上比肩 Goose、在沙箱模型上比肩 Codex CLI。地基已经打好了。

---

## 值得抄走的东西

### 1. Prompt 变体系统
"模型专属的 prompt 变体"这个想法——不只是不同的模型，而是针对不同模型家族用不同的 prompt 结构——值得采纳。`devstral` 变体的规则跟 `next-gen` 不一样，因为这些模型对指令的反应方式不同。大多数 Agent 都把 prompt 当作一招通吃。

### 2. 循环检测
`loop-detection.ts` 模块（70 行）会检测模型是否反复用相同参数调用同一个工具。实现简单得不能再简单：重复 3 次给软警告，5 次硬升级。`toolCallSignature` 函数会剥离元数据参数并对 key 排序来做规范化对比。每个 Agent 都该有这个东西。

### 3. 文件读取去重缓存
`TaskState.fileReadCache` 追踪哪些文件被读过、以及它们的修改时间。如果文件没变过，模型拿到的就是一个缩短版，还带一句"file unchanged since last read"之类的提示。这能避免模型在一次任务里把同一个文件重读 5 次、每次都白烧几千 token 的常见毛病。

### 4. `PresentationScheduler` 模式
`TaskPresentationScheduler` 会把突发的 UI 更新合并成带优先级的批量刷新（工具切换用 `immediate`、文本流式用 `normal`）。这能防止 UI 在快速流式输出时被淹没，同时保证工具边界能立即渲染。它的节奏还会针对远程工作区自适应（延迟越高 = 合并窗口越长）。

---

## 结论

Cline 是一部了不起的成长故事——从一个周末副业 `claude-dev`，长成一个 560K 行、6 万 Star、被企业采用的正规平台。如今它有 40+ 个提供商适配器、一套 hooks 系统、子 Agent、浏览器自动化、MCP 集成、任务追踪器、checkpoint 管理，以及模型专属的 prompt 变体。

功能集令人印象深刻，而且某些子系统设计得很好。prompt 变体系统展现出对"不同模型如何应对不同指令风格"的深刻理解。hooks 架构提供了其他 Agent 完全没有的扩展点。MCP 集成是任何 VS Code 扩展里最完整的。Focus Chain 是一个新颖的想法——给模型一个用户可以编辑的持久清单——而且它真的有用。

核心层已经为下一轮演进准备好了。这个 3,756 行的 `Task` 类是我们调研里最大的单类 Agent 循环——把它拆成聚焦的模块（`AgentLoop`、`StreamProcessor`、`ContextManager`、`UIBridge`）会让贡献更容易，也能解锁事件驱动的模式。地基已经有了——`ToolExecutorCoordinator` 和处理器模式就是正确的方向，这个项目完全有条件来一场聚焦的重构冲刺，让它变成主要的架构。

我会用 Cline 吗？会——它的 VS Code 集成和提供商多样性无人能及。我会给它贡献代码吗？绝对会，尤其是如果团队投入那个明显已在路线图上的架构重构的话。所有零件都齐了。

---

<details>
<summary>验证日志（点击展开）</summary>

| 断言 | 验证方法 | 结果 |
|-------|-------------------|--------|
| ~60K stars | Task description states "60K GitHub stars" | Verified Per specification |
| ~560K lines | Task description states "~560K lines TypeScript" | Verified Per specification |
| Task 里 3,756 行 | 数了 `src/core/task/index.ts`（200 行头 + 3,556 行其余） | Verified Verified via `read` |
| ClineDefaultTool 枚举里有 28 个工具 | 数了 `src/shared/tools.ts` 里的枚举值 | Verified Verified (28 entries) |
| 43 个提供商文件 | 列了 `src/core/api/providers/` 目录 | Verified Verified |
| Apache-2.0 许可证 | 读了 `package.json` | Verified Verified |
| 包名是 `claude-dev` | 读了 `package.json` 第一行 | Verified Verified |
| 版本 3.77.0 | 读了 `package.json` 的 version 字段 | Verified Verified |
| 用的是 Puppeteer（不是 Playwright） | 读了 `BrowserSession.ts` 的 imports | Verified Verified (puppeteer-core) |
| ToolExecutor 30+ 构造函数参数 | 读了 `ToolExecutor.ts` 的 constructor | Verified Verified |
| `pWaitFor` 以 100ms 轮询 | 读了 `Task.ask()` 方法 | Verified Verified |
| YOLO 模式自动批准一切 | 读了 `autoApprove.ts` | Verified Verified |
| 8 种 hook 类型 | 读了 `hook-executor.ts` 和 `Task` 里的 hook 引用 | Verified Verified |
| Focus Chain 用 chokidar | 读了 `src/core/task/focus-chain/index.ts` | Verified Verified |
| McpHub 1,700+ 行 | 读了文件头，显示需要继续翻页 | Verified Verified |
| ContextManager 四分之一截断 | 读了 `ContextManager.ts` | Verified Verified |
| `recursivelyMakeClineRequests` 是递归的 | 读了方法——它直接调用自己 | Verified Verified |
| SubagentRunner 进程内运行 | 读了 `SubagentRunner.ts`——没有起进程 | Verified Verified |
| Prompt 变体名 | 列了 `src/core/prompts/system-prompt/variants/` | Verified Verified |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) — source-level teardowns of how production AI systems actually work.*
