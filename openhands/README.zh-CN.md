<a href="README.md">English</a> | <b>简体中文</b>

# OpenHands：10 种有意识地管理记忆的方式，7 万 Star，40 万行迁移中的 Python

## TL;DR

- **它是什么** - 最热门的开源 "自己造一个 Devin" 平台，带 Docker 沙箱、6 种 Agent 类型，以及一个能自动修复 GitHub issue 的 resolver
- **为什么值得看** - 它是所有开源 Agent 里上下文管理系统最复杂的（10 种可组合的压缩策略），还叠加了一个别人都没有的三层安全栈
- **你会学到什么** - 怎么搭一条 condenser 流水线、为什么主动式记忆管理很重要，以及当你把整个代码库标记为废弃却还在持续发布时会发生什么

## 为什么要关心？

有件事让我猝不及防：OpenHands 让 Agent 可以主动 *要求* 忘记东西。

大多数 Agent 撞上上下文窗口，就像汽车撞墙——系统要么截断要么摘要，Agent 自己完全没有发言权。OpenHands 给了 Agent 一个 `CondensationRequestTool`。Agent 可以真的说出"我的上下文快满了，现在就把我压缩一下"。这……是我以前没见过的东西。（我很好奇它在实际运行中 vs 系统触发的压缩到底效果如何——等 benchmarks 出来会很有意思。光这个想法本身就很抓人。）

然后还有那个卡死检测器（stuck detector）。不是一个"重试 3 次就放弃"的计数器——而是一个 487 行的类，专门分析事件历史里的重复模式、检测"错误-动作"循环，并通过改变 Agent 的应对方式来尝试打破死循环。这个东西还自带测试套件（409 行）。大多数 Agent 都假装循环这事不存在。

哦对了，整个代码库都贴着日期为 2026 年 4 月 1 日的废弃横幅。那个日期已经过了。旧代码还在跑着。欢迎来到 OpenHands。

## 一瞥

| 指标 | 值 |
|--------|-------|
| Stars | 70,860 |
| Forks | 8,886 |
| 语言 | Python (287K 行) + TypeScript (114K 行) |
| 技术栈 | FastAPI (server), LiteLLM (providers), Docker (sandboxing) |
| 总代码行数 | ~400K |
| 许可证 | NOASSERTION (LICENSE 文件里有 MIT header) |
| 首次提交 | 2024-03-13 |
| 原名 | OpenDevin - 后改名为 OpenHands |
| GitNexus 索引 | 21,157 节点, 66,716 边, 1,102 聚类, 300 条执行流 |
| 数据截至 | April 2026 |

OpenHands 是一个面向软件开发、基于 Web 的 AI Agent 平台。在 Docker 沙箱里运行代码，支持 6 种 Agent 类型，有 10 种记忆压缩策略、3 个安全分析器、7 个 git 平台的集成，以及一个企业级产品层。它原名 OpenDevin（那个"我们来做开源版 Devin"的项目），后来改名 OpenHands，GitHub 组织也从 `All-Hands-AI` 迁移到了 `OpenHands`（`OpenHands/OpenHands`）。

> **论文链接：** OpenHands 平台论文 - *"OpenHands: An Open Platform for AI Software Developers as Generalist Agents"* (Wang, Neubig et al., arXiv:2407.16741, ICLR 2025) - 覆盖了架构、沙箱设计与多 Agent 协作。

---

## 特性

| 维度 | 描述 |
|-----------|-------------|
| 架构 | 事件驱动的 Agent 循环 (1391 行)、6 种 Agent 类型、每个会话一个 Docker 沙箱、迁移期间 V0/V1 两套架构共存 |
| 代码组织 | 400K LOC (287K Python + 114K TypeScript)、FastAPI server、LiteLLM providers、21,157 节点的 GitNexus 索引，含 1,102 个聚类 |
| 安全方案 | 三层：GraySwan (对抗性测试) + Invariant (运行时策略) + LLM 分析器 (对 Agent 行为的语义审查) |
| 上下文策略 | 10 段 condenser 流水线：从观察遮蔽到结构化摘要再到摊还式遗忘（amortized forgetting）的渐进压缩 |
| 文档 | 代码注释扎实、架构文档默认读者熟悉 V0/V1 的划分、废弃横幅日期为 2026 年 4 月 1 日 |

## 架构

![Architecture](architecture.png)

<details>
<summary>Mermaid 源码（点击展开）</summary>

```mermaid
graph LR
    subgraph Entry["Entry Points"]
        WebUI["Web UI\n(React + Vite)"]
        CLI["CLI\n(headless mode)"]
        Resolver["Issue Resolver\n(PR/issue automation)"]
    end

    subgraph AppServer["V1 App Server (FastAPI)"]
        ConvMgr["Conversation Manager\n(886 lines)"]
        Routes["Routes\n(82 clusters)"]
        Auth["Auth Layer"]
    end

    subgraph V0Core["V0 Legacy Core (deprecated)"]
        AgentCtrl["AgentController\n(1,391 lines -- Central Orchestrator)"]
        StuckDet["StuckDetector\n(487 lines)"]
        EventStream["EventStream\n(pub/sub event bus)"]
    end

    subgraph Agents["Agent Hub (6 agents)"]
        CodeAct["CodeActAgent\n(primary agent)"]
        Browsing["BrowsingAgent"]
        VisualBrowse["VisualBrowsingAgent"]
        LOC["LOCAgent"]
        ReadOnly["ReadOnlyAgent"]
        Dummy["DummyAgent\n(testing)"]
    end

    subgraph Memory["Memory System"]
        ConvMemory["ConversationMemory"]
        Condenser["Condenser Pipeline\n(10 strategies)"]
    end

    subgraph Security["Security Layer"]
        GraySwan["GraySwan Analyzer\n(Cygnal API)"]
        Invariant["Invariant Analyzer\n(policy engine)"]
        LLMRisk["LLM Risk Analyzer"]
    end

    subgraph Runtime["Runtime Layer"]
        Docker["Docker Runtime"]
        K8s["Kubernetes Runtime"]
        Local["Local Runtime"]
        Remote["Remote Runtime"]
        ActionExec["Action Execution Server\n(in-sandbox)"]
    end

    subgraph Integrations["Git Integrations"]
        GH["GitHub"]
        GL["GitLab"]
        BB["Bitbucket"]
        BBDev["Bitbucket DC"]
        Azure["Azure DevOps"]
        Forgejo["Forgejo"]
    end

    WebUI --> Routes
    CLI --> AgentCtrl
    Resolver --> AgentCtrl
    Routes --> ConvMgr --> AgentCtrl
    AgentCtrl --> EventStream
    AgentCtrl --> StuckDet
    AgentCtrl --> CodeAct
    CodeAct --> ConvMemory --> Condenser
    AgentCtrl --> Security
    AgentCtrl --> Runtime
    Runtime --> ActionExec
    ConvMgr --> Integrations
```

</details>

五层。三个入口点（web UI、CLI、issue resolver）汇聚进 V1 App Server，再由它路由到 V0 Legacy Core。核心是事件驱动的，围绕 `AgentController` 展开——一个 1,391 行的类，负责……几乎所有事情。Agent 循环、卡死检测、委派、安全检查。Agent（主要是 CodeActAgent）产生动作，经过 Memory 和 Security 之后才触及 Runtime，由 Runtime 在 Docker 容器里执行。

需要内化的关键一点是：**这个代码库正处于主动迁移中。** `controller/`、`agenthub/`、`security/` 和 `runtime/` 里的每个文件都挂着指向 V1 Software Agent SDK 的废弃横幅。V1 app server（`app_server/`）已经在了，15,218 行，但它仍然调用 V0 的 controller 来做真正的 Agent 循环。所以路由是 V1，而 Agent 大脑是 V0。你可以把这想象成一边住着、一边装修房子——居然一直没坏，挺 impressive 的。

**值得深挖的文件：**
- `openhands/controller/agent_controller.py` — 1,391 行的中央编排器 (Legacy V0)
- `openhands/controller/stuck.py` - 487 行的卡死检测 (Legacy V0)
- `openhands/memory/condenser/condenser.py` - Condenser 基类和注册表
- `openhands/security/grayswan/analyzer.py` - GraySwan 安全分析器
- `openhands/server/conversation_manager/standalone_conversation_manager.py` - 886 行的 V1 会话管理器

---

## 核心创新

### Condenser 系统：10 种遗忘方式

![Condenser Pipeline](openhands-1.png)

大多数 Agent 只有一种上下文管理策略。"满了就摘要"或者"从头截断"。二选一，完事。OpenHands 有**十种**，而且你可以把它们串起来。

这直接源自 MemGPT 论文 (Packer et al., arXiv:2310.08560) —— 把 LLM 的上下文窗口当作 OS 对待主内存那样，做智能换页换出。但 OpenHands 比简单的两级方案走得更远，它提供了一整套带不同取舍的压缩策略菜单：

| Condenser | 行数 | 策略 |
|-----------|-------|----------|
| `NoOpCondenser` | 22 | 直通（不做压缩） |
| `RecentEventsCondenser` | 31 | 只保留最近的 N 个事件 |
| `ObservationMaskingCondenser` | 39 | 用占位符替换观察内容 |
| `BrowserOutputCondenser` | 49 | 专门压缩冗长的浏览器输出 |
| `AmortizedForgettingCondenser` | 69 | 概率性地丢弃较老的事件（指数衰减） |
| `LLMAttentionCondenser` | 140 | 用 LLM 给事件重要性打分，保留高分的那些 |
| `LLMSummarizingCondenser` | 182 | 由 LLM 生成一个摘要来替换历史 |
| `ConversationWindowCondenser` | 188 | 可配置 keep-first/keep-last 的滑动窗口 |
| `StructuredSummaryCondenser` | 329 | LLM 生成带任务进度跟踪的结构化摘要 |
| `Pipeline` | 50 | 按顺序串联多个 condenser |

`Pipeline` 这个组合器是关键组件。你可以跑 `BrowserOutputCondenser` → `ObservationMaskingCondenser` → `LLMSummarizingCondenser`，先清掉浏览器噪音，再遮蔽冗长的观察，最后做摘要。每一步都在逐步压缩上下文。

`RollingCondenser` 基类引入了 `should_condense` / `get_condensation` 的分离，我觉得这个设计被低估了。condenser 不只是返回事件——它还能返回一个 `Condensation` 对象，这个对象是一个会进入事件流的动作。所以压缩本身变成了一个可审计的事件。你可以翻历史，精确看到上下文是在何时、因何被压缩的。（大多数系统只是悄悄丢弃东西，你永远不知道丢了啥。）

`AmortizedForgettingCondenser`（69 行）大概是我最喜欢的一个。它不是在窗口边界硬截断，而是给每个事件分配一个随年龄衰减的存活概率。较老的事件被概率性地丢弃。Agent 是逐渐遗忘，而不是悬崖式跌落。想法很简单，69 行，而且我在别的生产项目里从没见过。

### 三层安全

![Security Architecture](openhands-2.png)

```
SecurityAnalyzer (base)
├── GraySwanAnalyzer     → External API (Cygnal) - ML-based risk scoring
├── InvariantAnalyzer    → Policy engine - rule-based action filtering
└── LLMRiskAnalyzer      → LLM-based - asks the model to evaluate its own actions
```

**GraySwan**（208 行）把最近的会话历史送到一个外部 API（Cygnal），拿回一个安全分数，再映射成 LOW/MEDIUM/HIGH。"打电话给朋友"式的方案——把安全判断外包给一个专门的模型。

**InvariantAnalyzer**（133 行）用了一个策略引擎。你定义 Agent 能做什么/不能做什么的规则，它逐条检查每个动作。还有个"请求确认"模式，违规动作触发的是用户审批而不是直接拒绝。挺灵活的。

**LLMRiskAnalyzer**（48 行）是最轻量的——它让驱动 Agent 的*同一个 LLM* 来评估自己的动作。自我评估有已知的局限（自我反思有帮助，而且还在持续改进），而这种方式在依赖上零成本，同时能抓住明显的坑。

我扫过的其他开源 Agent，没有一个把这三者全用上的。Goose 是模式匹配 + LLM 审查。Claude Code 是 allowlist。OpenHands 把外部 ML + 策略引擎 + 自我评估叠在一起，而且它们是可以组合的。

### 卡死检测器：487 行的偏执

`StuckDetector` 不是一个工具函数，也不是重试计数器。它是一个专门的类，用来分析事件历史中的模式：

- 重复的相同动作（同一个命令出现 N 次）
- 错误-动作循环（同一个错误 → 同一个修复 → 同一个错误）
- 语法错误死循环（它盯着看的特定 Python 错误信息）
- 交互模式 vs headless 模式行为不同（交互模式只看最后一条用户消息之后的历史）
- 产出一个 `StuckAnalysis` dataclass，带有循环类型、重复次数和起始索引

检测到卡死时，controller 会发出一个 `LoopDetectionObservation`，并调用 `_handle_loop_recovery_action`，通过改变应对方式来打破这个循环。还有一个 409 行的测试类（`TestAgentControllerLoopRecovery`）专门测恢复逻辑。

这是所有开源 Agent 里最认真的卡死检测。大多数 Agent 要么无视循环（Cline、Dify——它们会乐此不疲地无限转圈），要么有一个"max retries"计数器（Claude Code）。OpenHands 把它当成一个第一等的工程问题来处理。说真的，它本来就是——任何一个看 Agent 把同一个坏掉的 `pip install` 重试五次的人都知道这一点。

---

## 它到底怎么工作

### Agent Hub：6 种分工不同的 Agent

OpenHands 内置六个 Agent，但真正干重活的是 `CodeActAgent`。其余的都是为专门任务或测试准备的：

| Agent | 用途 | 关键特征 |
|-------|---------|-----------|
| `CodeActAgent` | 主要编码 Agent | 函数调用 + 8 个工具 (bash, browser, edit, ipython, think, finish, condensation request, task tracker) |
| `BrowsingAgent` | 只做网页浏览 | 专门的浏览器交互 |
| `VisualBrowsingAgent` | 基于截图的浏览 | 用截图而不是 DOM |
| `LOCAgent` | 定位 Agent | 找出相关的代码位置 |
| `ReadOnlyAgent` | 只读分析 | 不能修改文件 |
| `DummyAgent` | 测试 | 为 CI 提供可预测的动作 |

`CodeActAgent`（316 行）用函数调用来调用工具——不是自由文本。每个工具都是一个类：`create_cmd_run_tool` 用于 bash、`BrowserTool` 用于网页、`LLMBasedFileEditTool` 用于 AI 编辑、`create_str_replace_editor_tool` 用于外科手术式的替换、`CondensationRequestTool` 用于主动式上下文压缩、`ThinkTool` 用于草稿推理、`create_task_tracker_tool` 用于进度跟踪、`FinishTool` 用于收尾。

这里的工具设计反映了一个关键洞察：你给 Agent 的接口，比用哪个模型更重要。CodeActAgent 的 8 个工具都经过精心界定：bash 干通用活、两个不同的编辑工具（AI 驱动 vs 外科手术式的），还有那个元认知的压缩请求工具。

### 事件驱动核心

一切都是事件。动作、观察、消息、状态变更——全都流经一个 `EventStream` 的 pub/sub 总线。controller、Agent 和 runtime 全都订阅它。

```
User message → MessageAction → EventStream
                                    ↓
AgentController.on_event() → step() → agent.step(state)
                                    ↓
                              Action (e.g., CmdRunAction)
                                    ↓
                          SecurityAnalyzer.security_risk()
                                    ↓
                          Runtime.execute(action)
                                    ↓
                          Observation (e.g., CmdOutputObservation)
                                    ↓
                              EventStream → AgentController
                                    ↓
                              Next step...
```

这本质上是一个用事件溯源（event sourcing）实现的"思考 → 行动 → 观察"循环。`ActionType` 枚举有 20+ 个变体：`RUN`、`READ`、`WRITE`、`EDIT`、`BROWSE`、`BROWSE_INTERACTIVE`、`RUN_IPYTHON`、`DELEGATE`、`FINISH`、`REJECT`、`MCP`、`THINK`。每个都映射到一个类型化的 dataclass。事件溯源意味着你可以从事件日志重放整个 Agent 会话——对调试有用，但对存储账单就不那么友好了。

### Docker 沙箱

runtime 会为代码执行部署 Docker 容器。每个容器里跑一个 `ActionExecutionServer`，接收来自宿主机的命令。四种 runtime 实现：

- **Docker** - 标准容器生命周期
- **Kubernetes** - K8s pod 管理
- **Local** - 直接在宿主机执行（仅限开发，生产环境大概率别这么干）
- **Remote** - 连接到一个预先配置好的 runtime

Docker runtime 挂载一个工作区目录，在里面跑 `action_execution_server.py`。文件操作、shell 命令、Jupyter cell、浏览器自动化——全都通过 HTTP 在宿主机和沙箱之间流动。

### Agent 委派

`AgentController` 支持层级式委派。当 CodeActAgent 发出 `AgentDelegateAction` 时，controller 会用不同的 Agent 类型 spawn 出一个子 `AgentController`。子 controller 有自己的状态、自己的迭代预算，还可以继续往下一层委派。父子关系通过 `parent` 和 `delegate` 属性跟踪。

所以你会看到这种模式：CodeActAgent 把网页调研委派给 BrowsingAgent，后者完成后把结果返回给父级。每个委派对象都在一个全局迭代预算内运行。这个模式和任何编排器派发给专门 Agent 的方式一样——但它是作为一个具体的运行时机制实现的，而不是靠 prompt 工程。

---

## V0/V1 的分裂

房间里的那头大象。每一个核心文件都带着这么一段：

```python
# IMPORTANT: LEGACY V0 CODE - Deprecated since version 1.0.0, scheduled for removal April 1, 2026
# V1 replacement for this module lives in the Software Agent SDK.
```

V1 被拆成了两部分：
1. **Software Agent SDK**（外部仓库：`github.com/OpenHands/software-agent-sdk`）- 新的 Agent 核心
2. **`openhands/app_server/`**（本仓库里 15,218 行）- 新的 web server

V1 app server 负责会话、设置、认证、git 集成、用户管理。但真正的 Agent 循环呢？仍然委托给 V0 的 `AgentController`。迁移进行中，废弃日期已过，而实际在跑的正是 V0 代码。

对贡献者来说是个有意思的局面：注释明明白白写着"请避免扩展这个遗留文件"，而这个遗留文件*恰恰*就是当前的产品本体。实际中，大多数团队的做法是：新功能往 V1 加，需要时再对 V0 做外科手术式的修补。

---

## 结论

condenser 流水线是最亮眼的。十种可组合的策略、主动式压缩请求、可审计的压缩事件——这是我读过的所有开源 Agent 里最有想法的上下文管理。如果你在造 Agent 且需要上下文管理的灵感，从这里开始。（我特别想看各种流水线组合孰优孰劣的 benchmarks——代码就在那儿，配上评估数据会是很棒的补充。）

安全这块比开源 Agent 领域里的任何东西都更有结构。三种互补的方案，可以单独用也可以一起用。对比一下 Claude Code 的静态 allowlist，或者 Cline 那种 ¯\_(ツ)_/¯ 的处理方式。

卡死检测是其他项目明天就该偷走的东西。一个 487 行的专门类，带模式分析，还有一个货真价实的测试套件。这就是"认真对待一个问题"该有的样子。

但是。V0/V1 迁移是房间里那头大象。28.7 万行 Python 挂着废弃横幅且时间表一拖再拖，意味着你在上面盖楼之前，得先确认哪条代码路径才是正典。1,391 行的 `AgentController` 是个该被拆解成聚焦模块的候选——而 V1 SDK 恰恰承诺了这一点。

`critic` 模块很薄——总共 57 行。`AgentFinishedCritic` 检查 Agent 是否调用了 finish、以及 git patch 是否非空。基类很干净；往里面加更丰富的评估器会是高杠杆的事。（在这里接入 SWE-bench 打分会有意思。）

我会用它吗？做自动化 issue 解决和 PR 工作流——绝对会，那个带 7 个 git 平台集成的 resolver 模块（7,039 行）久经实战淬炼。做交互式编码，CodeActAgent + Docker 沙箱比大多数替代方案更安全。而在任何内部 API 上做长期建设之前，跟踪一下 V0/V1 的局势是值得的。

---

## 跨项目对比

| 特性 | OpenHands | Claude Code | Goose | Cline |
|---------|-----------|-------------|-------|-------|
| 语言 | Python + TS | TypeScript | Rust | TypeScript |
| 沙箱 | Docker 容器 | OS seatbelt/landlock | MCP 进程隔离 | 无 |
| 上下文管理 | 10 种 condenser 策略 | 4 层压缩 | 自动压缩 + 成对摘要 | 滑动窗口 |
| 安全 | GraySwan + Invariant + LLM | 权限 allowlist | 5 检查器流水线 | 用户管理 |
| 卡死检测 | 专用 487 行检测器 | 基础重试 | RepetitionInspector | 无 |
| Agent 类型 | 6 (专门化) | 1 (通用) | 1 (通用) | 1 (通用) |
| 自我批评 | AgentFinishedCritic (最简) | 无 | 无 | 无 |
| Git 集成 | 7 个平台 | 仅 GitHub | 无 | 无 |
| 委派 | 层级式子 Agent | 多 Agent | 子 Agent handler | 无 |
| LOC | ~400K | ~510K | ~200K | ~560K |

OpenHands 赢在广度上。更多种 Agent 类型、更多种压缩策略、更多层安全、更多 git 集成。但这种广度是要付出复杂度代价的——V0/V1 过渡，外加一个一边发布一边被重写的 40 万行代码库，要 navigate 的东西实在太多。Claude Code 和 Goose 更内聚——东西更少、代码更统一。Cline 走了另一条路：聚焦 VS Code 集成和 provider 广度，而不是沙箱或卡死检测，而且它是最容易读懂的。

---

## 值得偷走的东西

### 1. Condenser 流水线模式

可组合、可注册的压缩策略 + 一个流水线组合器：

```python
class Condenser(ABC):
    @abstractmethod
    def condense(self, view: View) -> View | Condensation:
        pass

CONDENSER_REGISTRY: dict[type[CondenserConfig], type[Condenser]] = {}
```

任何 Agent 框架都能用上这个。把压缩策略定义为插件、注册它们、串联它们。`Condensation` 返回类型（事件流里的一个动作）让整件事可审计。流水线约 50 行，每个策略 20~330 行。

### 2. 主动式压缩请求

给 Agent 一个工具，让它主动说"现在压缩我的历史"。元认知式的记忆管理——Agent 参与管理它自己的上下文预算。Agent 不只是它上下文窗口的被动消费者，它主动决定保留什么、丢弃什么。

### 3. 概率式遗忘（AmortizedForgettingCondenser）

不用硬性窗口截断，而是分配随年龄衰减的存活概率。较老的事件被概率性地丢弃。69 行。优雅降级，而不是悬崖式跌落。

---

## 钩子与彩蛋

**Resolver 基本就是它自己的一个产品。** `openhands/resolver/`（7,039 行）会自动审查 PR、跨 7 个 git 平台修复 issue。完全可以独立抽取出来。

**LiteLLM 是承重墙。** `agent_controller.py` 顶部的 import 块导入了 12 个特定的 LiteLLM 异常类型。要换掉它是一次大重构。（不管好坏，LiteLLM 就是 LLM 界的 jQuery。）

**`microagent` 系统。** 独立模块（416 行），用于轻量级任务专用 Agent，跳过完整的 AgentController。更接近 OpenClaw 里的 "skills"——小而聚焦的能力，不需要拉起整个会话。

**企业级产品层。** `enterprise/` 里有组织管理、可解性预测（用 ML 模型判断一个 issue 是否可解）、Jira/Linear/Slack 集成、用量计费。这就是商业护城河。

**memory monitor VSCode 扩展。** 在 `openhands/runtime/utils/vscode-extensions/memory-monitor/` 里——一个监控 Docker 沙箱内存用量的小扩展。就是那种你在 OOM 干掉 Agent、白白丢了两小时工作之后才会去写的东西。（我也经历过。）

---

## 验证日志

<details>
<summary>核验日志（点击展开）</summary>

| 声称 | 验证方法 | 结果 |
|-------|-------------------|--------|
| 70,860 stars | GitHub API | 已验证 |
| 8,886 forks | GitHub API | 已验证 |
| ~287K Python LOC | 统计 *.py 文件行数 | 已验证 (287,036 行) |
| ~114K TypeScript LOC | 统计 *.ts + *.tsx 文件行数 | 已验证 (113,613 行) |
| ~400K 总 LOC | Python + TypeScript 之和 | 已验证 (400,649 行) |
| 许可证 NOASSERTION | GitHub API `license.spdx_id` | 已验证 |
| 首次提交 2024-03-13 | GitHub API `created_at` | 已验证 |
| GitNexus: 21,157 节点 | `gitnexus analyze` 输出 | 已验证 |
| GitNexus: 66,716 边 | `gitnexus analyze` 输出 | 已验证 |
| GitNexus: 1,102 聚类 | `gitnexus analyze` 输出 | 已验证 |
| AgentController 1,391 行 | `agent_controller.py` 行范围 (111-1391) | 已验证 |
| StuckDetector 487 行 | `stuck.py` 行范围 (27-487) | 已验证 |
| 10 个 condenser 实现 | 列出 `memory/condenser/impl/` 目录 | 已验证 |
| 3 个安全分析器 | `security/grayswan/`、`security/invariant/`、`security/llm/` | 已验证 |
| 6 种 Agent 类型 | `agenthub/` 目录清单 | 已验证 |
| 7 个 git 集成 | `integrations/` 目录清单 (GitHub、GitLab、Bitbucket、Bitbucket DC、Azure DevOps、Forgejo + 协议) | 已验证 |
| V0 废弃横幅存在 | controller、agenthub、security 中的文件头 | 已验证 |
| `critic` 模块共 57 行 | 统计 `critic/base.py` + `critic/finish_critic.py` 行数 | 已验证 |
| Resolver 7,039 行 | 统计 `resolver/` 目录行数 | 已验证 |
| App server 15,218 行 | 统计 `app_server/` 目录行数 | 已验证 |
| CodeActAgent 316 行 | `codeact_agent.py` 行范围 (56-316+) | 已验证 |
| GraySwanAnalyzer 208 行 | `grayswan/analyzer.py` 行范围 (24-208) | 已验证 |
| InvariantAnalyzer 133 行 | `invariant/analyzer.py` 行范围 (22-133) | 已验证 |
| GitNexus 的社区聚类 | 对 Community 节点跑 Cypher 查询 | 已验证 (共 1,102 个；top: Unit 103, App_server 89, Storage 89, Routes 82) |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) -source-level teardowns of how production AI systems actually work。这份拆解是用 GitNexus 做结构分析、再配合人工源码复核来做架构判断产出的。*
