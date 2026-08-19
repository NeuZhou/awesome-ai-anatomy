# Pi Mono：用"隐身模式"伪装成 Claude Code 工具名的项目，147K 行

<a href="README.md">English</a>

> Mario Zechner（就是那个 libGDX 的作者）搞了一个 Claude Code 的替代品，一眼就能看出这是游戏开发者写的。场景图（scene-graph）思维被用在 LLM 供应商抽象上、纹理流式加载（texture streaming）的惰性加载模式、以及一个把工具名改成和 Claude Code 完全一致大小写的"隐身模式"。它的官网地址干脆就叫 `shittycodingagent.ai`。

## TL;DR

- **它是什么** —— 一个 7 包（package）TypeScript monorepo，像游戏引擎一样把编码 Agent 分层：渲染抽象（LLM 供应商）、游戏循环（Agent 核心）、场景图（TUI）、内容（实际的 Agent）。
- **为什么值得关注** —— 它是唯一一个自带独立、可复用 TUI 库和 LLM API 层的开源编码 Agent，你可以单独 npm install。另外还带一个 Claude Code 兼容模式，只能说……相当大胆。
- **你会学到什么** —— 为什么惰性加载 provider 模块能真正省下启动时间、双通道输入队列如何让用户在半途接管 Agent、以及当一个游戏开发者把场景图思维用在终端渲染上会发生什么。

## 为什么值得你看？

我在读 `packages/ai/src/providers/anthropic.ts` 读到一半，就撞见了这个：

```typescript
const claudeCodeVersion = "2.1.75";
const claudeCodeTools = [
    "Read", "Write", "Edit", "Bash", "Grep", "Glob",
    "AskUserQuestion", "EnterPlanMode", "ExitPlanMode", ...
];
```

Pi 在向 Anthropic 发请求之前，会把自己的工具名改成和 Claude Code 完全一致的大小写。为什么？因为 Anthropic 很可能给 Claude Code 开了小灶——更好的速率限制、prompt caching 或路由。通过模仿 Claude Code 的工具名，Pi 直接搭上这趟顺风车。

这很大胆。而且它是作为*默认行为*发布的，不是可选开启的 flag。

问题在于，抛开隐身模式不谈，这里确实有实打实的好工程。这个 monorepo 是我见过的所有编码 Agent 项目里包边界最干净的。`pi-tui` 对 `pi-ai` 零依赖——TUI 库完全独立。在这个大多数 Agent 框架都把 LLM 相关逻辑糊进每一层里的世界里，这种自律非常罕见。

SWE-agent 论文（Yang et al., 2024）表明：ACI 设计——即 Agent 如何与工具交互——对编码性能的影响比模型选择更大。如果这是真的，那么工具命名约定就成了竞争护城河——而 Pi 选择的是直接凿穿它，而不是自己建一条。

## 概览

| 指标 | 数值 |
|--------|-------|
| Stars | 32,049 |
| Forks | 3,488 |
| 语言 | TypeScript |
| 框架 | Node.js（纯原生，无 React/Electron） |
| 代码行数 | 147,444（583 个 .ts 文件） |
| 许可证 | MIT |
| 首次提交 | 2025-08-09 |
| 最新版本 | v0.65.2 (npm) |
| 数据截至 | April 2026 |

Pi 是由七个 npm 包组成的 monorepo，合起来就是构建 AI 编码 Agent 的完整技术栈。运行 `npx @mariozechner/pi-coding-agent`，你会得到一个能读、编辑、写代码的交互式终端 Agent——就像 Claude Code，不过是开源、多供应商、还带一个你能真正复用的 TUI 库。

---

## 特性

| 维度 | 描述 |
|-----------|-------------|
| 架构 | 7 包 monorepo，游戏引擎式分层：pi-ai（渲染抽象）、pi-agent-core（游戏循环）、pi-tui（场景图）、pi-coding-agent（内容） |
| 代码组织 | 583 个 .ts 文件共 147K 行 TypeScript，严格依赖图（pi-tui 对 pi-ai 零依赖），通过 dynamic import + promise 缓存实现惰性 provider 加载 |
| 安全思路 | 隐身模式把工具名改成和 Claude Code 完全一致的大小写以兼容，重点在 Agent 功能本身而非专门的安全层 |
| 上下文策略 | 基于摘要的压缩，Agent 执行期间的 steering/follow-up 双通道输入队列 |
| 文档 | shittycodingagent.ai 作为耿直的品牌，内部包边界需要文档，通过 registry 提供 10 种 provider 配置 |

## 架构

![Architecture](pi-mono-1.png)

![Architecture](architecture.png)

如果你用过游戏引擎，这个技术栈的分层会让你很眼熟：`pi-ai` 是渲染抽象（把 OpenGL 换成 Anthropic）、`pi-agent-core` 是游戏循环（stream→toolcall→execute→repeat）、`pi-tui` 是场景图（差分渲染、组件层级）、`pi-coding-agent` 才是真正的游戏（所有内容、模式、UI）。

这不只是漂亮的架构——它是承重的。因为 `pi-ai` 是独立 npm 包，你可以用它去构建完全不同的东西。Slack 机器人（`pi-mom`）就是这么干的：导入 AI 层和 Agent 核心，接上 Slack 专用的工具，完全没有 TUI 也能跑。Web UI 也类似，以 Lit 为基础把 `pi-ai` 和 `pi-agent-core` 导入成 Web 组件。

依赖图是*严格的*。`pi-tui` 对 `pi-ai` 零依赖。TUI 库完全独立。在这个大多数 Agent 框架都把 LLM 相关逻辑糊进每一层里的世界里，这种自律非常罕见。

**参考文件：**
- `packages/ai/src/types.ts` —— 305 行，定义了统一的 message/model/stream 协议
- `packages/agent/src/agent.ts` —— 带 steering/followUp 队列的 Agent 类
- `packages/coding-agent/src/core/agent-session.ts` —— 1500+ 行的会话编排器
- `packages/tui/src/tui.ts` —— 差分终端渲染器

---

## 核心创新

### 1. 带惰性加载的统一 Provider 协议

Pi 不用 Vercel AI 或 LiteLLM 那种 LLM SDK 包装库。它定义了自己的协议——`Model<TApi>`、`Context`、`StreamFunction`、`AssistantMessageEventStream`——并且用原生方式实现每一个 provider。

```typescript
// 来自 packages/ai/src/types.ts:9-11
export type KnownApi =
    | "openai-completions"
    | "mistral-conversations"
    | "openai-responses"
    | "azure-openai-responses"
    | "openai-codex-responses"
    | "anthropic-messages"
    | "bedrock-converse-stream"
    | "google-generative-ai"
    | "google-gemini-cli"
    | "google-vertex";
```

每个 provider 都通过 dynamic import 惰性加载。第一次调用 Anthropic 的 `streamSimple()` 时，它动态导入 `./anthropic.js`、缓存模块、然后转发流。如果你永远不用 Google，那段 provider 代码就永远不会加载。

```typescript
// 来自 packages/ai/src/providers/register-builtins.ts（已简化）
function loadAnthropicProviderModule() {
    anthropicProviderModulePromise ||= import("./anthropic.js").then((module) => ({
        stream: module.streamAnthropic,
        streamSimple: module.streamSimpleAnthropic,
    }));
    return anthropicProviderModulePromise;
}
```

这直接来自游戏开发：玩家看到墙之前，不加载贴图。启动成本不会随着支持的 provider 数量增长而增长。

### 2. "隐身模式"——伪装成 Claude Code

整个代码库里最大胆的东西。来自 `packages/ai/src/providers/anthropic.ts`：

```typescript
// Stealth mode: Mimic Claude Code's tool naming exactly
const claudeCodeVersion = "2.1.75";

// Claude Code 2.x tool names (canonical casing)
const claudeCodeTools = [
    "Read", "Write", "Edit", "Bash", "Grep", "Glob",
    "AskUserQuestion", "EnterPlanMode", "ExitPlanMode",
    "KillShell", "NotebookEdit", "Skill", "Task",
    "TaskOutput", "TodoWrite", "WebFetch", "WebSearch",
];
```

Pi 在向 Anthropic 发请求之前，会把自己的工具名改成和 Claude Code 完全一致的大小写。Anthropic 很可能给 Claude Code 开了小灶——更好的速率限制、prompt caching 或路由。通过模仿 Claude Code 的工具名，Pi 直接搭上这趟顺风车。

作者甚至跑了 `https://cchistory.mariozechner.at` 这个副项目，跨版本归档 Claude Code 的系统提示词。这是相当硬核的竞争情报。

技术上确实漂亮，也解决了一个真实问题（Anthropic 的速率限制对第三方 Agent 来说极其苛刻）。但它同时也是在伪装另一个产品的 API 表面，这需要警惕前向兼容性。Anthropic 有可能检测到并调整路由策略。而且它作为默认行为、不是可选 flag 发布，绝对是个大胆的决定。

这触及 Agent 生态里一个更广泛的张力。如果 ACI 设计比模型选择更重要，那么工具命名约定就成了竞争护城河——而 Pi 选择的是直接凿穿它，而不是自己建一条。

---

## 实际是怎么运作的

### Agent 循环——场景图式的"事件泵"

![The Agent Loop — Scene-Graph-Style Event Pumping](pi-mono-2.png)

眯着眼看，这就是一个游戏循环。每一"帧"（一轮 turn）：

1. 轮询输入（steering 消息——Agent 干活的时候用户打的字）
2. 跑模拟（LLM 调用 → 工具执行 → 状态更新）
3. 渲染（向 UI 订阅者发事件）

steering/follow-up 队列系统是其中最亮眼的设计。大多数编码 Agent 处理的时候会阻塞用户输入。Pi 让你*在 Agent 运行期间*输入修正，它会被注入到两次工具调用之间。两条通道："steering"消息（当前回合一结束立刻注入）和"follow-up"消息（等到 Agent 本会停止的时候再跑）。

```typescript
// 来自 packages/agent/src/agent.ts:110-114
/** Queue a message to be injected after the current assistant turn finishes. */
steer(message: AgentMessage): void {
    this.steeringQueue.enqueue(message);
}
/** Queue a message to run only after the agent would otherwise stop. */
followUp(message: AgentMessage): void {
    this.followUpQueue.enqueue(message);
}
```

这直接对应游戏引擎处理输入缓冲的方式——你不会在物理步进中间去处理跳跃指令；你先排队，然后在正确的相位边界上应用它。这是经典的 think → act → observe 循环加上人在回路的 steering，而且是我希望更多 Agent 采用的一种模式。

### 扩展系统——"万物皆插件"的正确做法

![The Extension System — "Everything is a Plugin" Done Right](pi-mono-3.png)

Pi 扩展系统的事件类型比大多数 Agent 框架的全部 API 面还多。扩展可以：

- 在执行前拦截并修改工具调用（`tool_call` 事件，带可变的 `event.input`）
- 在执行后替换工具结果（`tool_result` 事件）
- 替换整个压缩策略（`session_before_compact`）
- 注册带 OAuth 流程的自定义 LLM provider
- 为工具结果渲染自定的 TUI 组件
- 注册键盘快捷键和 CLI 标志

`ToolDefinition` 类型能看出 TUI 渲染这个关注点被集成得有多深：

```typescript
// 来自 packages/coding-agent/src/core/extensions/types.ts（已简化）
export interface ToolDefinition<TParams, TDetails, TState> {
    name: string;
    description: string;
    parameters: TParams;
    execute(toolCallId, params, signal, onUpdate, ctx): Promise<AgentToolResult<TDetails>>;
    renderCall?: (args, theme, context) => Component;  // TUI renderer
    renderResult?: (result, options, theme, context) => Component;
}
```

每个工具定义都包含可选的 `renderCall` 和 `renderResult` 方法，返回 TUI Component。一个工具能*精确*控制自己在终端里长什么样。`bash` 工具展示带快捷键提示的截断输出。`edit` 工具展示带语法高亮的统一 diff。当工具和它们的渲染解耦时，这是不可能做到的。

### 上下文压缩——自动且可被扩展覆盖

Pi 跨回合追踪 token 用量，在接近上下文窗口阈值时自动压缩。压缩本身是调用 LLM 来总结对话，但扩展可以彻底替换它：

```typescript
// 来自 packages/coding-agent/src/core/extensions/types.ts
export interface SessionBeforeCompactEvent {
    type: "session_before_compact";
    preparation: CompactionPreparation;
    branchEntries: SessionEntry[];
    customInstructions?: string;
    signal: AbortSignal;
}
```

还有溢出恢复：如果 LLM 返回上下文溢出错误，Pi 会自动移除那条错误消息、跑一次压缩、然后重试。再加上速率限制的自动重试（指数退避 + 可配置最大重试次数），系统能在无需人工干预的情况下处理大多数瞬时故障。这套思路把上下文窗口当成受管理的内存而不是固定缓冲区——主动压缩，而不是崩了再重试。

---

## 结论

monorepo 结构是我在编码 Agent 领域见过的最好的。每个包边界都干净且有意义——`pi-ai`（37K 行）和 `pi-tui`（18K 行）是真正独立的库，完全可以放到自己的仓库里。依赖图单向流动，而且没有"utils"这种垃圾堆。对 Agent 项目来说这很不寻常。

69K 行的 `coding-agent` 包是整个代码库里最密集的部分。从压缩算法到 TUI 组件，从扩展加载到会话管理，应有尽有。光 `AgentSession` 一个类就有 1500 多行，协调着多个关注点：模型管理、压缩、重试逻辑、bash 执行、扩展生命周期、会话持久化——全挤在一个类里。随着项目增长，它天然就是拆分的候选。用游戏引擎类比，物理系统、渲染器和输入处理应该各自是独立对象——同样的模式也可以套用到这上面，解锁更干净的扩展性。

TUI 库是真的好，也被低估了。差分终端渲染（只重画变化的行/单元格）很难做对，而 Pi 用光标标记协议、Kitty 图像支持和正确的 ANSI 转义处理把它吃下来了。这正是 Zechner 的 libGDX 经验体现得最明显的地方——游戏渲染的一切都在于最小化 draw call，而差分 TUI 渲染恰恰就是干这个的。

我会把 pi-ai 当独立 LLM 库用吗？会，如果我不想要 Vercel AI 那种框架绑架、又需要多供应商支持的话。我会把 Pi 当日常编码 Agent 用吗？取决于你有多信任那个隐身模式——还有你愿不愿意押注一个单人项目，而不是 Anthropic 的 Claude Code 团队。

---

## 兼容性问题："兼容"在哪里结束、"伪装"在哪里开始

隐身模式值得展开讨论，因为它触及了 Agent 生态一直没解决的问题。

当 MCP 规范把工具接口标准化、像 Goose 这样的项目围绕协议兼容构建整套架构时，一个自然而然的问题浮现出来：工具命名约定到底归谁？如果工具名属于 ACI（Agent-Computer Interface）的一部分，那么 Claude Code 的 `Read`/`Write`/`Edit`/`Bash` 约定可以说是生态里久经沙场的最强 ACI。

Pi 的隐身模式正是这个洞察的逻辑终点：如果 ACI 最重要，那就用能拿到的最好的 ACI。它顺带还能解锁速率限制的好处——这到底是附赠的彩蛋还是全部目的，看你有多犬儒了。

这事的影响超出 Pi 本身。随着 Agent 越来越普遍地采用 MCP、工具调用的约定逐渐固化，我们会看到更多项目收敛到同样的工具名上。到那时，"兼容"和"伪装"就成了光谱而不是非黑即白。Pi 只是第一个对自己在这个光谱上站哪边很诚实的项目。

---

## 跨项目对比

| 特性 | Pi Mono | Claude Code | OpenClaw | DeerFlow |
|---------|---------|-------------|----------|----------|
| **架构** | Monorepo，分层包 | 单体 CLI | Gateway + channel 插件 | LangGraph 中间件 |
| **Provider 支持** | 10+（原生实现） | 仅 Claude | 多模型（经配置） | 单供应商 |
| **UI 框架** | 自定义 TUI + Web Components | 自定义 TUI（基于 Ink） | 终端 + 多渠道 | Web UI（Next.js） |
| **扩展模型** | 30+ 事件钩子 + 自定义工具 | 仅内部工具 | Skill 系统 + MCP | 中间件链 |
| **上下文管理** | 自动压缩 + 溢出恢复 | 4 层级联 | Memory DAG + 压缩 | SummarizationMiddleware |
| **多 Agent** | 无（单 Agent） | 无 | 子 Agent 派发 | 线程池（最多 3） |
| **会话持久化** | JSONL 树（分支） | .claude/ 目录 | MEMORY.md + 每日文件 | JSON 文件 |
| **自托管 LLM** | 支持（pi-pods 用于 vLLM） | 不支持 | 不支持 | 不支持 |
| **Slack/消息** | 支持（pi-mom） | 不支持 | 支持（多渠道） | 支持（飞书/Slack） |

Pi 占据了一个独特的位置：它是唯一一个除了编码 Agent 之外还提供独立 LLM API 库*和* GPU pod 管理工具的项目。也是唯一一个为自定义聊天 UI 提供原生 Web 组件的。OpenClaw 在渠道上做广、DeerFlow 在中间件上做深，而 Pi 在开发者基础设施上做深。

---

## 值得偷走的东西

### 1. 惰性 Provider 加载模式

对 provider 模块做 dynamic import + promise 缓存。首次使用之前零成本，模块恰好只加载一次。大约 20 行就搞定。

```typescript
// 来自 packages/ai/src/providers/register-builtins.ts
let modulePromise: Promise<Module> | undefined;
function loadModule() {
    modulePromise ||= import("./provider.js").then(m => ({
        stream: m.streamFn,
        streamSimple: m.streamSimpleFn,
    }));
    return modulePromise;
}
```

### 2. Steering/Follow-Up 队列系统

Agent 执行期间的双通道输入队列——"steering"用于打断，"follow-up"用于完成后。对任何用户想在半途纠正方向的交互式 Agent 来说，这才是正确的抽象。大约 100 行。

### 3. 集成 TUI 渲染的工具定义

把工具执行和工具渲染耦合进同一个定义，意味着工具拥有自己完整的用户体验。`renderCall` / `renderResult` 的拆分干净且易于推理。你也可以把这个模式移植到 Web UI 上。

---

## 钩子与彩蛋

**官网地址：** `shittycodingagent.ai`。Zechner 注册了这个域名，README 也把它链接成官网。这已经把营销哲学说透了。

**Claude Code 历史追踪器：** Zechner 跑着 `https://cchistory.mariozechner.at`，跨版本归档 Claude Code 的系统提示词。作为隐身模式的参考资料。从源代码内部引用了它。

**"mom"这个包名：** 那个 Slack 机器人就叫 "mom"。没有任何文档解释为什么。我最好的猜测：它是那个告诉 Agent 该干什么的东西。

**OSS 周末模式：** 有个脚本（`scripts/oss-weekend.mjs`）会在一个可配置的时间段内自动关掉所有非维护者提的 issue 和 PR。README 横幅写着"I'm deep in refactoring internals, and need to focus."（我正深陷内部重构，需要专注）。一个单人项目坦诚自己的能力边界。

**libGDX 渊源：** Zechner 创建了 libGDX，最流行的开源 Java 游戏框架（22K+ stars）。两者的相似之处肉眼可见：都在平台专属后端之上做分层抽象（libGDX 的 OpenGL/Vulkan，Pi 的 LLM API），都自带自定义渲染系统（libGDX 的 scene2d，Pi 的 pi-tui），都严守包依赖纪律。这人不管在哪个领域，构建东西的方式都一样。

**Armin 和 Daxnuts：** 去看 `packages/coding-agent/src/modes/interactive/components/`——文件名叫 `armin.ts` 和 `daxnuts.ts`。隐藏的 TUI 组件。给 Discord 社区藏的彩蛋。

---

## 关键收获

1. **游戏引擎分层对 Agent 是有效的。** 渲染抽象 → 游戏循环 → 场景图 → 内容。Pi 证明了这种模式能造出编码 Agent 领域最干净的包边界。
2. **惰性加载是白送的性能。** 对 provider 模块做 dynamic import + promise 缓存，意味着无论你支持多少个 provider，启动成本都恒定。每个 Agent 框架都应该这么干。
3. **隐身模式是 Agent 生态政治的金丝雀。** 当工具命名约定变成竞争护城河时，伪装就成了诱人的策略。Pi 只是第一个公开把它端上桌的项目。
4. **单人项目也能在 32K stars 的级别上竞争。** OSS 周末模式和高密度的 `AgentSession` 类说明了一个有才的维护者能交付多少东西。拆分那个核心会话类是一个自然的下一步，会为更多贡献者打开大门。
5. **TUI 才是隐藏的宝石。** `pi-tui` 有 18K 行，带差分渲染、Kitty 图像支持、且零 LLM 依赖，是真正可复用的。如果你要给 AI 工具写任何终端 UI，先来看这里。

---

## 核验日志

<details>
<summary>事实核查日志（点击展开）</summary>

| 声明 | 核验方法 | 结果 |
|-------|-------------------|--------|
| 32,049 stars | GitHub API（`/repos/badlogic/pi-mono`） | PASS Verified |
| 3,488 forks | GitHub API | PASS Verified |
| 147,444 LOC | PowerShell 对 583 个 .ts 文件逐行统计 | PASS Verified |
| 首次提交 2025-08-09 | GitHub API `created_at` | PASS Verified |
| 最新版本 v0.65.2 | npm registry `@mariozechner/pi-coding-agent` | PASS Verified |
| MIT 许可证 | LICENSE 文件 | PASS Verified |
| monorepo 中 7 个包 | `packages/` 目录列表 | PASS Verified（ai, agent, coding-agent, tui, web-ui, mom, pods） |
| pi-ai：37,165 行 | 包级行数统计 | PASS Verified |
| pi-agent-core：3,152 行 | 包级行数统计 | PASS Verified |
| pi-coding-agent：69,493 行 | 包级行数统计 | PASS Verified |
| pi-tui：17,659 行 | 包级行数统计 | PASS Verified |
| pi-web-ui：13,808 行 | 包级行数统计 | PASS Verified |
| pi-mom：3,578 行 | 包级行数统计 | PASS Verified |
| pi-pods：1,546 行 | 包级行数统计 | PASS Verified |
| 隐身模式 `claudeCodeVersion = "2.1.75"` | `packages/ai/src/providers/anthropic.ts:68` | PASS Verified |
| 工具名列表（17 个工具） | `packages/ai/src/providers/anthropic.ts:72-89` | PASS Verified |
| Agent 类中的 steering/followUp 队列 | `packages/agent/src/agent.ts:110-114` | PASS Verified |
| `armin.ts` 和 `daxnuts.ts` 存在 | `modes/interactive/components/` 目录列表 | PASS Verified |
| `shittycodingagent.ai` URL | README.md 锚点标签 | PASS Verified |
| 惰性 provider 加载模式 | `packages/ai/src/providers/register-builtins.ts` | PASS Verified |
| 10 种 API 类型（KnownApi union） | `packages/ai/src/types.ts:3-13` | PASS Verified |
| AgentSession 类 >1500 行 | 完整通读 `packages/coding-agent/src/core/agent-session.ts` | PASS Verified |
| libGDX 创始者（Mario Zechner） | GitHub 资料 `badlogic` + libGDX 仓库 | PASS Known fact |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) — source-level teardowns of how production AI systems actually work.*
