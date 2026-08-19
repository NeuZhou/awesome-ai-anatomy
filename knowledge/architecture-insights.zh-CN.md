# 架构洞见（Architecture Insights）：横跨 15 个 AI Agent 项目的模式与反模式（Patterns & Anti-Patterns）

<a href="architecture-insights.md">English</a>

> 对 claude-code、cline、codex-cli、deer-flow、dify、goose、guardrails-ai、hermes-agent、lightpanda-browser、mempalace、mirofish、oh-my-claudecode、oh-my-codex、openhands 和 pi-mono 的横切分析。

---

## 1. 架构分类法（Architecture Taxonomy）

读完这 15 个项目之后，浮现出五种截然不同的架构模式：

### 模式分组（Pattern Groups）

| 模式（Pattern） | 项目 | 核心思想 |
|---------|----------|-----------|
| **While-Loop Agent** | Claude Code、Cline、Hermes Agent、Pi Mono | 单个 `while(true)` 或递归循环：流式输出 → 工具调用 → 执行 → 重复。模型本身就是调度器（scheduler）。 |
| **Queue-Pair / 事件驱动（Event-Driven）** | Codex CLI、OpenHands | 类型化的 `Submission→Event` 通道或事件流，把 Agent 核心与其前端解耦。运行时本质上是一个消息处理器。 |
| **中间件管道（Middleware Pipeline）** | DeerFlow、Dify（graphon 层） | 每条消息都要经过一条有序的可组合 middleware 链。横切关注点（日志、安全、记忆）即插即用。 |
| **MCP 扩展总线（MCP Extension Bus）** | Goose | Agent 循环刻意做得很薄；所有能力都存在于 MCP 扩展里。LLM 是一个调度器，向下分发到扩展生态。 |
| **编排层（Orchestration Layer）** | oh-my-claudecode、oh-my-codex、MiroFish | 不是独立的 Agent —— 而是叠在其他 Agent 之上的协调层。多 Agent 团队、基于文件的 IPC、分阶段（phase-gated）的管道。 |

剩下的两个项目占据着专门的小众定位：

| 小众定位（Niche） | 项目 | 角色 |
|-------|----------|------|
| **校验中间件（Validation Middleware）** | Guardrails AI | 不是 Agent —— 是一层包裹 LLM 调用的 schema 强制 + 重问（reask）层 |
| **基础设施（Infrastructure）** | Lightpanda（无头浏览器）、MemPalace（记忆层） | Agent 所*使用*的工具，而非 Agent 架构本身 |

### 哪种模式胜出？

**while-loop agent 是统治性的 —— 而这没什么问题。** Claude Code、Cline、Hermes 和 Pi Mono 全都使用某种「循环直到没有更多工具调用」的变体。它之所以胜出，是因为 90% 的 Agent 交互都是顺序性的：模型说话 → 工具执行 → 模型再说话。对这类用例而言，状态机或事件总线只是增加了形式化，却没有增加清晰度。

**但中间件管道老化得最好。** DeerFlow 的 14 段 middleware 链是数据集中最具可扩展性的架构。想加成本追踪？写一个 middleware。想要循环检测？middleware。这种可组合性意味着核心循环永不膨胀 —— 它保持精简，而能力在它周围层层堆叠。Dify 的 `graphon` 层次系统在工作流执行上实现了类似的效果。

**当你需要多个前端时，queue-pair（Codex CLI）才是正确的选择。** CLI、桌面应用、MCP server、云端 worker —— 全都提交到同一条类型化通道。如果你只做一个界面，那就是过度设计；如果你要做三个，它就值回票价了。

**那又怎样？** 如果你今天要构建一个编码 Agent，从 while-loop 起步。如果你预计会加入 5 个以上的横切关注点（成本追踪、安全、日志、记忆、循环检测），那就从第一天起就在中间件链上投入。如果你需要多个前端，就用 queue-pair。别想太复杂 —— Claude Code 用一个简单的 `while(true)` 就交付了一家万亿市值公司的主力编码工具。

---

## 2. 上帝对象问题（The God Object Problem）

**这不是趋势 —— 这几乎是普遍的。** 拥有 Agent 循环的 12 个项目中，有 10 个在中心位置都有一个巨型单文件。

| 项目 | 上帝对象（God Object） | 行数 | 它的职责 |
|---------|-----------|-------|--------------|
| **Cline** | `Task` 类（`src/core/task/index.ts`） | 3,756 | Agent 循环、流式输出、上下文管理、hooks、检查点、工具执行、UI 通信 |
| **Codex CLI** | `codex.rs` | 7,786 | 会话生命周期、回合执行、压缩（compaction）、子 Agent、工具分发 |
| **Codex CLI** | `app.rs`（TUI） | 10,851 | 整个 TUI 事件循环、渲染、状态管理 |
| **Hermes Agent** | `run_agent.py` | 9,000+ | 整个 Agent 循环，放在一个类、一个文件里 |
| **Claude Code** | `query.ts` | 1,729 | Agent 循环、API 调用、流式输出、工具分发、上下文管理 |
| **OpenHands** | `AgentController` | 1,391 | Agent 循环、卡死检测、委派、安全检查 |
| **Pi Mono** | `AgentSession` | 1,500+ | 模型管理、压缩、重试、bash 执行、扩展生命周期、会话持久化 |
| **Dify** | `dataset_retrieval.py` | 1,800 | 跨 30+ 个向量数据库的 RAG 检索编排 |
| **oh-my-claudecode** | 团队协调（`team/` 下约 125 个文件） | 194K 总计 | 分散在许多文件里，但协调逻辑彼此深度纠缠 |
| **MiroFish** | `report_agent.py` | 1,400 | 日志、数据类、prompt、ReACT 循环、报告管理 |

**增长轨迹很能说明问题：**
- Claude Code：1,729 行 → 团队自己也承认需要拆分
- Cline：3,756 行 → 本次调研中最大的单类 Agent 循环
- Hermes：9,000 行 → 26K 星之下没人愿意重构的「承重意大利面」（load-bearing spaghetti）
- Codex CLI：7,786 + 10,851 → 连它们自己的 AGENTS.md 都说「抵制往 codex-core 里加代码！」

**只有两个项目避开了它：** DeerFlow（middleware 链让核心保持精简）和 Goose（MCP 扩展把逻辑推到边缘）。正是这些项目的架构在主动阻止代码的累积。

**那又怎样？** 上帝对象不是懒惰 —— 而是引力。Agent 循环天然会吸收各种关注点，因为每一回合都需要访问上下文、工具、权限和 UI。唯一的解药是一种从结构上强制分离的模式（middleware、扩展、事件总线）。如果你不选一个，你的 Agent 循环*注定*会变成 3,000 行以上的单体。问题不是会不会，而是什么时候。

---

## 3. 上下文管理光谱（Context Management Spectrum）

这是创新最多的地方。每个项目处理上下文的方式都不同，最好与最差之间的差距是巨大的。

### 光谱

```
无上下文管理 ←————————————————————————————→ 复杂的多策略

MiroFish          Guardrails    Pi Mono       DeerFlow       Goose          Codex CLI    Cline          Claude Code    OpenHands
MemPalace(agent)  oh-my-cc     Hermes        Dify
Lightpanda        oh-my-codex
```

### 详细分布图

| 层级（Tier） | 项目 | 策略 | 唤醒时的 Token 成本 |
|------|----------|----------|---------------------|
| **无** | MiroFish、Lightpanda、Guardrails AI | 回合之间没有对话持久化（或不适用） | 不适用（N/A） |
| **基础截断** | oh-my-claudecode、oh-my-codex | 依赖宿主 Agent（Claude Code / Codex CLI）做上下文管理 | 继承（Inherited） |
| **单一策略** | Cline（截断 + 可选 auto-condense）、DeerFlow（摘要 middleware）、Pi Mono（auto-compaction + 溢出恢复） | 一种机制，达到阈值时触发 | 触发前保留完整历史 |
| **多策略** | Hermes（5 步：prune→protect head→protect tail→summarize→iterate）、Goose（阈值压缩 compact + 后台 tool-pair 摘要）、Codex CLI（inline + remote compaction） | 2-3 种协同机制 | 各异 |
| **级联/管道（Cascade/Pipeline）** | Claude Code（4 层：HISTORY_SNIP→Microcompact→CONTEXT_COLLAPSE→Autocompact）、OpenHands（10 种可组合进管道的 condense 策略） | 渐进式降级，先无损后有损 | 约 600 token（Claude Code L0+L1 级别） |

### 谁做得最好？

**OpenHands 有最精密的系统** —— 10 种可组合的 condensor，包括概率性遗忘（`AmortizedForgettingCondenser`）、主动陈述压缩（`CondensationRequestTool`，Agent 主动请求被压缩）以及可审计性（事件流中的压缩事件）。管道组合子（pipeline combinator）允许你把策略串联起来。

**Claude Code 有经受过最充分生产检验的系统** —— 4 层级联（无损删除 → 缓存层级隐藏 → 结构化归档 → 全量压缩）在大规模场景下久经沙场。其原则「先无损后有损，先局部后全局」是正确的设计哲学。

**MemPalace 有最巧妙的唤醒优化** —— 4 层记忆栈（L0 身份 ~100 tokens + L1 关键事实 ~500 tokens，按需检索）把会话启动压到 900 tokens 以内。而大多数 Agent 会加载完整历史。

**那又怎样？** 上下文管理是演示级 Agent 与生产级 Agent 之间的头号分水岭。在这里投入的项目（OpenHands、Claude Code）正是那些能支撑多小时间会话的项目。从「保留最近、总结旧文」起步，再演进到级联方案。另外，偷学 MemPalace 的分层加载思路 —— 大多数会话根本用不到深层检索。

---

## 4. 安全态势热力图（Security Posture Heat Map）

| 项目 | 沙箱（Sandbox） | 权限模型 | Prompt 注入防御 | 网络控制 | 内存安全 | **评级** |
|---------|---------|-----------------|------------------------|-----------------|---------------|-----------|
| **Codex CLI** | 原生 OS（Seatbelt/Landlock/RestrictedToken）—— 17K LOC | Guardian AI 自动批准（风险评估） | 基于 hook 的 pre_tool_use | 带域名过滤的全量 MITM 代理 | 不适用（N/A） | **A** |
| **OpenHands** | Docker 容器 | GraySwan + Invariant + LLM 风险三重栈 | 策略引擎规则 | 容器网络隔离 | N/A | **A-** |
| **Goose** | MCP 进程隔离 | 5 检查器管道（Security+Egress+Adversary+Permission+Repetition） | Pattern + ML + LLM 审查链 | 环境变量黑名单（31 个危险键） | N/A | **B+** |
| **Claude Code** | 仅 macOS sandbox-exec | 按工具粒度（per-tool）的权限模型 + 白名单 | 反蒸馏（anti-distillation）假工具 | 无（信任沙箱） | N/A | **B+** |
| **Cline** | 无（进程内） | 人在环轮询（YOLO 模式关闭全部） | 命令权限控制器（由环境变量门控） | 无 | N/A | **B** |
| **Guardrails AI** | N/A | 校验器层面（reask/fix/filter） | Hub 中的内容校验器 | N/A | N/A | **B** |
| **DeerFlow** | 本地沙箱 + 可选 Docker | 仅提示性提示（advisory notice） | 澄清 middleware（clarification） | 无 | 无认证/RBAC | **B-** |
| **Hermes Agent** | 子 Agent 工具限制 | 被屏蔽的 frozenset | 记忆威胁模式扫描 | N/A | 记忆写入扫描 | **B-** |
| **Pi Mono** | 无内置 | 基于配置的批准 | 无 | 无 | N/A | **B-** |
| **Dify** | 基于 Go 的代码沙箱 + SSRF 代理（Squid） | 多租户工作区隔离 | HTTP 节点的 SSRF 代理 | Squid 代理（所有 HTTP 都经过它） | 插件签名校验 | **B** |
| **oh-my-codex** | 继承 Codex CLI 沙箱 | 继承 Codex CLI 权限 | 无自有，依赖宿主 | 继承宿主 | N/A | **B-** |
| **oh-my-claudecode** | 继承 Claude Code 沙箱 | 继承 Claude Code 权限 | 无自有，依赖宿主 | 继承宿主 | N/A | **B-** |
| **MiroFish** | 无 | 无 | 无 | 无 | N/A | **C** |
| **MemPalace** | 无 | 仅 MCP 工具层面 | 无 | N/A | hooks 中的 shell 注入（已知问题 #110） | **C+** |
| **Lightpanda** | 单进程（无隔离） | N/A（基础设施） | N/A | N/A | 基于 arena 的内存（防泄漏，不防攻击） | **B**（就其定位而言） |

### 行业平均：**B-**

大多数项目把安全当作事后补救。只有三个（Codex CLI、OpenHands、Goose）拥有多层安全架构。中位项目只有基础的权限检查，没有任何沙箱。

**高于平均者：** Codex CLI（A）、OpenHands（A-）、Goose（B+）、Claude Code（B+）、Dify（B）

**低于平均者：** MiroFish（C）、MemPalace（C+）、以及所有从宿主继承安全的编排层

**那又怎样？** 行业还没有收敛到一种安全模式。Codex CLI 押注原生 OS 沙箱（17K 行），并且成了金标准。OpenHands 押注 Docker 隔离 + 三重分析器栈。Goose 押注可插拔的检查链。三者都有效，但它们各自都是 10K+ 行安全专用代码。如果你今天要构建一个 Agent，最低限度的可行安全是：（1）为代码执行准备沙箱；（2）写操作需要人工批准；（3）某种形式的循环检测。除此之外都是差异化。

---

## 5. Fork vs 从零构建（The Fork vs Build Decision）

| 项目 | 从零构建 | 借用的框架 | 关键依赖 | 代码质量 |
|---------|-------------------|-------------------|----------------|-------------|
| **Claude Code** |  一切皆自定义 | — | 仅 Bun 运行时 | **A-** |
| **Codex CLI** |  一切皆自定义（Rust） | — | Tokio、V8（用于 JS 沙箱） | **A** |
| **Goose** |  自定义核心 | MCP 协议（采用，而非自建） | Tokio、Axum | **A** |
| **Pi Mono** |  自定义 LLM 层、TUI、Agent 核心 | — | 仅 Node.js | **B+** |
| **Lightpanda** |  自定义浏览器引擎 | html5ever（经 FFI 的 Servo 解析器） | V8、libcurl | **A** |
| **Cline** |  自定义核心 | VS Code Extension API | Puppeteer、43 个 provider SDK | **B-** |
| **OpenHands** |  自定义核心 | LiteLLM（provider 抽象） | Docker、FastAPI | **B+** |
| **Hermes Agent** |  借鉴了 OpenClaw 的概念 | — | Python 标准库 | **B-** |
| **DeerFlow** |  构建于 LangGraph 之上 | LangGraph（重型依赖） | LangGraph、FastAPI | **B** |
| **Dify** | 部分 —— 抽取了 graphon 引擎 | Flask、Celery、ReactFlow | 30+ 个向量数据库适配器 | **B** |
| **oh-my-claudecode** |  自定义编排 | 依赖 Claude Code 作为宿主 | tmux、文件系统 IPC | **B** |
| **oh-my-codex** |  自定义编排 | 依赖 Codex CLI 作为宿主 | tmux、git worktrees | **B+** |
| **MiroFish** |  封装 OASIS（camel-ai） | OASIS 模拟引擎、Zep Cloud | Flask、OASIS | **B-** |
| **MemPalace** |  自定义（薄层） | ChromaDB（向量存储） | ChromaDB、SQLite | **B** |
| **Guardrails AI** |  自定义校验引擎 | LiteLLM（provider 抽象） | Pydantic v2、lxml | **B+** |

### 相关性分析

**从零构建的项目代码质量评级更高。** 代码质量前四名（Codex CLI A、Claude Code A-、Goose A、Lightpanda A）全都是从零构建的。从零构建的平均约 B+，而依赖框架的平均约 B-。

**但相关性 ≠ 因果性。** 从零构建的项目也背靠着资源雄厚的团队（Anthropic、OpenAI、Block/AAIF、Lightpanda GmbH）。真正的洞见是：

**依赖框架会制造一层天花板。** DeerFlow 与 LangGraph 深度耦合 —— 调试 Agent 故障时，你要穿透 LangGraph 的内部而非你自己的代码。MiroFish 与 OASIS 耦合 —— 「核心引擎」并不是它们的。Hermes 继承了 OpenClaw 的架构及其结构性债务（9K 行上帝对象）。在每种情形中，框架都提供了快速的初始速度，却也限制了架构自由度。

**例外：** Dify 把它自己的图引擎抽取成了 `graphon`（独立的 PyPI 包）。这才是正确的做法 —— 先用框架启动，等你对领域足够了解后，再把核心抽取进自己的抽象里。

**那又怎样？** 如果你有团队和时间，就从零构建 —— 你会得到更好的架构。如果你用框架，从第一天起就规划好你的抽取策略。最坏的结局，是在 LangGraph 项目上干了两年，然后 LangGraph 出了个破坏性变更。

---

## 6. 要点洞见（Takeaway Insights）

对比完这 15 个项目后，得出七个不那么显而易见的结论：

### 1. 「上下文管理才是真正的产品，其他一切都是管道（plumbing）。」

Claude Code 的 4 层级联、OpenHands 的 10-condenser 管道、MemPalace 的分层加载 —— 在上下文管理上投入最多工程量的项目，正是那些能真正扛起真实任务的。与此同时，那些编排很花哨但上下文管理很稚嫩的项目（MiroFish、oh-my-claudecode），一旦会话超过 20 分钟就撞墙了。**如果你在一个新 Agent 上分配工程量，把 40% 花在上下文管理上。**

### 2. 「上帝对象不是 bug —— 它是每个 Agent 循环的默认进化终点。」

12 个有 Agent 循环的项目中，有 10 个在中心有一个 1,400–9,000 行的单体。这不是糟糕的工程，而是架构引力。Agent 循环天然会吸收各种关注点，因为每一回合都需要访问一切。唯一避开了它的项目（DeerFlow、Goose）用的是能在物理上阻止累积的结构模式（middleware、MCP 扩展）。**如果你不选一个能抵抗上帝对象的架构，你就会长出一个来。句号。**

### 3. 「安全是一笔 10K 行的承诺，不是一个功能开关（feature flag）。」

真正具备安全性的三个项目（Codex CLI：17K 沙箱 + 8K 代理，OpenHands：Docker + 三重分析器，Goose：5-检查器管道）各自在安全专用代码上投入了 10,000+ 行。其余项目最多只有权限对话框。没有中间地带 —— 要么你承诺投入一套多层安全架构，要么你交付一个「点 OK 批准」的弹窗，而用户会在第三个提示之后开始一键批准。**为安全预算 10K 行，或者承认你根本没有安全。**

### 4. 「多 Agent 编排是个在找问题的药 —— 除了并行文件编辑这个场景。」

oh-my-claudecode（19 个 Agent）、oh-my-codex（30 个 Agent）、DeerFlow（子 Agent 池）和 Hermes（委派任务）都在多 Agent 协调上投入巨大。但没有一个证明了 19 个 Agent 比「1 个 Agent + 良好上下文管理」产出更好。多 Agent 唯一明显占优的场景是：**跨隔离 git worktrees 的并行文件编辑**（oh-my-codex）。其他一切 —— 规划 Agent、审查 Agent、批评 Agent —— 都不过是单个 Agent 的顺序工具调用而已。**除非你面对的是并行度问题（parallelism problem）而非能力问题（capability problem），否则别去构建多 Agent 系统。**

### 5. 「中间件模式是 AI Agent 中最被低估的架构。」

DeerFlow 的 14 段 middleware 链是数据集中最干净的代码库，而且它是仅有的两个避开上帝对象的项目之一。Dify 的 `graphon` 层实现了类似的可组合性。然而 15 个项目中只有 2 个使用这种模式。其他所有人要么把所有东西硬塞进循环（Claude Code、Cline、Hermes），要么把一切推给扩展（Goose）。**一条 middleware 链是一个 Agent 框架最高杠杆的架构决策。实现它只要大约 500 行，却能把一座 5,000 行的单体拦在门外。**

### 6. 「Rust vs TypeScript 是个伪选择 —— 真正的问题是『你需要原生 OS 沙箱吗？』」

Codex CLI（Rust，549K LOC）和 Claude Code（TypeScript，510K LOC）交付了可比的 Agent 功能。区别在于：Codex CLI 的 Rust 让它能直接调用 `seccomp(2)`、`landlock_add_rule(2)` 和 Windows ACL API 来做沙箱。而 Claude Code 是向外调用 `sandbox-exec`。**如果你的差异化在于沙箱即代码（sandbox-as-code），就选 Rust；如果迭代速度更重要，就选 TypeScript。语言并不决定 Agent 的质量 —— 它决定你能构建哪种安全。**

### 7. 「两年后能赢的项目，是那些今天就有干净包边界的项目。」

Pi Mono（7 个 npm 包，依赖流向严格）、Codex CLI（88 个 Cargo crate）和 Goose（干净的 crate 边界）的架构，都能让你不读其余部分就理解某一个模块。而 Cline（560K LOC，3,756 行上帝类）、Hermes（9K 行单文件）和 oh-my-claudecode（194K LOC 插件）的架构，动任何一处都需要理解一切。**功能的增长与架构清晰度是乘法关系。两年后，干净边界的项目在功能发布速度上，会超过单体项目第一年的速度。**

---

*基于对 15 个项目、总计约 380 万行、横跨 TypeScript、Rust、Python、Zig 与 Vue.js 的源码级分析生成。*
*属于 [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) 的一部分。*
