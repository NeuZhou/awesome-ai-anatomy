# 横向深度分析：10 个 AI Agent 架构对比

<a href="CROSS-CUTTING.md">English</a>

> 对 10 个被解剖的 AI 项目在架构模式、上下文管理、工具系统、安全态势与技术选型上的横向对比——所有结论均基于源码级拆解所得的证据。

---

## 目录

- [1. 架构模式](#1-架构模式)
- [2. 上下文管理策略](#2-上下文管理策略)
- [3. 工具系统设计](#3-工具系统设计)
- [4. 安全态势](#4-安全态势)
- [5. 技术选型](#5-技术选型)
- [6. 反模式目录](#6-反模式目录)
- [7. 如果今天从零构建一个 AI Agent](#7-如果今天从零构建一个-ai-agent)

---

## 1. 架构模式

每个 Agent 都需要一个执行循环。这 10 个项目在组织这个循环上的差异，决定了它们的扩展性上限、可调试性与故障模式。

### 核心循环分类法

| 项目 | 循环模式 | 循环位置 | 单个文件最大行数 | 多 Agent | Agent 深度 |
|---------|-------------|---------------|----------------------|-------------|-------------|
| **Claude Code** | While-loop | `query.ts`（1,729 行） | 1,729 | 是（workers，扁平） | 1 |
| **Dify** | 基于图的有向无环图（DAG） | `graphon` 引擎 + `workflow_entry.py` | ~1,800（`dataset_retrieval.py`） | 是（子引擎） | 5（`WORKFLOW_CALL_MAX_DEPTH`） |
| **DeerFlow** | 中间件链（LangGraph） | 14+ 个中间件文件 | 每个中间件约 200 行 | 是（ThreadPool） | 1 |
| **MiroFish** | 流水线（顺序阶段） | `simulation_runner.py`（700+ 行） | 1,400（`report_agent.py`） | 是（OASIS 多 Agent 仿真） | 0（无子 Agent） |
| **Goose** | While-loop | `agent.rs`（900+ 行） | ~2,300（`extension_manager.rs`） | 是（subagent_handler） | 可配置 |
| **Guardrails AI** | Reask 循环 | `runner.py`（457 行） | 1,076（`guard.py`） | 否 | 不适用 |
| **oh-my-claudecode** | 基于阶段的流水线 | 阶段控制器 + 调度队列 | 整个 team/ 共 194K | 是（19 个 agents，文件 IPC） | 1（workers 不可嵌套） |
| **Pi Mono** | While-loop（游戏循环风格） | `agent.ts` + `agent-session.ts` | 1,500+（`agent-session.ts`） | 否 | 0 |
| **Hermes Agent** | While-loop | `run_agent.py`（9,000+ 行） | 9,000+ | 是（delegate 工具） | 1（被工具限制卡死） |
| **Lightpanda** | 事件驱动（CDP 分发） | `Page.zig`（3,660 行） | 3,660 | 不适用（浏览器，非 Agent） | 不适用 |

### 模式分布

| 模式 | 项目 | 数量 |
|---------|----------|-------|
| **While-loop** | Claude Code、Goose、Pi Mono、Hermes Agent | 4 |
| **基于图 / DAG** | Dify | 1 |
| **中间件链** | DeerFlow | 1 |
| **顺序流水线** | MiroFish、oh-my-claudecode | 2 |
| **Reask 循环**（专用于校验） | Guardrails AI | 1 |
| **事件驱动** | Lightpanda | 1 |

### 分析

**While-loop 一枝独秀是有原因的。** Claude Code、Goose、Pi Mono 和 Hermes 都使用简单的 `while(true)` / `loop` 结构。Agent 循环本质上就是顺序的——模型说话 → 工具执行 → 模型再说话。While-loop 天然表达了这一过程。代价是逻辑高度集中：Claude Code 的 `query.ts`（1,729 行）、Hermes 的 `run_agent.py`（9,000+ 行）和 Pi 的 `agent-session.ts`（1,500+ 行）都是由这种模式催生出来的"上帝文件"。

**基于图是企业的选择。** Dify 的 `graphon` 引擎运行带中间件层、子引擎派生和执行限制的 DAG。这是形式上最正确的做法——显式状态、可测试的转换、可组合的层——但它需要的基础设施也最多（7+ 个 Docker 容器）。

**中间件链在可扩展性与复杂度之间取得了最佳性价比。** DeerFlow 的 14 个中间件链让每个关注点彼此隔离、易于测试。新增一个横切功能（循环检测、成本追踪）就是加一个中间件，而不是去改上帝文件。缺点：排序约束是隐式且脆弱的（证据：DeerFlow 的 `ClarificationMiddleware` 必须放最后——按代码注释的说法，这是"走弯路学到的教训"）。

**基于阶段的流水线适合编排。** oh-my-claudecode 的 plan→exec→verify→fix 流水线是为多 Agent 协调量身打造的。阶段控制器从任务状态分布来推断状态，而非显式转换——务实但可预测性较差。

---

## 2. 上下文管理策略

上下文窗口管理是生产级 Agent 系统里最关键的工程挑战。每个项目的处理方式都不同。

### 策略对比

| 项目 | 策略 | 层数 | 触发条件 | 无损步骤 | 有损步骤 | 亮点 |
|---------|----------|--------|---------|----------------|-------------|------------|
| **Claude Code** | 4 层级联 | 4 | 渐进式（最轻的优先） | L1：外科式删除，L2：缓存级隐藏 | L3：结构化归档，L4：整体压缩 | 最复杂；秉持无损先于有损原则 |
| **Dify** | 执行限制 + 层中间件 | 2 | 可配置（步骤/时间） | 不适用（工作流引擎，非对话） | 不适用 | `ExecutionLimitsLayer` 上限为 500 步 / 1200 秒 |
| **DeerFlow** | 摘要中间件 | 1 | 接近上下文上限 | 无 | 整体摘要 | 链中的 `SummarizationMiddleware` |
| **MiroFish** | 无 | 0 | 不适用 | 不适用 | 不适用 | 依赖 OASIS 引擎的内部限制 |
| **Goose** | 自动压缩 + 工具对摘要 | 2 | 阈值（窗口的 80%） | 工具对摘要（后台） | 整体压缩（LLM 摘要） | 并发后台摘要 |
| **Guardrails AI** | 无（无状态校验） | 0 | 不适用 | 不适用 | 不适用 | 不适用——单轮校验 |
| **oh-my-claudecode** | 继承自 Claude Code | 4 | 同 Claude Code | 同 | 同 | 无额外创新 |
| **Pi Mono** | 自动压缩 + 溢出恢复 | 2 | 阈值 + 错误恢复 | 无 | LLM 压缩 | 可通过 `session_before_compact` 由扩展覆写 |
| **Hermes Agent** | 5 步结构化压缩 | 5 | 接近上下文上限 | 第 1 步：修剪工具结果 | 第 2-5 步：头部保护、尾部保留、中间摘要、迭代精化 | 结构化摘要模板（目标/进展/决策/文件/下一步） |
| **Lightpanda** | Arena 生命周期作用域 | 不适用 | 导航事件 | 每页完整重置 arena | 不适用 | 按页释放内存，而非按对话 |

### 上下文管理成熟度排名

| 排名 | 项目 | 复杂度 | 证据 |
|------|---------|----------------|----------|
| 1 | **Claude Code** | 最复杂 | 4 层级联：HISTORY_SNIP、Microcompact、CONTEXT_COLLAPSE、Autocompact。无损先于有损。 |
| 2 | **Hermes Agent** | 非常强 | 带结构化摘要的 5 步流水线。头部/尾部保护 + 迭代精化。 |
| 3 | **Goose** | 非常强 | 主动式 80% 阈值 + 并发工具对摘要。针对溢出错误的恢复路径。 |
| 4 | **Pi Mono** | 中等 | 带溢出恢复的自动压缩。可由扩展覆写——是唯一允许插件自定义压缩的项目。 |
| 5 | **DeerFlow** | 基础 | 单个摘要中间件。无渐进式降级。 |
| 6 | **Dify** | 基础 | 执行限制能防止失控，但没有对话级的上下文管理。 |
| 7 | **oh-my-claudecode** | 基础 | 继承自 Claude Code 但没有新增任何东西。 |
| 8-10 | **MiroFish、Guardrails、Lightpanda** | 不适用 | 与其问题域不相关。 |

### 关键洞察

**"遗忘问题"是不对称的。** Claude Code 的 L3/L4 压缩和 Hermes 的中间摘要存在同一个隐藏缺陷：压缩之后，模型并不知道自己忘了什么。它无法标记"我在这里可能缺少上下文"。这会产生自信的错误答案——比不确定性更糟。Goose 的工具对摘要通过主动摘要（在溢出前）部分解决了这个问题，完整保留最近期的上下文。

**Hermes 的"冻结快照"技巧被低估了。** 通过在会话开始时冻结 MEMORY.md，MEMORY 在整个会话中于系统提示词里保持稳定。这保留了提供商的 prompt 缓存——如果你的提供商按 prompt token 计费，在长会话中这能省下真金白银。没有其他项目这么做。

---

## 3. 工具系统设计

工具的如何定义、注册、发现与执行，在这 10 个项目之间差异巨大。

### 工具架构分类法

| 项目 | 模式 | 工具数量 | 工具定义 | 注册 | 并行执行 | 命名空间 |
|---------|---------|-----------|----------------|-------------|-------------------|-----------|
| **Claude Code** | 函数式组合（`buildTool()`） | 40+ | 在单一对象中同时承载 Schema + 权限 + 执行 + UI 渲染 | 静态（启动时 `buildTool()`） | 是（RWLock：读并行、写独占） | 扁平 |
| **Dify** | 节点工厂（图节点） | 15+ 种节点类型 | 工厂字典中的节点类 + 配置 | 工厂模式（`DifyNodeFactory`） | 通过图引擎（并行分支） | 图作用域 |
| **DeerFlow** | LangGraph 工具 + MCP | 视情况 | LangGraph `StructuredTool` | LangGraph 集成 | 通过 ThreadPool（最多 3） | 中间件作用域 |
| **MiroFish** | ReACT 工具调用 | 5 个内置 | Zep/仿真工具的函数定义 | 硬编码在 ReportAgent 中 | 否 | 扁平 |
| **Goose** | MCP 原生扩展（6 种形态） | 50+（跨扩展） | 通过 MCP 协议的 `ToolDefinition` | 动态（`ExtensionManager`） | 是（已批准的工具并行） | 带前缀（`ext__tool`） |
| **Guardrails AI** | Validator Hub（pip 包） | Hub 生态（N 个包） | `Validator` 基类 + `OnFailAction` | `guardrails.install("hub://...")` | 默认异步 | JSON path |
| **oh-my-claudecode** | 继承 + 团队派发工具 | 40+（Claude Code）+ 团队工具 | 同 Claude Code + 基于文件的 IPC | 插件注入 | 通过 tmux 窗格（进程级并行） | 扁平 |
| **Pi Mono** | 基于扩展（`ToolDefinition`） | 20+ 内置 | Schema + 执行 + TUI `renderCall`/`renderResult` | 动态（`registerTool()`） | 否（轮内串行） | 扁平 |
| **Hermes Agent** | 工具注册表 | 40+ | 函数定义 + 元数据 | 注册表模式 | 通过 delegate 工具（最多 3 个并发） | 扁平 |
| **Lightpanda** | CDP 协议域 | 15 个域 | 带 `processMessage()` 处理器的 Zig struct | Comptime（编译时注册） | 单线程 | 带域前缀 |

### 设计理念对比

| 理念 | 项目 | 优点 | 缺点 |
|------------|----------|------|------|
| **函数式组合**（无类） | Claude Code、Pi Mono | 无继承陷阱、关注点内聚、极易测试 | 大规模时有样板代码（100+ 工具） |
| **基于类的继承** | Guardrails AI（`Validator` 基类） | 共享校验流水线、一致接口 | 脆弱的基类问题、更难测试 |
| **插件/扩展（MCP）** | Goose、DeerFlow | 扩展性最大化、兼容生态、进程隔离 | 每次调用有延迟、MCP 协议开销 |
| **节点/图** | Dify | 可视化组合、分支并行 | 沉重的工厂模式、复杂的接线 |
| **硬编码** | MiroFish | 简单、无抽象开销 | 零扩展性 |

### 值得注意的创新

- **Claude Code 的 RWLock 工具调度**：只读工具在流式期间并行执行。写工具获得独占锁。将简单 RWLock 模式用于工具派发——鲜有其他项目这样做。
- **Goose 的 6 种扩展形态**：Platform（带 Agent 上下文的进程内）、Builtin（通过 DuplexStream 的进程内 MCP）、Stdio（子进程）、StreamableHTTP（远程）、Frontend（桌面专用）、InlinePython。单一 `McpClientTrait` 接口统一了全部。
- **Pi Mono 的 TUI 集成工具**：每个工具都有 `renderCall()` 和 `renderResult()` 方法来生成 TUI 组件。工具拥有自己的可视化呈现——工具执行与工具展示并不分离。
- **Guardrails AI 的 `OnFailAction` 枚举**：处理校验失败的 8 种策略——`reask`、`fix`、`filter`、`refrain`、`noop`、`exception`、`fix_reask`、`custom`。覆盖全面的错误处理分类体系。
- **Goose 的环境变量黑名单**：为扩展屏蔽 31 个已知危险的系统环境变量（LD_PRELOAD、DYLD_INSERT_LIBRARIES、APPINIT_DLLS 等）——防止通过扩展配置进行 DLL 注入和库预加载。

---

## 4. 安全态势

安全态势差异悬殊。有的项目把安全当作核心关切；有的则把它当作事后补丁。

### 安全评估矩阵

| 维度 | Claude Code | Dify | DeerFlow | MiroFish | Goose | Guardrails AI | OMC | Pi Mono | Hermes | Lightpanda |
|-----------|------------|------|----------|----------|-------|--------------|-----|---------|--------|------------|
| **输入校验** | 有（工具白名单） | 有（SSRF 代理） | 无 | 无 | 彻底（5 个检查器） | 彻底（Schema 校验） | 基础（继承） | 基础（hooks） | 有（内存扫描） | 有（CDP 校验） |
| **沙箱 / 隔离** | 强（macOS 上的 seatbelt） | 强（Docker + Go 沙箱） | 基础（Docker 可选） | 无 | 有（进程隔离） | 基础（库模式） | 有（继承的沙箱） | 强（基于 arena） | 有（Docker） | 强（arena 内存） |
| **认证 / RBAC** | 有（权限模型） | 彻底（多租户工作区） | 无 | 无 | 基础（权限检查器） | 有（API 级） | 基础（继承） | 基础 | 基础 | 不适用 |
| **提示词注入防御** | 基础（无专项扫描） | 基础（无专项扫描） | 无 | 无 | 彻底（AdversaryInspector） | 基础 | 基础 | 基础 | 有（内存威胁检测） | 不适用 |
| **数据外泄防护** | 有（工具作用域） | 彻底（SSRF 代理 + 沙箱） | 无 | 无 | 彻底（EgressInspector） | 基础 | 基础 | 基础 | 有 | 不适用 |
| **工具执行安全** | 彻底（每工具权限 + RWLock） | 有（沙箱 + 插件校验） | 基础（仅警示） | 无 | 彻底（5 检查器流水线） | 有（reask 预算上限） | 有（继承） | 基础 | 有（子 Agent 限制） | 不适用 |
| **内存/状态保护** | 基础（无法审计的压缩） | 有（数据库后端） | 无 | 无 | 基础 | 不适用 | 基础 | 基础 | 有（威胁扫描） | 彻底（arena 生命周期） |
| **总体** | **防御扎实，但存在注入扫描缺口** | **基础设施级隔离扎实** | **无安全层；仅给警示** | **未发现任何安全措施** | **最彻底的纵深防御** | **聚焦输出校验，而非 Agent 安全** | **依赖 Claude Code 宿主** | **独立安全能力极弱** | **选择性防护（聚焦内存）** | **内存安全强，无进程隔离** |

### 详细证据

| 项目 | 关键安全特性 | 关键安全缺口 |
|---------|----------------------|-------------------|
| **Claude Code** | macOS 下 bash 用 `sandbox-exec`、工具白名单、权限系统 | 无提示词注入扫描；上下文压缩无法审计 |
| **Dify** | SSRF 代理（Squid）、插件守护进程隔离、代码沙箱（Go）、插件签名校验 | 第三方插件存在签名绕过 |
| **DeerFlow** | 仅有"警示声明" | 无认证、无 RBAC、无限流。部署在公网 IP = 任何人都能在你的沙箱里执行代码 |
| **MiroFish** | 未发现 | 无输入校验、仿真无沙箱，一切交给 OASIS |
| **Goose** | 5 检查器流水线（Security + Egress + Adversary + Permission + Repetition）、环境变量黑名单（31 个键） | AdversaryInspector 的 LLM 复核增加延迟 |
| **Guardrails AI** | 流式校验、DFS Schema 遍历、reask 预算上限 | Hub 校验器从 git 安装——依赖供应链风险 |
| **oh-my-claudecode** | 继承 Claude Code 的沙箱、基于 mkdir 的锁（原子） | 插件依赖 Claude Code 内部实现——边界脆弱 |
| **Pi Mono** | 用于拦截的扩展事件 hooks | "隐形模式"冒充 Claude Code——可能违反 ToS |
| **Hermes Agent** | 内存威胁扫描、技能安全护栏、delegate 工具限制 | 9K 行上帝文件难以审计；无成本预算 |
| **Lightpanda** | 基于 arena 的内存（作用域内无悬垂引用）、`--obey-robots` | AGPL 限制商业使用；Web API 缺口可能导致静默失败 |

### 安全标杆：Goose

Goose 的 5 检查器流水线是这个群体中的金标准。每个检查器实现 `ToolInspector` trait，并产出 `Allow`、`RequireApproval` 或 `Deny`。`AdversaryInspector` 甚至可以在执行前调用 LLM 复核可疑的工具调用。31 键环境变量黑名单防止了通过扩展配置进行 DLL 注入、库预加载和运行时劫持。没有任何其他项目能接近这种纵深防御水平。

### 安全垫底：DeerFlow

DeerFlow 在 API 层没有认证、没有 RBAC、没有速率限制。其安全声明字面上写着"不当部署可能引入安全风险"。作为企业内网后的字节跳动内部工具，这可以接受。但对于开源用户把它跑在 VPS 上——这就是一根上膛的火枪。

---

## 5. 技术选型

### 语言与框架对比

| 项目 | 主语言 | 次语言 | 框架 | 运行时 | 行数（约） | 许可证 |
|---------|-----------------|-------------------|-----------|---------|---------------|---------|
| **Claude Code** | TypeScript | — | Bun、React/Ink、Zod v4 | Bun | ~510K | 专有 |
| **Dify** | Python | TypeScript | Flask/Gunicorn、Celery、Next.js、ReactFlow | CPython | ~1,283K | 修改版 Apache 2.0 |
| **DeerFlow** | Python | TypeScript | LangGraph、FastAPI、Next.js | CPython | ~180K | MIT |
| **MiroFish** | Python | Vue.js (JS) | Flask、OASIS (camel-ai)、Zep Cloud | CPython | ~39K | AGPL-3.0 |
| **Goose** | Rust | TypeScript | Tokio、Axum、Electron | 原生 | ~200K | Apache-2.0 |
| **Guardrails AI** | Python | — | Pydantic v2、LiteLLM、OpenTelemetry | CPython | ~18K | Apache-2.0 |
| **oh-my-claudecode** | TypeScript | — | Claude Code 插件 API | Bun（经由 CC） | ~194K | MIT |
| **Pi Mono** | TypeScript | — | Node.js（纯）、Lit（web components） | Node.js | ~147K | MIT |
| **Hermes Agent** | Python | — | 自研（无框架） | CPython | ~260K | MIT |
| **Lightpanda** | Zig | Rust (FFI) | V8、html5ever、libcurl、BoringSSL | 原生（Zig） | ~91K | AGPL-3.0 |

### 语言分布

| 语言 | 项目 | 占比 |
|----------|----------|------------|
| **Python** | Dify、DeerFlow、MiroFish、Guardrails AI、Hermes Agent | 50% |
| **TypeScript** | Claude Code、oh-my-claudecode、Pi Mono | 30% |
| **Rust** | Goose | 10% |
| **Zig** | Lightpanda | 10% |

### 部署复杂度

| 项目 | 最少容器数 | 环境变量 | 搭建难度 | 目标用户 |
|---------|---------------|----------|-----------------|-------------|
| **Dify** | 7+（API、Worker、Beat、Web、Redis、PG、Nginx、Sandbox、Plugin Daemon） | 400+ | 高 | 企业团队 |
| **DeerFlow** | 2（LangGraph Server、Gateway API） | ~50 | 中 | 开发者 |
| **MiroFish** | 1（Flask）+ 外部 API（Zep、OASIS） | ~20 | 中 | 研究者 |
| **Goose** | 1 个二进制 | ~10 | 低 | 个人开发者 |
| **Claude Code** | 1 个二进制（Bun） | ~5 | 低 | 个人开发者 |
| **Guardrails AI** | 0（pip install） | ~3 | 低 | 任何 Python 开发者 |
| **oh-my-claudecode** | 0（装插件） | ~5 | 低 | Claude Code 用户 |
| **Pi Mono** | 1 个二进制（npx） | ~5 | 低 | 个人开发者 |
| **Hermes Agent** | 1 个进程 | ~10 | 低 | 个人开发者 |
| **Lightpanda** | 1 个二进制 | ~3 | 低 | 自动化工程师 |

### 供应商锁定

| 项目 | 供应商锁定 | 证据 |
|---------|-----------------|----------|
| **Claude Code** | **仅限 Anthropic** | 硬依赖 Claude API；无供应商抽象 |
| **Dify** | **无** | 面向供应商的插件市场；30+ 向量数据库 |
| **DeerFlow** | **部分** | LangGraph 支持多模型，但基于配置 |
| **MiroFish** | **部分** | 需要 OpenAI 兼容 API；依赖 Zep Cloud |
| **Goose** | **无** | 30+ 供应商；用声明式 JSON 即可接入新的 OpenAI 兼容供应商 |
| **Guardrails AI** | **无** | 通过 LiteLLM 调用模型；任何供应商 |
| **oh-my-claudecode** | **部分** | 主：Anthropic；次：Codex、Gemini |
| **Pi Mono** | **无** | 10+ 种原生供应商实现；懒加载 |
| **Hermes Agent** | **无** | 通过配置支持多供应商 |
| **Lightpanda** | 不适用 | 是浏览器，不依赖 LLM |

---

## 6. 反模式目录

在这 10 个项目中反复出现的、代表本可避免的工程失误的模式。

### 反模式 1：上帝文件

| 项目 | 文件 | 行数 | 里面装了什么 |
|---------|------|-----------|-----------------|
| **Hermes Agent** | `run_agent.py` | 9,000+ | Agent 循环、工具派发、上下文管理、供应商调用、错误处理、cron、内存——应有尽有 |
| **Claude Code** | `query.ts` | 1,729 | 输入处理、API 调用、流式解析、工具派发、错误恢复、上下文管理 |
| **Lightpanda** | `Page.zig` | 3,660 | 导航、脚本执行、DOM 事件、帧管理、请求协调 |
| **MiroFish** | `report_agent.py` | 1,400+ | 日志类、数据类、提示词常量、ReACT 循环、报告管理 |
| **Pi Mono** | `agent-session.ts` | 1,500+ | 模型管理、压缩、重试、bash 执行、扩展生命周期、会话持久化 |
| **Guardrails AI** | `guard.py` | 1,076 | Schema 容器、校验器注册表、LLM 调用器、API 客户端、历史存储、遥测管理器、序列化器 |

**影响：** 合并冲突、隐式状态耦合、无法测试的横切关注点、新人上手噩梦。

**反证：** DeerFlow 的中间件链——14+ 个文件，每个约 200 行，一个文件只负责一个关注点。干净、可测试、可组合。

### 反模式 2：没有成本预算

| 项目 | 有成本追踪 | 有成本上限 | 风险 |
|---------|-------------------|-----------------|------|
| **DeerFlow** | 是（TokenUsageMiddleware） | 否 | Agent 可以无上限地跑上几个小时 |
| **Hermes Agent** | 部分（内存追踪） | 否 | Modal/Daytona 集成没有"到 $X 就停"= 云端账单惊吓 |
| **MiroFish** | 否 | 否 | 每轮每个 agent = 1 次 LLM 调用 × N 个 agents × M 轮 |
| **oh-my-claudecode** | 否 | 否 | 19 个 agents × 3 个模型档位 = 成本倍增器 |
| **Goose** | 是（按流 ProviderUsage） | 否 | 最多 1000 轮但没有美元上限 |

**只有 Dify 设置了执行限制**（500 步、1200 秒），且是在基础设施层面。其他每一个项目都指望模型自我终止——而这恰恰正是模型最不擅长的事。

### 反模式 3：借用核心，毫无所有权

| 项目 | 借用了什么 | 从谁那里借的 | 风险 |
|---------|----------------|-----------|------|
| **MiroFish** | OASIS 仿真引擎 | camel-ai | 核心能力依赖外部库；因为 OASIS 不处理编码，Windows 兼容需要 `builtins.open` monkey-patch |
| **DeerFlow** | LangGraph 状态机 | LangChain | 调试 Agent 循环需要理解 LangGraph 内部机制 |
| **oh-my-claudecode** | 整个宿主（Claude Code） | Anthropic | Anthropic 只要我们一次发行版就能全盘崩溃 |
| **Dify** | graphon 引擎 | 从 Dify 抽取的 PyPI 包 | 稍好——他们抽取了自己的引擎，但仍然紧耦合 |

**模式：** 当你的核心循环依赖外部框架时，你会继承它们的 bug、它们的 API 变动和它们的架构决策。Claude Code、Goose、Pi Mono 和 Hermes 都拥有自己的核心循环——是好是坏，至少是自己的。

### 反模式 4："安全就是 README 里的一段声明"

| 项目 | 安全实现 | 他们怎么说 |
|---------|----------------------|---------------|
| **DeerFlow** | 无认证、无 RBAC、无限流 | "不当部署可能引入安全风险" |
| **MiroFish** | 无 | 文档里没有安全章节 |
| **Pi Mono** | 隐形模式冒充 Claude Code | 无安全文档 |

**与 Goose 对比：** 5 检查器流水线、环境变量黑名单、基于 LLM 的对抗审查。安全是架构，不是文档。

### 反模式 5：隐式排序依赖

**DeerFlow 的中间件链**有三个以代码注释形式记录的排序约束：
1. ThreadDataMiddleware 必须在前
2. SummarizationMiddleware 必须在 MemoryMiddleware 之前
3. ClarificationMiddleware 必须放最后

这些约束以注释形式存在，而不是由代码强制执行的规则。在 14+ 个中间件的情况下，插错一个位置就会让系统静默崩溃。一个感知依赖的注册系统（拓扑排序）本可以防止这一类 bug。

### 反模式 6：把内存存成扁平文件

| 项目 | 内存格式 | 并发安全 | 结构化检索 |
|---------|--------------|-------------------|-------------------|
| **Claude Code** | `CLAUDE.md`（扁平规则） | 仅手动 | 否 |
| **Hermes Agent** | `MEMORY.md` + `USER.md` | 无文件锁 | 会话用 FTS5（独立系统） |
| **DeerFlow** | JSON 文件（结构化） | 无文件锁；基于 mtime 的缓存 | 逐事实置信度分数 |
| **MiroFish** | 不适用 | 不适用 | 不适用 |

**DeerFlow 的 Schema 最好**（带置信度分数的层级结构），但实现最差（无文件锁、基于 mtime 的失效）。两个并发线程同时更新 memory.json 就会损坏它。**Hermes 的召回最强**（对完整会话记录的 FTS5 + LLM 摘要），但内存写入仍落到扁平文件。

### 反模式 7：无限制地派生子 Agent

| 项目 | 最大并发数 | 深度上限 | 子 Agent 能写内存吗？ | 子 Agent 能派生子 Agent 吗？ |
|---------|---------------|-------------|---------------------------|----------------------------|
| **Claude Code** | 可配置 | 1（扁平） | 不适用 | 否 |
| **DeerFlow** | 3（ThreadPool） | 1 | 是（共享线程状态） | 否 |
| **Hermes Agent** | 3 | 1（被工具限制卡死） | 否（被阻止） | 否（被阻止） |
| **oh-my-claudecode** | 按团队可配置 | 1（workers） | 通过文件 IPC | 否 |
| **Goose** | 可配置 | 可配置 | 未记录 | 未记录 |
| **Dify** | 通过图引擎 | 5（`WORKFLOW_CALL_MAX_DEPTH`） | 通过子变量池 | 是（子引擎） |

**除了 Dify（深度 5）和 Goose（可配置）之外，每个项目都把深度限制在 1。** 这意味着递归式任务分解——"重构所有错误处理" → 按模块的 workers → 按文件的子 workers——在 10 个项目里有 8 个无法实现。这对复杂任务来说是一座实实在在的天花板。

---

## 7. 如果今天从零构建一个 AI Agent

基于这 10 次拆解的证据，以下是要做的和要避免的。

### 要做

| 建议 | 证据 | 向谁偷师 |
|----------------|----------|------------|
| **使用中间件/流水线架构** | DeerFlow 的 14 个中间件让每个关注点彼此隔离、可测试。每个横切特性（日志、成本追踪、安全）都可组合。 | **DeerFlow** |
| **实现多层上下文级联** | Claude Code 的无损先于有损原则防止了过早的信息丢失。从廉价操作（修剪）开始，再升级到昂贵操作（LLM 摘要）。 | **Claude Code** |
| **从第一天就构建循环检测** | DeerFlow 基于哈希的检测（3 次警告、5 次终止、与顺序无关）能防止凌晨 3 点的 $200 API 账单。实现只需一个下午。 | **DeerFlow** |
| **加一个工具检查流水线** | Goose 的 5 检查器链（Security → Egress → Adversary → Permission → Repetition）是纵深防御。至少加一个权限检查器和一个重复检测器。 | **Goose** |
| **使用函数式工具组合** | Claude Code 的 `buildTool()` 和 Pi Mono 的 `ToolDefinition` 把 Schema、权限、执行和 UI 渲染放在一起。无继承、极易测试。 | **Claude Code、Pi Mono** |
| **支持 MCP 以获得扩展性** | Goose 的 6 形态扩展系统证明 MCP 能用单一接口统一进程内、子进程和远程工具。 | **Goose** |
| **冻结内存快照以节省 prompt 缓存** | Hermes 的冻结快照技巧让 MEMORY.md 在会话期间于系统提示词中保持稳定，从而保留提供商的 prompt 缓存。 | **Hermes Agent** |
| **存下完整会话记录** | Hermes 对完整会话历史的 FTS5 检索填补了精选内存遗漏的空白。精选内存和原始会话记录两者都要。 | **Hermes Agent** |
| **加带置信度分数、结构化的内存** | DeerFlow 带逐事实置信度分数的层级内存 Schema 支持衰减和基于优先级的召回。 | **DeerFlow** |
| **使用声明式供应商配置** | Goose 每供应商一个 JSON 文件的模式让你无需写代码就能接入 OpenAI 兼容供应商。10 行 JSON 文件 vs. 300 行适配器类。 | **Goose** |
| **为扩展屏蔽危险的系统环境变量** | Goose 的 31 键黑名单防止了 DLL 注入和库预加载。简单、有效，而且没有别人做。 | **Goose** |

### 要避免

| 反模式 | 证据 | 最恶劣的犯案者 |
|--------------|----------|---------------|
| **别把所有东西塞进一个文件** | Hermes 的 9,000 行 `run_agent.py` 不可测试、不可审查，而且每个 PR 都冲突。 | **Hermes Agent** |
| **别跳过成本预算** | DeerFlow、Hermes、MiroFish 和 OMC 都追踪 token，但没有一个设消费上限。第一个 $300 的失控会话就足以驱动你修复。 | **全部** |
| **别借用你的核心循环** | MiroFish 依赖 OASIS、DeerFlow 依赖 LangGraph、OMC 依赖 Claude Code 内部实现。上游一崩，你也崩。 | **oh-my-claudecode**（离不能运行只差一次 Anthropic 发行版） |
| **别依赖"警示式"安全** | DeerFlow 的安全模型就是 README 里的一段话。无认证、无 RBAC，部署在公网 IP 上任何人都能执行代码。 | **DeerFlow** |
| **别用扁平文件做并发内存** | DeerFlow 基于 mtime 的 JSON 缓存失效在并发写入下会损坏。用 SQLite 或适当的文件锁。 | **DeerFlow** |
| **别硬编码中间件排序** | DeerFlow 的"ClarificationMiddleware 必须放最后"只是一个代码注释，不是被强制执行的约束。用拓扑排序或显式依赖声明。 | **DeerFlow** |
| **别冒充其他产品** | Pi Mono 的"隐形模式"模仿 Claude Code 的工具名以获得更优的 API 待遇。离被限流或被标记 key，只差 Anthropic 的一次检测更新。 | **Pi Mono** |
| **别阻止子 Agent 使用有用的工具** | Hermes 因为"子 Agent 应一步步推理"而封锁了子 Agent 的 `execute_code`。这让子 Agent 沦为昂贵的 grep 包装器。要信任架构（沙箱化），而非禁止。 | **Hermes Agent** |

### 一个新 Agent 的推荐技术栈（2026）

| 层 | 推荐 | 为什么 |
|-------|---------------|-----|
| **语言** | TypeScript 或 Rust | TS 适合快速上市（10 个项目有 5 个用它）；Rust 适合性能关键的 Agent（Goose 证明可行） |
| **Agent 循环** | 带薄编排壳的中间件链 | DeerFlow 的模式，但排序是被强制执行的（依赖图，而非注释） |
| **上下文管理** | 3 层级联：修剪 → 中间摘要 → 最后的整体压缩 | Claude Code 的 L1-L4 简化版。始终保护头部（系统提示词）和尾部（近期上下文）。 |
| **工具系统** | 函数式组合 + 用 MCP 做扩展 | 内置工具用 `buildTool()`，第三方用 MCP。有 CLI 就用 Pi Mono 的 TUI 集成。 |
| **安全** | 检查器流水线 + 环境变量黑名单 + 权限系统 | 以 Goose 的 5 检查器链为模板。再加上成本预算（Dify 的 `ExecutionLimitsLayer`）。 |
| **内存** | SQLite（结构化）+ 扁平文件缓存 + FTS5 检索 | Hermes 的 FTS5 负责召回，DeerFlow 的 Schema 负责结构，Hermes 的冻结快照负责缓存省钱。 |
| **供应商抽象** | 声明式 JSON 配置 + 懒加载 | Goose 的每供应商 JSON + Pi Mono 的懒导入模式。未用的供应商零成本。 |
| **子 Agent** | 深度 2 + 按深度设置工具限制 | 允许深度 > 1（不像除 Dify 外的所有人），但按深度层级限制危险工具。 |
| **循环检测** | 基于哈希、与顺序无关、警告 → 终止的升级 | DeerFlow 的实现，可直接移植。 |
| **部署** | 单个二进制，可选 Docker 做隔离 | 避开 Dify 的 7+ 容器庞杂。Goose 证明你能把强大的 Agent 打包成单个二进制发布。 |

### 每个 Agent 架构都必须回答的三个问题

1. **上下文溢出时会发生什么？**（Claude Code 回答得最好：4 层级联，无损先于有损）
2. **工具调用危险时会发生什么？**（Goose 回答得最好：带 LLM 对抗审查的 5 检查器流水线）
3. **Agent 陷入循环时会发生什么？**（DeerFlow 回答得最好：与顺序无关的哈希，3 次警告、5 次终止）

如果你的架构对这三个问题没有清晰的答案，那你做的只是 demo，不是产品。

---

*由 [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) 中的源码级拆解生成。所有论断均引用具体文件、行数与代码模式，且已对照真实源码验证。*
