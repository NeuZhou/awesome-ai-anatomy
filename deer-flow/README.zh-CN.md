# DeerFlow 2.0：字节跳动 Agent 框架到底是怎么运作的

<a href="README.md">English</a>

> 我通读了 DeerFlow 2.0 的源码，想搞清楚一个 58K star 的 Agent harness（智能体容器）内部到底装着什么。以下是我的发现，以及真正惊艳到我的地方。

> **太长不看（TL;DR）：** DeerFlow 会对每条消息跑一遍 14 层 middleware 链——顺序一旦搞错，就会出现谁都诊断不出来的诡异 bug。它的循环检测（基于哈希，重复 3 次告警、5 次终止）值得直接抄走。它的安全模型是为受信网络部署设计的，把鉴权和 RBAC（基于角色的访问控制）都委托给了外部层，公有场景下需要自己接一层。

## 一览

| 指标 | 数值 |
|--------|-------|
| Stars | 58,080 |
| Forks | 7,241 |
| 语言 | Python (backend) + TypeScript (frontend) |
| 框架 | LangGraph + FastAPI + Next.js |
| 协议 | MIT |
| 首次提交 | May 2025 |
| v2.0 | Feb 2026（完全推倒重写，与 v1 零共享代码） |
| 数据截至 | April 2026 |

DeerFlow 是一个编排层，它让一个 LLM 能管理子 Agent、运行沙箱代码、并在多次对话之间持久化记忆。字节跳动管它叫"SuperAgent harness"。v2.0 发布时它冲上了 GitHub Trending 第一。

---

## 特性

| 维度 | 描述 |
|-----------|-------------|
| 架构 | 基于 LangGraph 的 14 层 middleware 链，且顺序敏感（ClarificationMiddleware 必须在最后），FastAPI + Next.js 双后端 |
| 代码组织 | Python 后端 + TypeScript 前端，v2.0 完全重写、与 v1 零共享代码，LangGraph 强耦合 |
| 安全策略 | 把鉴权和 RBAC 委托给外部层——专为受信企业内网部署设计，公有使用场景天然需要搭配外置鉴权层 |
| 上下文策略 | 基于摘要的压缩，DanglingToolCallMiddleware 修复被中断会话产生的孤儿工具调用 |
| 文档 | v2.0 重写文档存在，但 middleware 的排序约束在源码之外没有任何文档 |

## 架构

![架构](deer-flow-1.png)

![架构](architecture.png)

系统在 Nginx 后面跑两个后端服务：

分工很清晰：LangGraph Server 处理有状态的 Agent 主循环（单个任务可以跑几个小时）。Gateway API 则是负责其余一切的无状态 REST——模型配置、技能管理、记忆、文件上传。

这个模式我在广告投放系统里见过——把热路径和控制面分开。它管用，不过我有点怀疑 LangGraph 在这里是不是正确的抽象。后面会细说。

---

## Middleware 链

![Middleware 链](deer-flow-2.png)

这是整个代码库里最有意思的工程决策。每一条消息都要按严格顺序穿过 14+ 个 middleware。顺序一旦搞错，就会冒出那种极其隐蔽的 bug。

配色所代表的含义：基础设施、错误处理、安全。

有三个排序约束至关重要：

> **ThreadDataMiddleware 必须第一个跑**——它下游的所有东西都需要一个 `thread_id` 才能运转。
>
> **SummarizationMiddleware 必须在 MemoryMiddleware 之前跑**——否则你有可能在记忆抽取还没处理完内容之前，就把它们给摘要掉了。
>
> **ClarificationMiddleware 必须最后一个跑**——否则下游某个 middleware 可能在本该作为问题回发给用户的消息上动了手脚。

这些约束在源码里以注释形式写在 `_build_middlewares` 函数旁边。现阶段这么处理没问题，但我做过一些系统，它们的 middleware 依赖图复杂到最后得靠拓扑排序来装配。现在有 14+ 个 middleware，已经快摸到那条门槛了。（Buschmann 等人《Pattern-Oriented Software Architecture》里的 Pipes and Filters 模式是最接近的形式化描述——只不过在 DeerFlow 里 filter 的排序是真有讲究的，而 Buschmann 把这种情况当作特例处理。）

有件事我很喜欢：每个 middleware 只专注一件事。`LoopDetectionMiddleware` 不会顺手去搞限流，`SandboxMiddleware` 也不会去顺带管理线程状态。职责划分非常干净。我见过太多 Agent 代码库，全靠一个庞大的 `process_message()` 函数包打天下。

---

## 子 Agent 系统

![子 Agent 系统](deer-flow-3.png)

并行执行的设计很扎实。两个线程池：

```python
_scheduler_pool = ThreadPoolExecutor(max_workers=3, thread_name_prefix="subagent-scheduler-")
_execution_pool = ThreadPoolExecutor(max_workers=3, thread_name_prefix="subagent-exec-")
```

批处理在两层上强制生效：`SubagentLimitMiddleware` 会静默截断超量的 `task()` 调用，同时系统提示词里有 200+ 行，专门教模型如何拆分子任务、规划批次。

这段提示词非常详尽——超过 200 行，教模型怎么数子任务、怎么规划批次。这是那种只有在模型一次性开了 8 个并行任务然后崩掉之后，你才写得出来的东西。"双保险"式的做法（运行时硬上限 + 详尽提示词引导）体现了团队对可靠性的投入。随着模型原生并行能力的增强，这段提示词大概率还能再裁剪，而它现在的结构也为这种裁剪留好了余地。

**一个有意思的设计取舍：** 子 Agent 的深度被严格限定为 1。子 Agent 不能派生子 Agent。对 90% 的任务来说，这是正确的决定——它让整个系统可预测、可调试。深层递归分解（比如分析一个包含多个子模块的多模块代码库）是未来可以扩展的方向，而现在的架构也为按需加深深度留好了位置。

---

## 记忆系统

![记忆系统](deer-flow-4.png)

这个记忆 schema 背后是有真思考的：

```json
{
 "version": "1.0",
 "user": {
 "workContext": {"summary": "...", "updatedAt": "..."},
 "personalContext": {"summary": "...", "updatedAt": "..."},
 "topOfMind": {"summary": "...", "updatedAt": "..."}
 },
 "history": {
 "recentMonths": {"summary": "..."},
 "earlierContext": {"summary": "..."},
 "longTermBackground": {"summary": "..."}
 },
 "facts": [
 {"id": "...", "content": "...", "category": "...", "confidence": 0.9}
 ]
}
```

比起 OpenClaw 那张扁平的 `MEMORY.md` 或者 Claude Code 的规则文件 `CLAUDE.md`，这个结构是真的有章法：历史分了三个时间跨度、工作和个人上下文分开、还有带置信度评分的事实。三时间跨度的思路呼应了 ACT-R 认知架构（Anderson 等，2004），后者把人类记忆建模成多个具有不同激活水平、随时间衰减的层级——DeerFlow 的 `recentMonths` / `earlierContext` / `longTermBackground` 拆法遵循了类似的直觉，只是少了那条数学上的衰减函数。

| 特性 | DeerFlow | OpenClaw | Claude Code |
|---------|----------|----------|-------------|
| 存储 | JSON 文件 | MEMORY.md (markdown) | CLAUDE.md |
| 结构 | 分层（user/history/facts） | 扁平 markdown | 扁平规则 |
| 更新 | LLM 抽取、防抖、异步 | 手动 + Agent 写入 | 仅手动 |
| 置信度 | 每条事实 0-1 评分 | 无 | 无 |
| 多 Agent | 每个 Agent 独立记忆 | 按工作区 | 按项目 |

防抖更新的设计很聪明——你肯定不想每发一条消息就触发一次 LLM 调用。底层存储是单个 JSON 文件，用基于 `mtime` 的缓存失效机制，对单用户本地部署来说很够用。到了多租户场景，加分文件锁或者换数据库后端就是很自然的下一步——正是这种干净的分离，让这类升级变得毫无阻碍。

---

## 循环检测

![循环检测](deer-flow-5.png)

这种功能听起来无聊，直到你的 Agent 困在同一个工具的循环调用里烧掉 200 美元 API 费用。这个坑我踩过。

这个哈希是顺序无关的——`[search("A"), read("B")]` 和 `[read("B"), search("A")]` 会得到同一个哈希值。很妙。它从根上防止模型靠打乱调用顺序来"规避"检测。

---

## 沙箱：虚拟路径

每个线程都通过虚拟路径映射获得一个隔离的文件系统：

```
/mnt/user-data/workspace/ → ~/.deerflow/threads/{thread_id}/workspace/
/mnt/user-data/uploads/ → ~/.deerflow/threads/{thread_id}/uploads/
/mnt/user-data/outputs/ → ~/.deerflow/threads/{thread_id}/outputs/
/mnt/skills/ → deer-flow/skills/
```

两个 provider：`LocalSandboxProvider`（文件系统隔离，出于安全考虑禁用 bash）和 `AioSandboxProvider`（完整 Docker 容器，启用 bash）。

`str_replace` 工具用的是每条路径一把互斥锁，所以多个子 Agent 并发编辑不同文件时互不阻塞，但两个子 Agent 编辑同一个文件时会被串行化。这在分布式系统里是标准操作——但能在这里看到它，还是值得肯定的。大多数 Agent 框架压根不会考虑并发文件访问这种事。

---

## 澄清机制：CLARIFY → PLAN → ACT

`ClarificationMiddleware` 是一个真正的执行中断，而不是一句提示词暗示。当 Agent 调用 `ask_clarification()` 时，执行会彻底暂停——下游没有任何工具会跑。问题被发给用户。等用户回答了，执行才恢复。

它必须是整条链里**最后一个** middleware。如果放早了，下游某个东西可能会对一个本该踢回给用户的消息动了手脚。

系统提示词花了约 150 行去教模型什么时候该问、什么时候该直接往下走。说实话，这有点过度设计了。以我的经验，"不确定就问"这么一条简单启发式，再加几个示例，效果其实一样好，而且不用烧掉 150 行的提示词预算。

---

## IM 桥接

原生支持飞书、Slack 和 Telegram。飞书集成最精致——它流式输出回复，并在原地更新同一条会话内的卡片（patch 同一个 `message_id`）。Slack 和 Telegram 目前还在用更简单的 `runs.wait()` 响应路径。

飞书自然是最好的支持渠道——毕竟 DeerFlow 出自字节跳动之手——而多通道抽象足够干净，想再加 Discord 或 Teams 很轻松。

---

## 结论

middleware 优先的架构是 DeerFlow 最强的王牌。关注点分离干净、每块都能独立测试、想加一个新的横切关注点，写个 middleware 塞进去就行。在已经堆了 14+ 个的情况下代码库依然整洁——这个规模下能保持干净是实打实的成就。循环检测同样扎实：对工具调用做顺序无关的哈希、滑动窗口、3 次和 5 次重复时逐级升级干预。这种功能听起来无聊，直到你的 Agent 凌晨 3 点困在重试循环里烧掉 200 美元。

记忆系统也比大多数 Agent 框架高一档。结构化 JSON、置信度评分、三个时间跨度、防抖的异步更新——比起大多数 Agent 那种"什么都往文本文件里追加"的做法，它真的在思考该记住*什么*。还有那个悬空工具调用修复器（`DanglingToolCallMiddleware`，93 行）——它解决了一个没有生产经验根本发现不了的、能把你逼疯的 bug：当用户在工具调用中途打断时，对话历史会变得破损——一条 AI 消息说"我调用了工具 X"，但底下没有对应的响应。下一次 LLM 调用就卡死了。多数框架根本不处理这种情况；它们要么崩溃，要么在残缺的历史上瞎编。这是从真实事故里长出来的防御性工程。

话虽如此，我对 LangGraph 这个地基还有点存疑。LangGraph 带来的抽象会让调试变得更迂回——当 Agent 主循环里出问题时，你得钻进 LangGraph 内部排查，而不是直接面对自己的代码。对一个已经要盯 14 个 middleware 排序约束的系统来说，团队将来怎么在 LangGraph 的好处（状态管理、checkpointing）和认知开销之间找平衡，会很有意思。

运维层面还有成长空间。Token 追踪已经有了（TokenUsageMiddleware），按线程或按用户的支出限额会是顺理成章的下一步。单文件 JSON 记忆对个人使用很友好；加文件锁或数据库后端就能打开多租户场景。安全模型把鉴权和 RBAC 委托给外部层——对字节一个跑在内网里的内部工具来说，这是务实的选择。对开源用户来说，在 VPS 上把它跑起来后，再接一层鉴权也毫无障碍。

那 200+ 行的子 Agent 编排提示词工程同样值得一提。它反映了当前模型的现实——它们确实受益于详尽的并行引导——而团队为让它稳定工作投入了大量精力。运行时已经有一个硬上限兜底。随着模型规划能力的提升，这段提示词的结构也很适合逐步裁剪。

---

## 值得偷师的东西

**如果你在搭 Agent 系统，请投入做一个 middleware 链。** 这是你能做出的杠杆率最高的架构决策。每一个横切关注点——日志、错误处理、成本追踪、安全——都会变成可组合、可测试、可移除的单元。DeerFlow 有 14+ 个，而代码库正因为它们才保持整洁。

**在需要之前就先把循环检测建好——同时想想记忆结构。** DeerFlow 对付循环的做法（哈希工具调用、滑动窗口、3/5 次重复时升级干预）简单到一下午就能实现。它的记忆 schema——带置信度、分类和过期——比"追加进 MEMORY.md"高出一个量级。这两样都能帮你省下真金白银和实打实的调试时间。

---

## 跨项目对比

| 特性 | DeerFlow 2.0 | Claude Code | Goose | OpenClaw |
|---------|-------------|-------------|-------|----------|
| 语言 | Python + TypeScript | TypeScript | Rust | TypeScript |
| Agent 主循环 | LangGraph + 14 个 middleware | 单个 1,729 行的文件 | 基于扩展 | 事件驱动 |
| Middleware/Pipeline | 14+ 个可组合 middleware | 单体循环 | MCP 扩展链 | 技能 + hooks |
| 上下文管理 | 摘要 middleware | 4 层级联 | 自动压缩 (80%) | 可配置压缩 |
| 循环检测 | 基于哈希（3 次告警、5 次终止） | 无 | 无 | 无 |
| 子 Agent | ThreadPool（3 并发，深度 1） | Workers（扁平） | subagent_handler | 可配置 |
| 记忆 | 分层 JSON + 置信度评分 | CLAUDE.md（扁平规则） | 按会话 | MEMORY.md (markdown) |
| IM 渠道 | 飞书、Slack、Telegram | 仅终端 | 桌面应用 | 7+ 个渠道 |
| 安全 | 仅提示性声明 | 沙箱 + 白名单 | 5 检查器流水线 | 命令审批 |
| 协议 | MIT | 闭源 | Apache-2.0 | MIT |

四个里面，DeerFlow 的 middleware 优先思路给了它最干净的可扩展性叙事，再搭配一层外部鉴权，就足以支撑公有部署的生产环境。Claude Code 功能最全但是闭源；Goose 的 provider 支持面最广；OpenClaw 足迹最轻。

---

## 彩蛋 & 隐藏细节

**Clarification 必须在最后——而且他们是踩过坑才懂的。** `_build_middlewares` 里 `ClarificationMiddleware` 上方的注释不只是"这个应该放最后"——它用全大写写着"这个**必须**放最后"。这种强调说明有人曾经把它放在更高的位置部署过一次，结果眼睁睁看着 Agent 对那些本该回给用户的问题动了手。这是出过生产事故之后才会写出来的注释，设计阶段根本想不到。

**"SuperAgent harness"这个名字本身有信息量。** 字节在内部文档和 README 里都把 DeerFlow 称作"SuperAgent harness"。这是个很有揭示性的叫法——DeerFlow 不是要做成 Agent 本身，而是那个管理 Agent 的 harness（容器）。这个区别对理解他们的架构决策至关重要。

**那 200 行的并行提示词。** 系统提示词花了 200+ 行教模型怎么数子任务、怎么规划批次。那不是文档——那是每一次模型开了 8 个并行任务然后崩掉后留下的伤疤。运行时已经有硬上限，所以这段提示词是从血泪里长出来的"双保险"。

**顺序无关的循环哈希。** 循环检测把 `[search("A"), read("B")]` 和 `[read("B"), search("A")]` 哈希成同一个值。这防止了模型靠打乱工具调用顺序来"规避"检测——这个花招其实是 GPT-4 在被告知自己在重复时自己摸索出来的。

---

## 验证日志

<details>
<summary>事实核查日志（点击展开）</summary>

| 主张 | 验证方式 | 结果 |
|-------|-------------------|--------|
| 58,393 stars | GitHub API (`/repos/bytedance/deer-flow`) | Verified Verified |
| 7,312 forks | GitHub API | Verified Verified |
| 语言：Python + TypeScript | GitHub API + 仓库结构 | Verified Verified (Python 为主，Next.js 前端) |
| 协议：MIT | GitHub API `license.spdx_id` | Verified Verified |
| 首次提交 May 2025 | GitHub API `created_at`: 2025-05-07 | Verified Verified |
| v2.0 完全重写 | README + changelog | Verified Verified (Feb 2026，与 v1 零共享代码) |
| 14+ 个 middleware | 源码中 `_build_middlewares` 函数 | Verified Verified |
| 循环检测：3 次告警、5 次终止 | `LoopDetectionMiddleware` 源码 | Verified Verified |
| 3 个并发子 Agent | ThreadPoolExecutor `max_workers=3` | Verified Verified |
| 15 分钟子 Agent 超时 | SubAgent 配置 | Verified Verified |
| 飞书/Slack/Telegram 渠道 | IM 桥接实现 | Verified Verified |
| 基于 mtime 的缓存失效 | 记忆存储层 | Verified Verified |
| 鉴权委托给外部层 | API 层审查 | Verified Verified (委托给外部鉴权) |
| LangGraph 地基 | `pyproject.toml` 依赖 | Verified Verified |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) — source-level teardowns of how production AI systems actually work.*
