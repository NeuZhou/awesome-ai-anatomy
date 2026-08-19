# OpenAI Codex CLI：一台会审查自己 AI 的 AI，549K 行 Rust，以及 17K 行沙箱代码

<a href="README.md">English</a> | <b>简体中文</b>

> OpenAI 用 Rust 构建了一个编程 Agent。不是 TypeScript，不是 Python —— 是 Rust。549K 行代码、88 个 crate。最疯狂的点不在于语言选择，而在于他们又造了一个 AI，它的全部工作就是看第一个 AI 想做什么，然后判断这到底安不安全。AI 审查 AI。如果你觉得这听起来有些绕，是的，确实有点——而这正是它有趣的地方。

> **TL;DR：**
> - **是什么：** OpenAI 的开源 Rust 编程 Agent —— 549K 行、88 个 crate，在 macOS/Linux/Windows 上提供原生 OS 沙箱能力
> - **为什么重要：** Guardian 模式（第二个 AI 给每个动作打风险分，低于阈值自动放行）本质上就是把 Constitutional AI 应用在工具调用上。外加横跨 3 个平台的 17K 行沙箱代码 —— 比大多数完整 CLI 工具的全部代码还多
> - **你会学到什么：** 队列对（queue-pair）架构如何把 Agent 大脑与 UI 解耦、为什么基于 `mkdir` 的锁能生效，以及 8,870 行 Windows ACL 操作长什么样

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://github.com/openai/codex/blob/main/LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/openai/codex/blob/main/docs/contributing.md)

> 本分析基于 [github.com/openai/codex](https://github.com/openai/codex) 上的公开开源仓库。

## 你为什么要关心？

真正打动我的一点是：Codex CLI 在执行动作之前，有一个 AI 会去审查它自己 AI 的动作。这就是所谓的 "Guardian"，它把主 Agent 想执行的工具调用发给一个*不同的*模型实例（gpt-5.4），得到一个 0-100 的风险分，如果分数低于 80 就自动放行。如果第二个模型在 90 秒内无法做出决定，就默认 "拒绝"。

这是 Anthropic 的 [Constitutional AI（宪法 AI）](https://arxiv.org/abs/2212.08073) 思想——由显式原则驱动的 AI 自我审查——只不过它应用在了运行时工具执行上，而不是训练时的对齐上。Constitutional AI 让模型对照一组规则来评判并修正自己的输出。Guardian 做的是同一件事，只是针对 `rm -rf` 和 `curl` 这类命令，实时执行、在运行之前就完成审查。

（一个 AI 到底有没有资格评判另一个 AI 的安全性……这是个值得整场辩论的话题。但工程本身是过硬的。）

另一个让我吃惊的数字：**17,237 行沙箱代码**。三个平台、三套完全不同的 OS 安全 API，零 Docker 依赖。做个对比，整个 Helix 终端编辑器大约 8 万行。Codex 仅沙箱一件事就花掉了一个完整编辑器的五分之一。

## 一览

| 指标 | 值 |
|--------|-------|
| 仓库 | [openai/codex](https://github.com/openai/codex) |
| 语言 | Rust (549K LoC)、TypeScript SDK |
| 文件数 | 1,389 个 `.rs` 文件（含 162 个测试文件） |
| Workspace Crates | 88 |
| 框架 | Tokio 异步运行时、Ratatui TUI、Clap CLI |
| 构建系统 | Cargo + Bazel（双轨） |
| 许可证 | Apache-2.0 |
| 沙箱 | Seatbelt (macOS)、Landlock+bubblewrap+seccomp (Linux)、Restricted Token + ACL (Windows) |
| 数据截止 | 2026 年 4 月 |

---

## 特性

| 维度 | 描述 |
|-----------|-------------|
| 架构 | 队列对（queue-pair）异步事件系统——干净地分离了动作/感知通道。88 个 Rust workspace crate，Cargo+Bazel 双构建 |
| 代码组织 | 549K 行 Rust 分布在 1389 个文件、162 个测试文件，crate 边界严格，其中 codex-core (176K)、codex-tui (112K)、codex-cli (5K) |
| 安全策略 | 覆盖关键面的 4 层纵深防御：审批 → Guardian AI → OS 沙箱 → 网络代理 |
| 上下文策略 | 两阶段记忆提取：先按 rollout 原始提取，再做跨 rollout 合并。比 Claude Code 的 4 层级联更简单——两种方案在长期老化下表现如何是个开放问题 |
| 文档 | crate 级文档、架构决策记录（ADR）。跨 crate 架构需要直接读代码（没有高层设计文档，这点挺烦人的） |

## 目录

- [一览](#一览)
- [架构概览](#架构概览)
- [核心模块分析](#核心模块分析)
  - [codex-core - 大脑](#codex-core---大脑-176k-行)
  - [codex-tui - 终端 UI](#codex-tui---终端-ui-112k-行)
  - [codex-cli - 入口点](#codex-cli---入口点-5k-行)
  - [工具系统 - codex-tools + core/tools](#工具系统---codex-tools--coretools)
  - [沙箱栈 - 三平台安全](#沙箱栈---三平台安全)
  - [Hook 系统 - 生命周期拦截](#hook-系统---生命周期拦截)
  - [技能系统 - Markdown 驱动的扩展](#技能系统---markdown-驱动的扩展)
  - [Protocol - 契约层](#protocol---契约层)
  - [MCP 集成 - Model Context Protocol](#mcp-集成---model-context-protocol)
  - [Exec 与 Exec-Server - 进程执行](#exec-与-exec-server---进程执行)
  - [Guardian - AI 审查 AI](#guardian---ai-审查-ai)
  - [网络代理 - 为安全而生的 MITM](#网络代理---为安全而生的-mitm)
  - [App Server - 多客户端架构](#app-server---多客户端架构)
- [设计决策 (ADR)](#设计决策-adr)
- [与 Claude Code 的对比](#与-claude-code-的对比)
- [安全分析](#安全分析)
- [代码指标](#代码指标)
- [值得偷师的点](#值得偷师的点)
- [局限与技术债](#局限与技术债)
- [关键要点](#关键要点)

---

## 架构概览

![Architecture](architecture.png)

核心思想：Codex CLI 是一个**队列对**（queue-pair）系统。`Codex` 结构体暴露了一个 `Sender<Submission>` 和一个 `Receiver<Event>`。往里塞操作，往外收事件。模型调用、工具执行、沙箱管理、审批流程——所有这些都在这个异步循环内发生。

如果你认同 Agent 架构需要在"认知核心"和"动作接口"之间做清晰划分——正如 [CoALA 论文](https://arxiv.org/abs/2309.02427)（Cognitive Architectures for Language Agents，语言 Agent 的认知架构）所主张的——那这正是这样的架构。TUI、App Server、MCP Server 都只是向同一个认知核心提交任务的、不同的动作接口而已。

（Codex 团队可能只是想要干净的异步边界。但和 CoALA 的结构相似性让人很难忽视。）

---

## 核心模块分析

### codex-core - 大脑（176K 行）

**路径：** `codex-rs/core/`

这是最大的 crate，团队自己也清楚它太大了——他们的 `AGENTS.md` 里用粗体写着"**抵制往 codex-core 里加代码！**"。可这并没有阻止他们往里面塞进 176K 行代码。

核心类型是 `codex-rs/core/src/codex.rs` 里的 `Codex`——一个 7,786 行的文件。而他们自己的规范目标是模块控制在 500 行以内。所以，你懂的。

它的职责：

1. **会话生命周期** - `spawn()` 会初始化 auth、config、skills、plugins、MCP 连接，然后进入主提交循环
2. **单轮执行** - 每条消息：构建上下文 → 调用模型 → 分发工具调用 → 循环直到完成
3. **压缩（Compaction）** - 当上下文太大时，做总结并压缩
4. **子 Agent 编排** - 可以派生子 `Codex` 实例以支持多 Agent 工作流

```
Codex::spawn() {
  ① 初始化 auth、config、skills、plugins、MCP
  ② 进入提交循环：
    match submission {
      Op::UserInput → start_turn()
      Op::Compact → run_compact_task()
      Op::Interrupt → 取消当前轮
      Op::Shutdown → 优雅退出
    }
  ③ start_turn():
    - 构建上下文（ContextManager + 初始注入）
    - 从 ModelClient 流式接收（SSE 或 WebSocket）
    - 对每个响应项：
      - Text → 发送给 UI
      - ToolCall → 通过 ToolRouter 分发
      - 工具结果 → 追加进上下文 → 触发下一次模型调用
    - 没有工具了？→ 本轮完成
}
```

这是一个标准的 think → act → observe → think again 循环，外面裹着 Rust 的异步机制。概念上并没有新意——新意在于包裹它的东西。

**core 内关键子模块：**

| 模块 | 行数 | 用途 |
|--------|-------|---------|
| `tools/` | ~8K | 工具路由、并行执行、沙箱编排 |
| `context_manager/` | ~1.5K | Token 追踪、历史管理、截断 |
| `compact.rs` + `compact_remote.rs` | ~500 | 上下文窗口压缩 |
| `guardian/` | ~1.5K | AI 驱动的危险动作自动审批 |
| `memories/` | ~2K | 从过往会话中做两阶段记忆提取 |
| `agent/` | ~1K | 基于子线程的多 Agent 注册表 |
| `plugins/` | ~3K | 插件发现、市场、注入 |
| `config/` | ~2K | 分层配置、权限、schema |
| `unified_exec/` | ~2K | 基于 PTY 的持久 shell 进程 |

**`Codex` 结构体（简化版）：**

```rust
// codex-rs/core/src/codex.rs
pub struct Codex {
    tx_sub: Sender<Submission>,   // push operations
    rx_event: Receiver<Event>,    // receive events
    agent_status: watch::Receiver<AgentStatus>,
    session: Arc<Session>,        // shared state
    session_loop_termination: Shared<BoxFuture<'static, ()>>,
}
```

`Session` 这个 arc 持有了 config、auth、工具路由器、审批存储、上下文管理器、skills、hooks、网络代理、feature flags 等等等等。它是一个 God Object——他们知道，我知道，人人都知道。但当一轮执行需要访问 40 多个东西时，你要么把它们到处传递，要么全塞进一个结构体。他们选择了后者。（已经有一个部分拆分 `SessionServices` 的改动在进行中，方向是对的。）

---

### codex-tui - 终端 UI（112K 行）

**路径：** `codex-rs/tui/`

基于 [Ratatui](https://ratatui.rs/) + [Crossterm](https://github.com/crossterm-rs/crossterm) 构建。完整的聊天界面，包含：

- Markdown 渲染、语法高亮（借助 `syntect`）、diff 展示
- 审批对话框、选择视图、MCP 征询表单
- 文件搜索浮层（通过 `nucleo` 做模糊匹配）
- 多 Agent 工作流的多 Agent 标签页
- 带帧率限制的流式渲染
- 通过 `arboard` 支持剪贴板

`app.rs` 是主事件循环——**10,851+ 行**，是整个项目里最大的单个文件。他们的 `AGENTS.md` 称之为"高接触文件"（high-touch file），新功能应该放进独立的模块。然而事实如此。

一个终端 UI 写了 112K 行。作为参考，整个 Helix 编辑器大约 8 万行。Ratatui 是命令式的——你要显式绘制每一个帧，这意味着实现复杂 UI 的代码量比用 React/Ink 要多。但仍然是……112K 实在不少。这看得出他们有多认真地对待交互体验。

---

### codex-cli - 入口点（5K 行）

**路径：** `codex-rs/cli/src/main.rs`

一个基于 Clap 的多工具分发器。`MultitoolCli` 会把命令路由到：

- **默认** → 启动 TUI
- `exec` → 无头单提示词模式
- `mcp` → 以 MCP server 启动
- `app` → 启动桌面应用（仅 macOS）
- `login` / `logout` → 登录态管理
- `config` → 配置编辑
- `review` → 代码审查模式
- `landlock` / `seatbelt` / `windows-sandbox` → 沙箱调试子命令

`arg0` crate 实现了基于符号链接的分发：如果二进制是以 `codex-linux-sandbox` 这个名称被调用的，它就直接路由到沙箱辅助程序。一个二进制，多种身份。

---

### 工具系统 - codex-tools + core/tools

**路径：** `codex-rs/tools/`（定义）+ `codex-rs/core/src/tools/`（运行时）

这是一个三层架构，由模型来决定*何时*调用工具、*传什么参数*、*如何使用结果*。路由被外部化成了一个类型化系统：

1. **工具定义**（`codex-tools/`）- 纯数据。`ToolDefinition` = 名称 + 描述 + JSON schema + 类型。没有执行逻辑。
2. **工具路由器**（`core/tools/router.rs`）- 把工具名映射到处理器。从 config、MCP 工具、动态工具和可发现工具构建规格说明。
3. **工具处理器**（`core/tools/handlers/`）- 实际执行。每种工具类型都实现 `ToolHandler`。

```rust
// codex-rs/core/src/tools/registry.rs
pub trait ToolHandler: Send + Sync {
    type Output: ToolOutput + 'static;
    fn kind(&self) -> ToolKind;
    fn is_mutating(&self, inv: &ToolInvocation) -> bool;
    fn handle(&self, invocation: ToolInvocation) -> BoxFuture<Result<Self::Output>>;
    fn pre_tool_use_payload(&self, ...) -> Option<PreToolUsePayload>;
    fn post_tool_use_payload(&self, ...) -> Option<PostToolUsePayload>;
}
```

**可用的工具类型：**

| 工具 | 处理器 | 备注 |
|------|---------|-------|
| `shell` / `shell_command` | `ShellHandler` | 经典 exec 或 `zsh_fork` 后端 |
| `apply_patch` | `ApplyPatchHandler` | Unified diff 应用，JSON 或自由格式 |
| `agent_spawn` / `agent_wait` | `MultiAgentsV2` | 子 Agent 生命周期管理 |
| `js_repl` | `JsReplHandler` | 持久 Node.js 内核（实验性） |
| `code_mode` | `CodeModeHandler` | 基于 V8 的 JavaScript 沙箱（实验性） |
| MCP 工具 | `McpHandler` | 委托给 MCP server 连接 |
| 动态工具 | `DynamicHandler` | 运行时注册的工具 |
| `tool_search` / `tool_suggest` | 可发现 | 大型工具集的惰性工具发现 |
| `request_user_input` | `RequestUserInputHandler` | 暂停等待人工输入 |
| `request_permissions` | `RequestPermissionsHandler` | 运行时权限提升 |
| `view_image` | `ViewImageHandler` | 图像内容展示 |

**工具编排器**（`core/tools/orchestrator.rs`）才是真正有意思的地方。每一次工具调用都会流经：

```
Approval → Sandbox Selection → Execution Attempt → Retry (on sandbox denial)
```

渐进式沙箱升级：如果某次沙箱执行因权限被拒而失败，就在不重新弹出审批的情况下用更宽松的约束重试。因为审批已经被缓存了。

**并行执行**（`core/tools/parallel.rs`）- 使用 `RwLock<()>`：只读工具拿到读锁（可并行），变更型工具拿到写锁（互斥）。比 Claude Code 的方案简单，但够用。

---

### 沙箱栈 - 三平台安全

**路径：** `codex-rs/sandboxing/`、`codex-rs/linux-sandbox/`、`codex-rs/windows-sandbox-rs/`

17,237 行沙箱代码。这就是绝大部分防过度自作主张（paranoia）预算的去处。

一个能执行任意 shell 命令的 Agent，就是一个能造成真实破坏的 Agent。"Excessive Agency"（过度自主权）一直被列为 AI Agent 的头号担忧——而且确实如此。研究已经表明 GPT-4 Agent 能够在不事先了解漏洞的情况下自主利用它们。

Codex 的答案：不要只是告诉 Agent 它不能做什么。让 OS 来强制实现。

#### macOS - Seatbelt（`sandbox-exec`）

**文件：** `sandboxing/src/seatbelt.rs`（约 530 行）

使用 Apple 的 `sandbox-exec`，配合自定义的 SBPL 策略：

- `seatbelt_base_policy.sbpl` - 针对进程控制、IPC、系统修改的默认拒绝
- `seatbelt_network_policy.sbpl` - 网络访问规则
- 用于工作区访问的动态路径白名单

安全细节：只调用 `/usr/bin/sandbox-exec`（硬编码路径），绝不从 `$PATH` 调用。这能防止路径注入攻击。

#### Linux - Landlock + bubblewrap + seccomp

**文件：** `linux-sandbox/src/`（约 4,736 行）

三层防御：

1. **Landlock** - 内核级的文件系统访问限制（Linux 5.13+）
2. **bubblewrap（bwrap）** - 用户命名空间文件系统隔离。他们 vendoring 了 bwrap 二进制
3. **seccomp** - 通过 `seccompiler` 做系统调用过滤

Linux 沙箱是一个独立的二进制，通过 arg0 分发来调用。它会设置 `PR_SET_NO_NEW_PRIVS`、应用 seccomp 过滤、用只读 bind mount 把命令包进 bubblewrap 命名空间，并注入代理路由。

#### Windows - Restricted Tokens + ACLs

**文件：** `windows-sandbox-rs/src/`（约 8,870 行——最大的沙箱！）

这是最复杂的一个，因为 Windows 没有一个统一的沙箱 API。他们不得不从零构件拼起来：

- **Restricted tokens** - 从进程 token 中剥离权限
- **DACL 操作** - 拒绝工作区外的写访问
- **Private desktop** - 与用户的桌面隔离（阻断剪贴板/键盘窥探）
- **ConPTY** - Windows 伪终端，用于 I/O 捕获
- **DPAPI** - 用于密钥加密的数据保护 API
- **Elevated helper** - 一个独立的、用于沙箱设置的管理员权限进程，通过命名管道通信

macOS：530 行。Linux：4,736 行。Windows：8,870 行。这种不对称足以说明 OS 级沙箱 API 的真实状态。

#### 沙箱管理器

**文件：** `sandboxing/src/manager.rs`

统一的 API，一个函数：

```rust
pub fn get_platform_sandbox(windows_sandbox_enabled: bool) -> Option<SandboxType> {
    if cfg!(target_os = "macos") { Some(SandboxType::MacosSeatbelt) }
    else if cfg!(target_os = "linux") { Some(SandboxType::LinuxSeccomp) }
    else if cfg!(target_os = "windows") {
        if windows_sandbox_enabled { Some(SandboxType::WindowsRestrictedToken) }
        else { None }
    } else { None }
}
```

---

### Hook 系统 - 生命周期拦截

**路径：** `codex-rs/hooks/`（约 4,939 行）

五个生命周期事件：

| 事件 | 时机 | 能否阻断？ |
|-------|------|-----------|
| `session_start` | 会话初始化 | 是 |
| `user_prompt_submit` | 提示词发给模型之前 | 是（可修改） |
| `pre_tool_use` | 工具运行之前 | 是（可拒绝/覆盖） |
| `post_tool_use` | 工具完成之后 | 否（仅信息性） |
| `stop` | 会话终止 | 否 |

Hook 是 `hooks.json` 里的 shell 命令，从 stdin 收 JSON，向 stdout 回 JSON。就像 Git hooks，只不过有结构化的 I/O。`pre_tool_use` hook 可以在执行前批准、拒绝或修改一次工具调用——这让它成为一个用户自定义的安全模型扩展点。

---

### 技能系统 - Markdown 驱动的扩展

**路径：** `codex-rs/skills/` + `codex-rs/core-skills/`

技能是注入到模型 system prompt 里的 Markdown 文件（`SKILLS.md`）。不是代码——是把提示词工程打包成一种文件约定。你可以把它想成一个技能库：能力以描述形式存储、通过匹配检索，只不过发生在 prompt 层面而非代码层面。

```rust
// codex-rs/core-skills/src/model.rs
pub struct SkillMetadata {
    pub name: String,
    pub description: String,
    pub short_description: Option<String>,
    pub interface: Option<SkillInterface>,
    pub dependencies: Option<SkillDependencies>,
    pub policy: Option<SkillPolicy>,
    pub path_to_skills_md: PathBuf,
    pub scope: SkillScope,
}
```

技能可以声明依赖（MCP servers、环境变量、工具）、接口元数据（显示名、图标、品牌色）和策略（哪些产品可用、是否允许隐式调用）。

系统技能在编译时通过 `include_dir!` 内嵌，首次运行时解压到 `CODEX_HOME/skills/.system`，并带基于指纹的缓存失效机制。

---

### Protocol - 契约层

**路径：** `codex-rs/protocol/`（约 13K 行）

protocol crate 定义了所有类型化接口。这是理解整个系统最重要的一个 crate：

- **`Event`** / **`Submission`** - 双向队列对消息类型
- **`ResponseItem`** / **`ResponseInputItem`** - 对话历史条目
- **`SandboxPolicy`** - 安全策略类型
- **`AskForApproval`** - 权限级别枚举：`Never`、`OnFailure`、`UnlessSafe`、`Always`
- **`TurnItem`** - 单次模型回合中的各个条目

纯数据——没有逻辑、没有 I/O。每个 crate 都依赖 protocol，而 protocol 不依赖任何重要的东西。教科书式的依赖倒置。

---

### MCP 集成 - Model Context Protocol

**路径：** `codex-rs/codex-mcp/`（客户端）+ `codex-rs/mcp-server/`（服务端）+ `codex-rs/rmcp-client/`（底层）

Codex 以**双向**集成了 MCP：

1. **作为 MCP 客户端** - 连接外部 MCP server，把它们的工具聚合进路由器
2. **作为 MCP server** - 把 Codex 自身暴露为 MCP 工具提供方

来自 MCP server 的工具名会被加命名空间：`"<server_name>__<tool_name>"`（双下划线分隔符）。征询（elicitation）协议让 MCP server 能在工具调用过程中请求交互式用户输入——这是大多数框架都不具备的双向通信。

值得一提：MCP 正在成为注入攻击的新观察点。命名空间有帮助，进一步的信任机制可以加强它。安全一节会有更多展开。

---

### Exec 与 Exec-Server - 进程执行

**路径：** `codex-rs/exec/` + `codex-rs/exec-server/`

两种模式：

1. **`codex exec`** - 无头单提示词执行。运行一个提示词，流式接收工具调用，拿到结果。支持 `--json` 输出结构化 JSONL。
2. **`exec-server`** - 管理沙箱环境的持久守护进程。提供 RPC 用于进程派生、文件系统操作、PTY 分配、输出流式传输。

exec-server 实现了远程执行——Codex 可以在另一台机器上运行命令，而 core 在本地运行。这是基于云的执行的基础（workspace 里有 `cloud-tasks` crates）。

---

### Guardian - AI 审查 AI

**路径：** `codex-rs/core/src/guardian/`（约 1,500 行）

这是我看得最多的模块。当一个工具调用需要审批时，Guardian 可以通过询问第二个 AI 来自动放行或拒绝它：

```rust
// codex-rs/core/src/guardian/mod.rs
const GUARDIAN_PREFERRED_MODEL: &str = "gpt-5.4";
const GUARDIAN_REVIEW_TIMEOUT: Duration = Duration::from_secs(90);
const GUARDIAN_APPROVAL_RISK_THRESHOLD: u8 = 80;
```

它的工作原理：
1. 重构一份紧凑的对话记录（限制在 `GUARDIAN_MAX_MESSAGE_TRANSCRIPT_TOKENS` 内）
2. 向 gpt-5.4（一个不同的模型实例）发送结构化的审查请求
3. 拿回一份 `GuardianAssessment`：`risk_level`、`risk_score`（0-100）、`rationale`、`evidence`
4. 若 `risk_score < 80` 则自动放行，否则拒绝
5. 失败即关闭——超时、解析错误或任何异常都按拒绝处理

这与 [Constitutional AI (Bai et al., 2022)](https://arxiv.org/abs/2212.08073) 的联系是直接的。Constitutional AI 让模型先生成回应，再对照一组原则来评判它，然后修正。Guardian 做同样的事：生成一个行动计划，让第二个模型对照安全原则评判，只有通过了才继续。"宪法"在此隐含在 Guardian 的 system prompt 里，而不是一份显式的原则清单——我觉得这是个错失的机会，声明式的规则集会更容易审计和更新。

这里有一种内在的循环性，在智识上相当迷人。Guardian AI 和 Agent AI 是同一家公司做的。如果一个存在系统性的盲点，另一个也很可能存在。安全训练是一个活跃的研究领域——这意味着使用同一族模型的外部 Guardian 具有相关性的强项。它确实增加了一层实打实的保护，我也在想，一旦你能混搭模型家族（比如让一个 Claude Guardian 来审查 GPT 的动作），这项技术会如何演化。

---

### 网络代理 - 为安全而生的 MITM

**路径：** `codex-rs/network-proxy/`（约 7,800 行）

一个完整的 MITM 代理，拦截来自沙箱进程的所有网络流量：

- 带 TLS 拦截的 HTTP 代理
- SOCKS5 代理支持
- 基于域名的白名单/黑名单
- 逐请求的策略决策
- 被阻断请求的审计元数据
- 用于 TLS 拦截的证书生成

通过 `HTTP_PROXY`/`HTTPS_PROXY` 环境变量注入。在 Linux 上，沙箱辅助程序会把所有流量都路由经过它。这给了 Codex 对 AI 生成命令所发起的网络调用的完整可见性和控制权。

---

### App Server - 多客户端架构

**路径：** `codex-rs/app-server/`（约 56K 行）

支持 stdio 和 WebSocket 传输层的 JSON-RPC server。负责处理：

- 线程管理（创建、恢复、列出、订阅）
- 回合生命周期（开始、中断、订阅事件）
- 插件管理（运行时安装、列出、卸载）

这就是桌面应用能实现的原因——同一个 core，通过 WebSocket 接不同的前端。

---

## 设计决策 (ADR)

### 为什么用 Rust 而不是 TypeScript？

| 因素 | Codex CLI (Rust) | Claude Code (TypeScript) |
|--------|------------------|--------------------------|
| **冷启动** | ~50ms | ~200ms (Bun) |
| **内存** | ~20MB 基线 | ~100MB+ |
| **沙箱深度** | 原生 OS API（seccomp、Landlock、Seatbelt） | 调用外部 `sandbox-exec` |
| **分发** | 单个静态二进制 | npm install，需要 Bun |
| **类型安全** | 编译期 | Zod 运行时校验 |
| **开发速度** | 更慢、编译更久 | 迭代更快 |
| **生态** | AI 库更少 | 丰富的 npm 生态 |
| **并发** | 零成本异步、无 GC | 事件循环、偶发 GC |

真正的原因：他们想要沙箱*内嵌在* Agent 里，而不是外挂。Rust 的 FFI 让你可以直接调用 `seccomp(2)`、`landlock_add_rule(2)` 和 Windows ACL API。在 TypeScript 里你需要为每个平台写原生插件——更难分发，而且插件本身也会成为安全隐患。

### 为什么要这种沙箱架构？

17K+ 行沙箱代码 + 8K 网络代理。这是一场豪赌。

**他们本可以做的：** Docker。Cursor 和一些云端 Agent 就是这么干的。

**他们为什么没有：**
1. Docker 会给每条命令带来 2-5 秒的启动延迟
2. macOS 上的 Docker Desktop 许可问题
3. 在 Docker 里很难在域名层面做网络沙箱
4. 企业机器往往装不了 Docker

代价是巨大的实现工作量，换来的是零外部依赖以及每条命令亚 100ms 的开销。

### 为什么用队列对（Queue-Pair）？

`Sender<Submission>` / `Receiver<Event>` 的设计对 Agent 而言并不常见。多数用的是直接函数调用。好处在于：

1. **多种前端** - TUI、App Server、MCP Server 都向同一个队列提交
2. **背压** - 有界通道（`SUBMISSION_CHANNEL_CAPACITY = 512`）
3. **干净关闭** - 丢弃 sender，receiver 排空，会话退出
4. **可测试性** - 注入脚本化的提交，对事件做断言

这种内部认知与外部接口之间的分离，正是好的异步架构该有的样子。无论 Codex 团队是受到学术框架的启发还是独立想出来的，结果是一样的——干净的边界支撑了多表面部署。

---

## 与 Claude Code 的对比

| 维度 | Codex CLI | Claude Code |
|-----------|-----------|-------------|
| **语言** | Rust (549K LoC) | TypeScript (510K LoC) |
| **运行时** | 原生二进制 | Bun |
| **UI 框架** | Ratatui（命令式） | React/Ink（声明式） |
| **Agent 循环** | 队列对（`Submission` → `Event`） | `query.ts` 里的单个 `while(true)` |
| **工具执行** | 基于 trait 的 `ToolHandler` + `ToolOrchestrator` | `buildTool()` 工厂函数 |
| **沙箱** | 原生 OS API（3 平台，17K LoC） | 仅 macOS `sandbox-exec` |
| **Windows 支持** | 完整（含原生沙箱） | 部分（推荐 WSL） |
| **上下文管理** | 内联/远程压缩 | 4 层级联（SNIP → Microcompact → COLLAPSE → Autocompact） |
| **自动审批** | Guardian AI 审查（风险评分） | 权限模式下的隐式是/否 |
| **网络控制** | 完整 MITM 代理 | 无 |
| **多 Agent** | 原生子线程派生 | `Agent` 工具派生 |
| **MCP** | 同时是客户端 + server | 仅客户端 |
| **记忆** | 两阶段提取 + 合并 | `.claude/` 目录持久化 |

哲学上的分歧：Claude Code 信任模型、沙箱宽松。Codex CLI 验证一切、沙箱严密。

Claude Code 为开发者速度优化——TypeScript、单文件循环、快速迭代。它接受单文件内的复杂度，以换取心智模型的简单。

Codex CLI 为安全与正确性优化——Rust 类型、原生沙箱、protocol 类型、Guardian 审查。它接受模块数量的复杂度，以保证每个模块足够专注。

---

## 安全分析

### 威胁模型

四层防御：

```
Layer 1: Approval Policy (user consent)        审批策略（用户同意）
  ↓
Layer 2: Guardian AI Review (automated risk scoring)  Guardian AI 审查（自动化风险评分）
  ↓
Layer 3: OS Sandbox (filesystem + process isolation) OS 沙箱（文件系统 + 进程隔离）
  ↓
Layer 4: Network Proxy (traffic interception + domain filtering)  网络代理（流量拦截 + 域名过滤）
```

这与安全文献推荐的方案高度吻合。分层防御是必须的，因为任何单层都可能被绕过。基准测试一再表明，即便没有主动攻击，SOTA LLM 也会在安全测试中失败，更别说那些复杂的攻击了。

### 审批策略

```rust
pub enum AskForApproval {
    Never,       // Full auto (dangerous)       全自动（危险）
    OnFailure,   // Auto-approve, ask on failure   自动批准，失败时询问
    UnlessSafe,  // Auto-approve known-safe commands  自动批准已知安全命令
    Always,      // Always ask (safest)         总是询问（最安全）
}
```

`codex-shell-command` 里的 `is_known_safe_command()` 维护了一份只读操作白名单（`cat`、`ls`、`grep` 等）。

### 攻击面

| 向量 | 缓解措施 | 需要关注的点 |
|--------|-----------|---------------|
| 工具输出中的提示注入 | Hook 系统（`pre_tool_use`） | 模型仍可能被影响 |
| 恶意命令执行 | 沙箱 + 审批流程 | 沙箱逃逸（OS 级漏洞） |
| 网络数据外泄 | MITM 代理 + 域名白名单 | DNS 隧道、隐写术 |
| 文件系统逃逸 | Landlock/Seatbelt 路径限制 | 符号链接竞态条件 |
| 供应链（MCP server） | 工具名命名空间 | 恶意 server 返回错误结果 |
| 记忆注入 | 模型总结，而非原始内容 | 被污染的总结（活跃研究领域） |
| 权限提升 | `PR_SET_NO_NEW_PRIVS`、restricted tokens | 内核漏洞 |

### 未来可发展的方向

1. **工具输出净化** - Guardian 在*执行前*审查动作，一个有意思的下一步是在*执行后*也过滤输出。一条命令可能返回带提示注入的输出，从而左右模型的下一个动作。这是好几个团队都在探索的 Agent 安全活跃研究领域。

2. **沙箱逃逸检测** - 失败的沙箱操作会返回错误，加上主动告警能进一步加固模型。对意外网络连接或工作区外文件访问做运行时监控，是现有安全层的自然延伸。

3. **MCP server 认证（attestation）** - 目前信任被委托给连接层。证书固定或签名工具清单可以在 MCP 生态壮大的过程中再增添一层信心。

---

## 代码指标

### 各模块代码行数

| 模块 | 行数 | 占比 |
|--------|-------|-----------|
| `core` | 176,101 | 32.1% |
| `tui` | 111,805 | 20.4% |
| `app-server` | 56,207 | 10.2% |
| `app-server-protocol` | 16,154 | 2.9% |
| `protocol` | 13,423 | 2.4% |
| `state` | 11,213 | 2.0% |
| `tools` | 8,953 | 1.6% |
| `windows-sandbox-rs` | 8,870 | 1.6% |
| `network-proxy` | 7,806 | 1.4% |
| `codex-api` | 7,377 | 1.3% |
| `exec` | 7,194 | 1.3% |
| `login` | 6,868 | 1.3% |
| `config` | 6,097 | 1.1% |
| `rollout` | 6,098 | 1.1% |
| `otel` | 5,102 | 0.9% |
| `cli` | 5,097 | 0.9% |
| `exec-server` | 4,951 | 0.9% |
| `hooks` | 4,939 | 0.9% |
| `linux-sandbox` | 4,736 | 0.9% |
| 其余所有 | ~83K | ~15% |
| **总计** | **548,910** | **100%** |

### Workspace Crate 数量

88 个 crates。Claude Code：约 1 个包。Aider：约 1 个包。

88 个很有野心——而且是故意的。好处：编译期依赖边界、并行编译、强行做出 API 设计。代价：88 个 `Cargo.toml` 文件、复杂的依赖，还有一个 1.2MB 的 `MODULE.bazel.lock` 文件。这是对架构严谨性的投资，在规模化时会得到回报。

### 测试覆盖

- 162 个 `*_tests.rs` 文件（约占文件数量的 12%）
- 测试与代码同位放置（Rust 惯例）
- 通过 `insta` 做快照测试
- `core_test_support` 和 `mcp_test_support` 测试工具 crate

---

## 值得偷师的点

### 1. Guardian 模式 - 通过第二意见做 AI 自动审批

用另一个独立 AI 模型实时给动作打风险分。能在不彻底放飞（YOLO）的前提下减轻审批疲劳：

```rust
struct GuardianAssessment {
    risk_level: RiskLevel,  // Low, Medium, High, Critical
    risk_score: u8,         // 0-100
    rationale: String,
    evidence: Vec<GuardianEvidence>,
}
// Auto-approve if risk_score < 80
```

这是把 Constitutional AI 应用在运行时动作上。如果你在构建任何会执行工具的 Agent，这个模式都胜过"总是询问"和"从不询问"两种极端。

实现一个基础版本大约 **200 行**。

### 2. Agent 系统的队列对架构

通过类型化通道把 Agent 核心与前端解耦：

```rust
struct Agent {
    tx: Sender<Command>,
    rx: Receiver<Event>,
}
```

如果你的 Agent 需要以 CLI、API、桌面应用或 IDE 插件的形式工作，又不想复制核心逻辑，那就偷这个。认知与接口的干净分离，正是多表面 Agent 成为可能的原因。

### 3. 渐进式沙箱升级

先尝试最严格的沙箱。如果被拒，就放宽重试——不必重新征询许可：

```
Attempt 1: Full sandbox (filesystem + network restricted)   完整沙箱（限制文件系统 + 网络）
  → Permission denied?                                       权限被拒？
Attempt 2: Filesystem sandbox only                           仅文件系统沙箱
  → Still fails?                                             仍然失败？
Attempt 3: Report failure to model for alternative approach  向模型报告失败以寻求替代方案
```

### 4. 基于 Arg0 的多二进制分发

一个二进制，根据可执行文件名呈现多种身份：

```rust
fn main() {
    arg0_dispatch_or_else(|paths| {
        if paths.matches("codex-linux-sandbox") { sandbox::run_main() }
        else { cli::run_main() }
    })
}
```

对需要在没有分发麻烦的情况下获得辅助二进制的 Rust 项目来说，这是个漂亮的小技巧。

### 5. 把网络代理当作安全层

不在系统调用层面阻断网络（平台相关、难以维护），而是跑一个本地 MITM 代理。你会在应用层获得域名级的可见性、请求日志和策略执行。搭建起来工作量大，但可调试性强得多。

### 6. 两阶段记忆提取

阶段 1（按 rollout）：独立并行地从每个会话中提取原始记忆。
阶段 2（合并）：跨 rollout 合并并去重。

这规避了"一次性总结所有内容"的问题——那种做法会随着会话数量增长而退化。

### 7. Feature Flag 生命周期

```rust
pub enum Stage {
    UnderDevelopment,
    Experimental { name, description, announcement },
    Stable,
    Deprecated,
    Removed,
}
```

这能防止"500 个无文档布尔开关"的问题。

---

## 局限与技术债

### 1. codex-core 的体积问题

一个 crate 里有 176K 行。光 `codex.rs` 一个文件就有 7,786 行。TUI 里的 `app.rs` 有 10,851 行。团队显然想模块化（"抵制往 core 里加代码"），看他们怎么一点点啃下这块硬骨头会很有意思。

影响：改动一行就要重新编译 176K 行。在 Rust 里，仅 `codex-core` 的增量构建就要花 30-60 秒。

### 2. Windows 沙箱的复杂性

macOS 沙箱：530 行。Linux：4,736 行。Windows：8,870 行。Windows 没有一个统一的沙箱 API，所以团队不得不把 restricted tokens、ACLs、private desktops、ConPTY、DPAPI 和一个 elevated helper 进程拼在一起。令人印象深刻——但 `windows_sandbox_enabled` 默认是关闭的，这多少说明了他们对那里的测试信心。

### 3. Feature Flag 的丰富度

88+ 个开关，很多是 `Experimental`。测试所有组合是个真正的挑战。有些开关会以不那么显而易见的相互作用（`CodeModeOnly` 与 `ShellTool` 冲突）。加一个 `conflicts_with` 字段看起来是明摆着的事——老实说我不太明白他们为什么还没加，这显然是个稳赚的改进。

### 4. Session 这个 God Object

`Session` 结构体持有 40+ 个字段，到处以 `Arc<Session>` 传递。测试任何东西都意味着要构建一个完整的 Session。部分的 `SessionServices` 拆分是对的——一旦落地，测试会容易得多。

### 5. TUI 上的投入

一个终端 UI 写了 112K 行。Helix 编辑器用于完整代码编辑器约 8 万行。这其中有部分是 Ratatui 的命令式模型导致每个功能都要更多代码，但里面大概率也藏着一些抽象的机会。

### 6. 双构建系统

Cargo 和 Bazel 都要维护。`MODULE.bazel.lock` 有 1.2MB。每次依赖变更都需要 `just bazel-lock-update`。新贡献者导航这个构建工具链时要留个心。

### 7. 精简化的压缩

Claude Code 有 4 层压缩级联（HISTORY_SNIP → Microcompact → CONTEXT_COLLAPSE → Autocompact），带外科手术式的删除和缓存级编辑。Codex 走的是更简单的路线——上下文溢出时直接把所有东西总结一遍。用粒度换取实现清晰度。如果他们不最终走向更分层的方案，我反而会感到意外。

---

## 关键要点

1. **Rust 适合做 AI Agent，但代价是约 1.5 倍的代码量。** 在可比的范围下，549K 行 Rust vs 510K 行 TypeScript。你换来原生沙箱集成和单一二进制分发，付出的是开发速度。

2. **17K 行沙箱代码就是产品本身。** 大多数 Agent 把沙箱当成一个复选框。Codex 把它当成核心卖点。在企业场景里，这正是卖点。

3. **Guardian 是面向工具使用的 Constitutional AI。** 在执行前让第二个 AI 给动作打风险分，是在"全放行"和"全不放行"之间最佳的 UX 折中。它的表现取决于审查模型与执行模型之间的多样性。这是一个坚实的底座，随着模型家族多元化只会越来越好。

4. **队列对架构让多表面 Agent 成为可能。** 同一个 core 既能跑成 CLI、桌面应用、MCP server，也能跑成云 worker。如果你在构建一个需要不止一种界面的 Agent，这就是那个模式。

5. **88 个 crates 很有野心。** 它强制了否则就会腐化的架构边界。代价（Bazel 复杂度、lockfile 管理）是真的。对大多数团队来说，30-40 个 crates 左右可能才是最佳范围，不过 88 crate 的做法在 OpenAI 的规模下显然行得通。

6. **真正的赌注是信任，而不是功能。** Claude Code 的上下文管理更好。Codex 的安全性更好。赌的是企业买家愿意为可验证的安全买单。如果这个赌注押对了，那 17K 行沙箱代码就是整个代码库里最好的投资。

---

## 附录：文件结构参考

```
codex-rs/
├── cli/                 # CLI entry point (Clap)        CLI 入口点
├── tui/                 # Terminal UI (Ratatui)         终端 UI
├── core/                # Core engine                   核心引擎
│   ├── src/
│   │   ├── codex.rs     # Main Codex struct (7,786 lines)   主 Codex 结构体
│   │   ├── client.rs    # Model API client              Model API 客户端
│   │   ├── compact.rs   # Context compaction            上下文压缩
│   │   ├── tools/       # Tool system                   工具系统
│   │   ├── guardian/     # AI auto-approval              AI 自动审批
│   │   ├── memories/    # Memory extraction             记忆提取
│   │   ├── context_manager/
│   │   ├── agent/       # Multi-agent registry          多 Agent 注册表
│   │   ├── plugins/
│   │   ├── config/
│   │   └── unified_exec/
├── tools/               # Tool definitions (data only)   工具定义（仅数据）
├── protocol/            # Typed protocol                类型化协议
├── sandboxing/          # Cross-platform sandbox manager  跨平台沙箱管理器
├── linux-sandbox/       # Landlock+bwrap+seccomp
├── windows-sandbox-rs/  # RestrictedToken+ACL
├── hooks/               # Lifecycle hooks               生命周期 hooks
├── skills/              # System skills installer        系统技能安装器
├── core-skills/         # Skills loader                 技能加载器
├── codex-mcp/           # MCP client                    MCP 客户端
├── mcp-server/          # Codex-as-MCP-server           Codex 作为 MCP server
├── exec/                # Headless execution            无头执行
├── exec-server/         # Remote execution daemon        远程执行守护进程
├── app-server/          # JSON-RPC server               JSON-RPC server
├── network-proxy/       # MITM proxy                    MITM 代理
├── features/            # Feature flags                 Feature flags
├── state/               # SQLite persistence            SQLite 持久化
├── config/              # Config loading                配置加载
├── login/               # Auth                          认证
├── codex-api/           # OpenAI API client             OpenAI API 客户端
├── rollout/             # Session recording             会话录制
├── otel/                # OpenTelemetry                 OpenTelemetry
└── ... (60+ utility crates)     （60+ 个工具 crate）
```

---

*分析基于公开的 [openai/codex](https://github.com/openai/codex) 仓库（Apache-2.0 许可证）。所有代码引用均指向该开源代码库。*

## 附加图表

![Diagram 1](codex-cli-1.png)
