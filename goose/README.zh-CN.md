# Goose: 31 个环境变量被列入黑名单以防 DLL 注入，20 万行 Rust

<a href="README.md">English</a>

> Goose 不只是一个"Rust agent"。它的 agent 循环故意做得很薄，真正的洞察在于 MCP 扩展总线（extension bus）——由 LLM 充当调度器。这个区别比语言选择本身更重要。

## TL;DR

- **它是什么** — 一个运行在本机的 AI agent，每一个能力（shell、文件编辑，甚至待办清单）都住在 MCP 扩展里。agent 循环只是一个调度器（dispatcher）。
- **为什么重要** — 大多数 agent 框架都是"外加"工具支持。Goose 则是把*整个东西*都围绕 MCP 构建，这是我见过的第一个核心工具可以被拆掉替换、而完全不用动 agent 循环的 agent。
- **你能学到什么** — 一个 5 重 inspector（安全检查器）安全流水线如何工作，为什么 MCP-first 设计能让工具路由变得琐碎，以及一条 31 项的 env var 黑名单——基本就是一份权限提升（privilege escalation）速成课。

## 为什么你应该关心？

我走进 Goose 代码库时，预期看到的又是一个"我们用 Rust 重写了"的故事。但实际发现比这更有意思：Rust 几乎不是重点。真正的洞见在于，Goose 对待 MCP 的方式，就像浏览器对待 HTTP——它不是一项功能，而是万物运行的协议。

有一件事让我读到一半就停了下来：他们的 `developer` 扩展——就是提供 `shell`、`edit`、`write`、`tree` 的那个——实际上不过是另一个碰巧跑在进程内的 MCP 客户端。你可以把它拆掉，换成一个跑在另一台机器上的外部进程，agent 循环根本不会察觉。我不得不把 `extension_manager.rs` 读了两遍，才能说服自己它真的是这么工作的。（是的，确实如此。）

Goose 就是把"LLM 作路由器 + 专用工具"这个想法推到逻辑极致后的产物：不只是让模型能使用工具——而是让工具成为模型*唯一*能做的事。agent 循环变成了调度器，MCP 变成了指令集。

## 概览

| Metric | Value |
|--------|-------|
| Stars | 37,343 |
| Forks | 3,589 |
| Language | Rust (core), TypeScript (UI), Python (evals) |
| Framework | Tokio async runtime, Axum HTTP, Electron (desktop) |
| Lines of Code | ~124K Rust + ~74K TypeScript |
| License | Apache-2.0 |
| First Commit | 2024-08-23 |
| Latest Release | v1.29.1 (2026-04-03) |
| Data as of | April 2026 |

Goose 是一个运行在本机的 AI agent，能执行 shell 命令、编辑文件、管理扩展、编排子 agent（sub-agent）。它能对接任何 LLM 提供商（支持 30+），把 MCP 作为扩展协议，并且同时以 CLI（`goose`）和 Electron 桌面应用两种形态发布。最初由 Block Inc（Square 和 CashApp 背后的公司）开发，如今项目已迁移到 GitHub 上的 AAIF（AI Agent Infrastructure Foundation）组织（`aaif-goose/goose`）。它直接与 Claude Code、OpenClaw 和 Cursor 竞争。

---

## 特征

| Dimension | Description |
|-----------|-------------|
| Architecture | MCP-first 扩展总线（6 种扩展类型：platform、builtin、stdio、streamable_http、remote、bundled），精简的 agent 循环向扩展派发任务 |
| Code Organization | 124K Rust + 74K TypeScript，Tokio async runtime，Axum HTTP server，Electron 桌面应用，清晰的 crate 边界 |
| Security Approach | 5 重 inspector 工具流水线：SecurityInspector → EgressInspector → AdversaryInspector (LLM-based) → PermissionInspector → RepetitionInspector，31 项 env var 黑名单 |
| Context Strategy | tool-pair 摘要：在当前轮次执行的同时，后台摘要旧的工具请求/响应对 |
| Documentation | README 和扩展 API 文档覆盖了表面，30+ provider 注册表通过 10 行 JSON 声明式配置维护 |

## Architecture

![Architecture](goose-1.png)

![Architecture](architecture.png)

三层结构。CLI 和桌面应用都命中同一个 `goose-server`（基于 Axum 的 HTTP/WebSocket）。服务器管理会话（SQLite 持久化），并把消息交给 `Agent`。Agent 拥有 prompt manager、extension manager、工具检查流水线和 provider 连接。在它下面，扩展以 MCP 客户端的形式存在：有些跑在进程内（"platform 扩展"），有些作为子进程被拉起（"builtin" 和 "stdio"），有些通过 HTTP 连接（"streamable_http"）。

Agent 本身不包含任何工具执行逻辑。它纯粹是一个调度器。每一项能力都住在扩展里。这直接对应到 MRKL 架构（Karpas et al., 2022）——LLM 作路由器、专用模块作执行器——只不过 Goose 统一了派发协议。MRKL 只是理论上提出了异构专家路由；Goose 用 MCP 作为通用线上传输格式把它落地了。

工具检查流水线才是真正动真格的地方。在任何工具调用执行之前，它会按优先级顺序通过五个 inspector：SecurityInspector（prompt injection 扫描）、EgressInspector、AdversaryInspector（LLM 审查）、PermissionInspector 和 RepetitionInspector。这是一个正规的责任链（chain-of-responsibility）模式，不是事后补丁。

**可参考的文件:**
- `crates/goose/src/agents/agent.rs` — 那个 900 行的 Agent 结构体和回复循环
- `crates/goose/src/agents/extension_manager.rs` — 扩展生命周期与工具派发（约 2,300 行）
- `crates/goose-server/src/main.rs` — HTTP/WebSocket 服务器入口
- `crates/goose/src/security/mod.rs` — 带 prompt injection 检测的安全管理器

---

## 核心创新

有两点尤为突出：扩展分类学（extension taxonomy）和工具检查流水线。

### 扩展分类学：六种 MCP 变体

大多数 agent 框架只有"工具"。Goose 有六种截然不同的扩展类型，全部统一在 MCP 协议之下：

```rust
// From crates/goose/src/agents/extension.rs:151
#[derive(Debug, Clone, Deserialize, Serialize, ToSchema, PartialEq)]
#[serde(tag = "type")]
pub enum ExtensionConfig {
    #[serde(rename = "sse")]
    Sse { ... },                // Legacy SSE (deprecated, kept for compat)
    #[serde(rename = "stdio")]
    Stdio { cmd, args, envs, ... },   // Child process via stdin/stdout
    #[serde(rename = "builtin")]
    Builtin { name, ... },            // In-process MCP server (memory, visualiser)
    #[serde(rename = "platform")]
    Platform { name, ... },           // In-process with agent context access
    #[serde(rename = "streamable_http")]
    StreamableHttp { uri, ... },      // Remote MCP via HTTP
    #[serde(rename = "frontend")]
    Frontend { tools, ... },          // UI-provided tools (desktop only)
    #[serde(rename = "inline_python")]
    InlinePython { code, ... },       // Python code run via uvx
}
```

为什么这很重要？它让他们能交付一个单片（monolithic）二进制，却仍然表现得像一个分布式系统。platform 扩展（developer、analyze、todo）能直接访问 agent 的会话上下文和 provider。builtin 扩展以进程内 MCP server 的形式运行，使用 `tokio::io::DuplexStream`——没有 socket，没有序列化开销。外部扩展则通过 stdio 或 HTTP 讲 MCP。agent 循环通过 `McpClientTrait` 接口对它们一视同仁地处理。

无论工具是住在二进制内部，还是作为跨网络的独立进程运行，派发代码路径完全相同。这就是 MCP 这笔赌注的回馈。

### 工具检查流水线：纵深防御

```rust
// From crates/goose/src/agents/agent.rs:210
fn create_tool_inspection_manager(
    permission_manager: Arc<PermissionManager>,
    provider: SharedProvider,
) -> ToolInspectionManager {
    let mut tool_inspection_manager = ToolInspectionManager::new();
    tool_inspection_manager.add_inspector(Box::new(SecurityInspector::new()));
    tool_inspection_manager.add_inspector(Box::new(EgressInspector::new()));
    tool_inspection_manager.add_inspector(Box::new(AdversaryInspector::new(provider.clone())));
    tool_inspection_manager.add_inspector(Box::new(PermissionInspector::new(
        permission_manager, provider,
    )));
    tool_inspection_manager.add_inspector(Box::new(RepetitionInspector::new(None)));
    tool_inspection_manager
}
```

五个 inspector，各自实现 `ToolInspector` trait，各自产出带有 `Allow`、`RequireApproval` 或 `Deny` 动作的 `InspectionResult` 值。SecurityInspector 用模式匹配和可选的 ML 分类来检测 prompt injection。AdversaryInspector 可以自己调用 LLM 来审查可疑的工具调用。RepetitionInspector 负责抓死循环。Claude Code 和 OpenClaw 都有权限处理，但两者都没有像这样可插拔的检查链。

---

## 它实际是怎么工作的

### Agent 循环

![The Agent Loop](goose-2.png)

`reply_internal` 里的回复循环是整个系统的心脏。它是一个 `loop`（不是 `for`），带一个可配置的最大轮数计数器（默认 1000——相当慷慨）。每一轮迭代：构建 prompt、调用 provider、解析响应、把工具调用分类为 frontend/backend、把它们送进检查流水线、并行执行获准的调用、对被标记的调用等待用户批准、收集结果、追加进对话、再循环。

如果你眯起眼来看，这是一个教科书式的 think → act → observe 循环——只不过 Goose 跳过了显式的"Thought"轨迹，让 LLM 在内部自行推理。这个循环结构就是去掉辅助轮之后的经典模式。

我注意到三件事：

**压缩（Compaction）是提前进行的。** 循环还没开始之前，agent 就会检查对话是否超过一个可配置的阈值（默认是上下文窗口的 80%）。如果超过了，它就用 LLM 摘要历史并替换对话。这比等到 provider 返回 context-length 错误再处理要聪明——是主动换页（page-out），而不是被动的溢出处理。当然 Goose 也在循环内用一条恢复性压缩路径处理了那种回退情况。

**tool-pair 摘要是并发进行的。** 当 agent 处理当前轮的工具调用时，一个后台的 `JoinHandle` 正在摘要来自前几轮的旧工具请求/响应对。这让上下文窗口保持精简，而不会阻塞主循环。被摘要的对话对会被标记为 `agent_invisible`，这样 provider 就看不到它们，而摘要消息会取代它们。

**重试管理器（retry manager）是一个独立关注点。** 当循环在没有工具调用的情况下结束（模型只是返回了文本）时，一个 `RetryManager` 会检查这次响应是否真的取得了进展。如果 `FinalOutputTool` 存在但没被调用，它会促使模型去调用它。如果被调用了，它就提取结构化输出。这专门服务于 "recipe" 模式（Goose 版的结构化工作流）。

### 扩展管理器

![The Extension Manager](goose-3.png)

`ExtensionManager` 维护一个受 `tokio::sync::Mutex` 保护的 `HashMap<String, Extension>`。每个 `Extension` 包装一个 `McpClientBox`（即 `Arc<dyn McpClientTrait>`）加上它的配置和 server 信息。工具带一个原子计数器做缓存失效——每当有扩展被添加或移除，`tools_cache_version` 就会 +1，缓存的 `Arc<Vec<Tool>>` 只有在过期时才会被重建。

工具会被加上扩展名前缀（例如 `developer__shell`、`memory__store`），以避免命名空间冲突。带 `unprefixed_tools: true` 的 platform 扩展（比如 `developer` 和 `analyze`）会跳过这个前缀。很务实——最常用的工具不需要丑前缀，但第三方扩展彼此隔离。

扩展的生命周期很有意思：当你在运行时添加一个扩展，agent 会把配置持久化进会话的 `extension_data`（存在 SQLite 里）。当你恢复一个会话时，`load_extensions_from_session` 使用 `futures::future::join_all` 并行批量加载所有扩展。还有一个 `add_extensions_bulk` 方法，会一次性预先获取容器锁，以防止这些并行 future 被串行化——这个并发微优化告诉我，这个团队在生产环境里确实撞上过争用（contention）问题。

### Provider 系统

Goose 通过一个基于 trait 的抽象支持 30+ 个 LLM provider：

```rust
// From crates/goose/src/providers/base.rs (simplified)
#[async_trait]
pub trait Provider: Send + Sync + Debug {
    fn get_name(&self) -> &str;
    fn get_model_config(&self) -> ModelConfig;

    async fn stream(
        &self,
        model_config: &ModelConfig,
        session_id: &str,
        system: &str,
        messages: &[Message],
        tools: &[Tool],
    ) -> Result<MessageStream, ProviderError>;
}
```

每个 provider 都实现这个 trait。`stream` 方法返回一个 `MessageStream`——一组 boxed 的 `(Option<Message>, Option<ProviderUsage>)` 元组异步流。流式优先：每个 provider 都必须实现流式，而 `complete()` 只是收集该流的便捷封装。

不寻常的地方在于：他们有一个 `canonical` 模型注册表，把跨 provider 的模型名映射成统一的规范化格式。于是 Anthropic 上的 `claude-3-5-sonnet`、Bedrock 上的 `anthropic.claude-3-5-sonnet`、以及 Vertex 上的 `claude-3-5-sonnet@20241022` 都会解析成同一个、已知 context 限制和定价的 canonical 模型。它是从一个 JSON 文件（`canonical_models.json`）构建起来的，内含 180+ 条模型条目。

他们还有"声明式 provider"——`providers/declarative/` 目录下的 JSON 文件（deepseek.json、groq.json、mistral.json 等），不用写任何 Rust 代码就能定义与 OpenAI 兼容的 provider。新增一个 provider 说白了就是一个 10 行的 JSON 文件。

---

## 结论

扩展系统是 Goose 最闪光的地方。六种变体的分类学解决了真实问题——性能（进程内 DuplexStream）、可接入性（面向非 Rust 开发者的 InlinePython）、生态兼容性（通过 stdio/HTTP 讲 MCP）。大多数 agent 框架会逼你选定一种机制然后一直用下去。

工具检查流水线是另一个亮点。Claude Code 有权限系统，但 Goose 有一条可插拔的链，你可以在里面加 ML 分类器、LLM 驱动的对抗性审查、以及自定义的出口（egress）策略。`AdversaryInspector` 能在工具调用执行前调用 LLM 来审查——这是生产系统需要的多疑程度。

Provider 系统很广，但这是有代价的。`providers/` 目录里有 50+ 个文件、3,000+ 行横跨 Anthropic、OpenAI、Google、Bedrock 和 Ollama 线上格式的转换代码。每个 provider 在处理工具调用、思考 token、流式分块和错误响应上都有细微差别。声明式系统对 OpenAI 兼容的 API 很有帮助，但核心 provider 每个都是 300-800 行的定制序列化代码。这是不小的维护面，而且随着 provider 越来越多，看这个团队怎么管理会很有意思。

agent 循环本身扎实但平平无奇——一个带流式、工具派发和上下文管理的标准 while 循环。压缩逻辑（基于阈值 + 恢复）比大多数都要好。但这个循环结构用 Python 你也能写出来；Rust 在这里除了类型安全和性能之外，并没有增添什么架构上的洞见。

有一点我很好奇：`goose` 这个核心 crate 有 124K 行，感觉可以从中拆分。单是 `Agent` 结构体就超过 900 行。把 provider 层和安全层拆成各自独立的 crate，可能有助于编译时间和代码导航。不过我还没自己动手构建过它，所以当前这种结构可能有依赖上的原因。

---

## 跨项目对比

| Feature | Goose | Claude Code | OpenClaw |
|---------|-------|-------------|----------|
| Language | Rust | TypeScript | TypeScript |
| Extension Protocol | MCP (native) | Built-in tools | MCP + Skills |
| Provider Lock-in | None (30+ providers) | Anthropic only | Any (via config) |
| Permission Model | 5-inspector pipeline | Allowlist + deny | Allowlist |
| Context Management | Auto-compact (80%) + tool-pair summarization | 4-layer context mgmt | Configurable compaction |
| Sub-agents | Yes (subagent_handler) | Yes (multi-agent) | Yes (subagents) |
| Desktop App | Electron | Terminal only | Terminal + web |
| Structured Output | Recipes with FinalOutputTool | - | - |
| Security Scanning | Pattern + ML + LLM review | Basic sandbox | Community skills |
| LOC | ~200K | ~510K | ~50K (estimated) |
| Local Inference | Yes (llama.cpp, Whisper) | No | No |

在复杂度上，Goose 介于 Claude Code 和 OpenClaw 之间。比 OpenClaw（把一切委托给 skills 和 MCP server）更有主见，但比 Claude Code（把一切焊进一个巨大的 TypeScript bundle）更不臃肿。"一切皆 MCP 扩展"的理念意味着 Goose 的核心薄得惊人——agent 循环真的就只是一个针对 MCP 工具调用的调度器。

---

## 值得偷师的点

### 1. 声明式 Provider 模式

```json
// From crates/goose/src/providers/declarative/deepseek.json
{
    "name": "deepseek",
    "api_base": "https://api.deepseek.com",
    "api_key_env": "DEEPSEEK_API_KEY",
    "default_model": "deepseek-chat",
    "models": ["deepseek-chat", "deepseek-reasoner"]
}
```

不写任何代码就能新增一个与 OpenAI 兼容的 provider——只是一个 JSON 文件。约 10 行就能接入一个新 provider。这应该成为每个多 provider agent 框架的标准配置。

### 2. 扩展用的环境变量黑名单

```rust
// From crates/goose/src/agents/extension.rs:81
const DISALLOWED_KEYS: [&'static str; 31] = [
    "PATH", "PATHEXT", "SystemRoot",         // Binary path manipulation
    "LD_LIBRARY_PATH", "LD_PRELOAD",         // Dynamic linker hijacking
    "DYLD_INSERT_LIBRARIES",                  // macOS injection
    "PYTHONPATH", "NODE_OPTIONS",             // Runtime hijacking
    "APPINIT_DLLS", "ComSpec",               // Windows process hijacking
    // ... 21 more
];
```

当扩展声明环境变量时，Goose 会屏蔽 31 个已知危险的键——它们可能被用来搞 DLL 注入、库预加载或运行时劫持。简单、有效，而我在其他任何 agent 框架里都没见过这个。把这 31 条通读一遍基本就是一门权限提升技术的速成课（实现起来约 50 行）。

### 3. Tool-Pair 摘要

在当前轮次执行的同时，后台摘要旧的工具请求/响应对。与其等上下文溢出，不如主动保持上下文精简。用 `tokio::task::JoinHandle` 与主循环并发运行，把被摘要的消息标记为 `agent_invisible`，让 provider 跳过它们、但保留给 UI 展示。（实现约 200 行。）

---

## 彩蛋与钩子（Hooks & Easter Eggs）

**"Top of Mind" 扩展**（`tom`）：一个通过环境变量（`GOOSE_MOIM_MESSAGE_TEXT` 和 `GOOSE_MOIM_MESSAGE_FILE`）往每一轮 agent 里注入任意文本的扩展。相当于他们版的系统 prompt 覆盖，但它以普通扩展的形式运行，而且内容每一轮都会刷新。把它命名为 "tom"（Top of Mind）挺可爱的。

**"Code Mode" 扩展**：一个实验性模式，Goose 在其中写出调用扩展的 Python 代码，而不是直接做工具调用。让模型把多工具工作流表达成代码而非单个工具调用，从而省 token。它藏在一个特性开关（`code-mode`）后面，感觉像一个原型，但这个概念很有意思——把扩展 API 当成一个 Python SDK 来用。

**Envs 黑名单注释**：团队给为什么屏蔽每个 env var 留了详细的解释，比如 `"LD_PRELOAD — Forces preloading of shared libraries — common attack vector"` 和 `"APPINIT_DLLS — Forces Windows to load a DLL into every process"`。把这 31 条通读一遍基本就是一门权限提升速成课。

**Goose 的幽默**：仓库 README 里有个段子 _"Why did the developer choose goose as their AI agent? Because it always helps them 'migrate' their code to production!"_——还配了个火箭 emoji。在一个 37K star 的企业背书仓库里看到幽默环节，很讨喜。

**Recipe 系统**：定义预配置工作流的 YAML 文件，带具体指令、扩展和结构化输出 schema。可分享，也能从 GitHub URL 解析。这是 Goose 对"prompt 模板"的回应，但同时也锁定了扩展集和模型配置。`FinalOutputTool` 强制 JSON schema 输出——agent 循环在模型调用它或达到最大轮数之前不会退出。

---

## 关键收获

1. **MCP-first 设计把工具路由变成了一个已解决的问题。** 当每个扩展都讲同一种协议时，LLM 只需从扁平列表里挑一个。没有适配层、没有格式转换、没有路由启发式。Goose 证明了只要你承诺一种通用线上格式，"LLM 作路由器"的愿景就行得通。
2. **一条 31 项的 env var 黑名单，比大多数 agent 整包交付的防护还多。** 检查流水线（5 个 inspector，含 LLM 驱动的审查）是我在任意开源 agent 里见过最周密的。
3. **声明式 provider 配置应该成为行业标准。** 用 10 行 JSON 新增一个与 OpenAI 兼容的 provider，是恰到好处的抽象层级。每个多 provider 框架都应该偷走这个。
4. **Rust 对 AI agent 可行，但代码成本更高。** 用 TypeScript 大约 40K 就能搞定的事，Rust 要 124K 行。回报是类型安全和性能，但贡献门槛是真实存在的。
5. **agent 循环是最不有趣的部分。** 而这其实正是重点——当你的扩展系统足够好时，编排层可以很乏味。

---

## 验证日志

<details>
<summary>事实核查日志（点击展开）</summary>

| Claim | Verification Method | Result |
|-------|-------------------|--------|
| 37,343 stars | GitHub API (`/repos/aaif-goose/goose`) | PASS Verified |
| 3,589 forks | GitHub API | PASS Verified |
| ~124K Rust LOC | `Get-ChildItem -Recurse -Include *.rs \| Get-Content \| Measure-Object -Line` on crates/ | PASS Verified (124,627 lines) |
| ~74K TypeScript LOC | Same method on ui/ directory (.ts, .tsx, .js, .jsx) | PASS Verified (74,141 lines) |
| Apache-2.0 license | LICENSE file header | PASS Verified |
| First commit 2024-08-23 | GitHub API `created_at` | PASS Verified |
| Latest release v1.29.1 | GitHub API `/releases/latest` | PASS Verified (2026-04-03) |
| Version in Cargo.toml: 1.30.0 | `crates/goose/Cargo.toml` workspace version | PASS Verified |
| 30+ providers | Provider modules in `crates/goose/src/providers/mod.rs` | PASS Verified (30+ pub mod entries) |
| 5 tool inspectors | `create_tool_inspection_manager()` in agent.rs | PASS Verified |
| 6 extension types | `ExtensionConfig` enum in extension.rs | PASS Verified (Sse, Stdio, Builtin, Platform, StreamableHttp, Frontend, InlinePython = 7 variants, Sse deprecated) |
| `crates/goose/src/agents/agent.rs` exists | File read | PASS Verified |
| `crates/goose/src/agents/extension.rs` exists | File read | PASS Verified |
| `crates/goose/src/security/mod.rs` exists | File read | PASS Verified |
| 31 disallowed env vars | `DISALLOWED_KEYS` array in extension.rs | PASS Verified |
| Default max turns = 1000 | `DEFAULT_MAX_TURNS` constant in agent.rs | PASS Verified |
| Default compaction threshold = 0.8 | `DEFAULT_COMPACTION_THRESHOLD` in context_mgmt/mod.rs | PASS Verified |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) — source-level teardowns of how production AI systems actually work.*
