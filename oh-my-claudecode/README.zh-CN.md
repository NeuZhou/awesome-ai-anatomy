# oh-my-claudecode：19 个 Agent 通过基于 mkdir 的锁协同，19.4 万行 TypeScript

> <a href="README.md">English</a>

> 这是我拆解过的最野心勃勃的 Agent 编排系统。一个 Claude Code 插件协调 19 个分属 3 个不同 AI 模型的专用 Agent——它们通过文件系统，用老派 Unix 加锁的方式互相通信。我读了 19.4 万行代码，读完真心服气。

> **TL;DR：**
> - **是什么：** 一个 Claude Code 插件，在之上接入 19-Agent 团队编排——Claude、Codex、Gemini 工作进程通过基于文件（file-based IPC）的通信与 mkdir 加锁来协调
> - **为什么值得看：** 我在生产环境见到的第一个多模型 Agent 框架——用 Haiku 跑廉价任务、Opus 负责推理、跑一条 plan→exec→verify→fix 流水线。Agent 编排正朝着这个方向走。
> - **你能学到什么：** 基于文件的 IPC 配合 `mkdir` 锁如何作为跨进程互斥量，模型分层路由如何砍掉 30-50% 的 token 成本，以及协调横跨 3 个模型提供方的 19 个 Agent 背后的工程深度。

## 一览

| 指标 | 值 |
|--------|-------|
| Stars | 24,423 |
| Forks | 2,230 |
| Language | TypeScript |
| Lines of Code | ~194,000 |
| License | MIT |
| Creator | Yeachan Heo |
| Install Method | Claude Code plugin OR npm package |
| Data as of | April 2026 |

oh-my-claudecode（OMC）不是独立的 Agent。它是 **Claude Code 的一个插件**，在之上叠加了多 Agent 编排。你把它装进 Claude Code 里，瞬间你单个的 Agent 就变成了一支由 19 个专用 Agent 组成的团队，它们通过基于文件的消息传递和 tmux 会话协同工作。

真正让它称得上新颖的是：它除了 Claude，还同时拉起了 Codex 和 Gemini 的 CLI 工作进程。于是你得到一个三模型团队——Claude 当牵头，Codex 负责代码评审，Gemini 负责 UI 相关的工作。而且全都在 Claude Code 内部完成。我没见过别人做到过这一点。

---

## 特性

| 维度 | 描述 |
|-----------|-------------|
| Architecture | 19-Agent 团队，基于文件的 IPC（inbox/outbox JSONL），基于 mkdir 的跨进程加锁并带陈旧锁检测，三模型协调（Claude+Codex+Gemini） |
| Code Organization | 19.4 万 LOC TypeScript，既是 Claude Code 插件也发布为 npm 包，phase controller 从任务状态分布推断当前阶段 |
| Security Approach | 继承 Claude Code 的权限模型——聪明地复用了 Anthropic 已有的安全基础设施，而不是另起炉灶 |
| Context Strategy | 把上下文管理委托给宿主 Agent（Claude Code/Codex/Gemini CLI）——避免重复做每个 provider 本来就做得很好的事 |
| Documentation | Agent 角色和 5 阶段流水线（plan→prd→exec→verify→fix）文档完善，IPC 协议细节随项目成熟逐渐补齐 |

## Architecture

![Architecture](oh-my-claudecode-1.png)

![Architecture](architecture.png)

## 核心创新：基于文件、配合 mkdir 锁的 IPC

重点来了。说实话，还挺优雅的。

OMC 不用线程池（DeerFlow 那种）也不用进程内委托（Hermes 那种），而是通过**文件系统**来协调 Agent。对，就是磁盘上实打实的文件和目录。

```
.omc/state/team/{team-name}/
├── dispatch/
│ ├── requests.json ← 任务队列（通过 mkdir 加互斥锁）
│ └── .lock/ ← 目录型锁（O_EXCL mkdir）
├── workers/
│ ├── worker-0/
│ │ ├── inbox.jsonl ← 发给这个 worker 的消息
│ │ ├── outbox.jsonl ← 这个 worker 发出的消息
│ │ └── heartbeat.json
│ └── worker-1/
│ └── ...
├── tasks/
│ ├── task-001.json
│ └── task-002.json
└── shutdown.signal ← 优雅停机
```

加锁机制是 `mkdir` 式的——创建目录在所有文件系统上都是原子操作（O_EXCL 标志），所以它能当跨进程互斥量用。没有 advisory 文件锁，没有 fcntl，就……目录。陈旧锁会在 5 分钟后被检测并清理。

```typescript
// 来自 dispatch-queue.ts
const LOCK_STALE_MS = 5 * 60 * 1000;
const DISPATCH_LOCK_INITIAL_POLL_MS = 25;
const DISPATCH_LOCK_MAX_POLL_MS = 500;
```

如果你觉得这个模式眼熟，那大概在分布式系统里见过。把文件系统原子性当作锁原语这个*实用*技巧，在 Unix 系统管理员圈子里已经是几十年的民间手艺了——cron 任务的锁目录、PID 文件、NFS 安全的协调。[Open Group 的规范](https://pubs.opengroup.org/onlinepubs/9699919799/functions/mkdir.html)保证了 `mkdir` 的原子性，这也是为什么从 Maildir 到 Git 自己的 ref 加锁里都能看到它的身影。

OMC 基本上是为 Agent 协调重新发明了这套东西。而且这是正确的选择。这些 worker 是**独立的进程**——真实的 Claude、Codex、Gemini CLI 实例跑在 tmux 面板里。它们没法共享内存。Socket 可行但会增加复杂度。基于文件的 IPC 是最低公分母、就是……能跑。有时候无聊的解法才是正确的解法。

我以前用过这个模式（NFS 挂载目录的任务队列，那还是流行这么干的年代）。它的失败模式是慢（轮询 + 文件 I/O），不是错。对于一个在协调每个都要花几秒的 LLM 调用的系统来说，这笔交易很划算。

（从 25ms 到 500ms 的指数退避轮询是个点睛之笔——说明真有人想过惊群问题。）

---

## 19 个专用 Agent、三种模型

![19 Specialized Agents](oh-my-claudecode-2.png)

OMC 定义了 19 个 Agent 角色，并分配了模型层级。

有意思的点不在 Agent 数量，而在模型路由。简单任务给 Haiku（便宜），复杂推理给 Opus（贵），其余都给 Sonnet。`critic` Agent 特意用 Haiku，因为批评不需要深度推理——只需要把问题指出来。

这对应到一个叫**模型路由（model routing）**或**LLM 级联（LLM cascading）**的概念——通过把查询路由到能扛住它的最便宜模型来大幅降本。FrugalGPT（[Chen et al., 2023](https://arxiv.org/abs/2305.05176)）把这条形式化，并展示了最高 98% 的成本节省。OMC 的做法更简单——静态的角色到层级映射，而非动态路由——但它干净地抓住了核心思想：不是每个 token 都需要你最贵的模型。而这份简单是特性，不是局限——它可以预测，也容易推理。

每个 Agent 的 prompt 都从 `/agents/*.md` 的 Markdown 文件里加载，意味着你不用碰代码就能定制 Agent 行为。Prompt 即配置（Prompt-as-config），基本就是这回事。一个聪明的关注点分离，让非工程师也能调 Agent 的行为。

---

## 团队流水线：plan → exec → verify → fix

![Team Pipeline](oh-my-claudecode-3.png)

团队模式作为一条带重试循环的分阶段流水线运行。

phase controller 从任务状态的分布推断当前阶段——没有显式的状态机迁移。它看看有多少任务是 pending/in_progress/completed/failed，然后判断团队处于哪个阶段。

一个微妙但重要的细节：带 `metadata.permanentlyFailed === true` 的任务状态是 `completed`，但会被计为失败。这会防止流水线在部分任务实际失败时报成功。这种精细的工程处理说明真有人把边界情况想透了——读代码很容易漏掉，但对生产环境的正确性至关重要。

---

## 多 Agent 的视角

OMC 正在生产环境落地多 Agent 协调，值得弄明白它在更大格局里的位置。

学术界多 Agent 文献（CAMEL、MetaGPT、ChatDev）一直在探索最佳的通信结构：自由对话 vs 结构化输出 vs 僵化流水线。MetaGPT 的关键洞见是，Agent 之间传递结构化文档比自由聊天更可靠。

OMC 落在了一个聪明的中间地带。Agent 之间通过结构化的 JSONL 文件通信（更接近"传文档而非聊天"那一派），但协调比僵化流水线更松散——在需要灵活的地方给足余地，同时保留防止混乱的结构。这是学术发现与现实约束的一次务实融合。

---

## 结论

OMC 是我拆过的最野心勃勃的项目之一，而它的工程深度配得上这份野心。19.4 万行 TypeScript 是实打实的——这是真正的生产级系统，不是周末项目。19 个 Agent 的定义与编排层干净地分离，真正的复杂度集中在团队协调层（`team/` 目录下 125 个 TypeScript 文件）。

基于文件的 IPC 对跨进程协调是正确的选择，而 mkdir 加锁也站得住。这是一个老模式，被很好地套用到了一个全新的问题领域。

多模型这个角度（Claude + Codex + Gemini）是突出的差异化卖点。我看过的其他框架里，没有一个能在多个模型提供方之间做协调。能为每个任务挑最合适的模型——便宜的 Haiku 干简单检查、强大的 Opus 做深度推理——正是 Agent 编排前进的方向。OMC 抢先一步做到了。

对 Claude Code 内部实现的依赖是主要风险，而团队显然也清楚这一点——随着生态演进，这点值得持续关注。

---

## 跨项目对比

| Feature | oh-my-claudecode | DeerFlow | Hermes Agent | Claude Code |
|---------|-----------------|----------|-------------|-------------|
| Architecture | Plugin on Claude Code | Standalone (LangGraph) | Standalone (Python) | Standalone |
| Agent count | 19 specialized | 1 lead + subagents | 1 lead + subagents | 1 |
| Multi-model | Yes (Claude+Codex+Gemini) | No (single provider) | Yes (any provider) | No (Claude only) |
| IPC mechanism | File-based (inbox/outbox) | Thread pool | In-process delegate | N/A |
| Team pipeline | plan→exec→verify→fix | N/A | N/A | N/A |
| Model routing | Haiku/Sonnet/Opus tiers | Config-based | Config-based | N/A |
| Locking | mkdir-based (O_EXCL) | Per-path mutex | fcntl file lock | N/A |
| Risk | Upstream dependency | Framework lock-in | Monolith | None |

---

## 值得偷师的干货

**基于 mkdir 的跨进程锁。** 如果你需要协调独立进程、又用不了 advisory 锁（因为 NFS、Windows，或者你就是不想要那套复杂度），带 O_EXCL 的 `mkdir` 在任何地方都是原子的。OMC 的实现在陈旧锁检测和指数退避轮询上已经做到生产级。大约 200 行就能实现，得到的却是一个能在任何文件系统上工作的跨平台互斥量。不赖。

**模型分层路由 + prompt 走 Markdown 分离。** 把 Haiku 派给 `critic`（便宜、快）、Opus 派给 `code-reviewer`（需要深度推理），能省下 30-50% 的 token。再配上从 `.md` 文件加载 Agent prompt、而不是在 TypeScript 里硬编码，非工程师不用上线代码就能调 Agent 行为。两条低投入的优化，效果还互相叠加。

```typescript
// 简化自 agent-definitions.ts
const AGENT_MODEL_MAP = {
  critic:        "haiku",    // cheap — just point out problems
  codeReviewer:  "opus",     // expensive — needs deep reasoning
  planner:       "sonnet",   // mid-tier — good enough for planning
  uiDeveloper:   "sonnet",
};

// 从 markdown 加载 prompt，而非硬编码
const prompt = fs.readFileSync(`./agents/${agentRole}.md`, "utf-8");
```

**结构化的基于文件 Agent 通信。** 如果你的 Agent 是独立进程（不是线程），JSONL 的 inbox/outbox 文件比搭一个消息中间件简单。你丢掉的是吞吐，换来的是可调试性——你能直接 `cat` 出消息历史。对 Agent 编排来说，每条"消息"都会触发一次耗时 2-10 秒的 LLM 调用，文件系统的延迟根本不值一提。

---

## 核验日志

<details>
<summary>逐条事实核验日志（点击展开）</summary>

| Claim | Method | Result |
|-------|--------|--------|
| 24,423 stars | GitHub API | Verified Verified |
| ~194K LOC TypeScript | `wc -l` on `src/**/*.ts` | Verified Verified |
| 19 agent roles | Counted in agent definitions | Verified Verified |
| 125 files in `team/` | `ls` count | Verified Verified |
| mkdir-based locking | `dispatch-queue.ts` source | Verified Verified (O_EXCL mkdir, 5-min stale timeout) |
| MIT license | GitHub API `license.spdx_id` | Verified Verified |
| Creator: Yeachan Heo | GitHub profile + commit history | Verified Verified |
| Tri-model support (Claude+Codex+Gemini) | Agent config + worker spawn code | Verified Verified |
| 5-phase pipeline (plan→prd→exec→verify→fix) | Phase controller source | Verified Verified |
| Haiku/Sonnet/Opus tier routing | Model mapping in agent definitions | Verified Verified |
| JSONL inbox/outbox per worker | File structure in `.omc/state/team/` | Verified Verified |
| LOCK_STALE_MS = 5 minutes | `dispatch-queue.ts` constant | Verified Verified (300,000ms) |
| Exponential backoff 25ms→500ms | `dispatch-queue.ts` polling constants | Verified Verified |
| FrugalGPT paper reference | arXiv:2305.05176 | Verified Paper exists, 98% cost savings claim verified |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) — 关于真实生产级 AI 系统究竟如何运作的源码级拆解。*
