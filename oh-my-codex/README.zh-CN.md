# oh-my-codex：30 个 Agent、Git Worktrees，以及同一个做出 OMC 的开发者再度出手

> <a href="README.md">English</a> | 简体中文

> 同一个开发者对多 Agent 编排的第二次尝试，真正的经验教训都在这里。OMX 解决了 OMC 留下的每一个问题——文件冲突、没有插件系统、固定的 worker 数量——而且每一个都是用不同的架构选择来解决的。这就是代码里的迭代式学习长什么样。

## TL;DR

- **它是什么：** 面向 OpenAI Codex CLI 的多 Agent 编排层——30 个专职 Agent、一条 5 阶段团队流水线、动态 worker 伸缩、hook 插件，外加一个自动化研究循环，全部用约 12.4 万行 TypeScript 实现。
- **为什么值得关注：** 做出 oh-my-claudecode（26K stars、Claude Code 插件）的同一个开发者，为 Codex CLI 从头重构了这个概念，解决了 OMC 没解决的问题——而这些架构选择恰好展示了他学到了什么。
- **你会学到什么：** 如何搭建基于插件的 hook 系统、如何利用文件路径启发式在 worker 之间分配任务、如何用 git worktrees 跑自主实验循环。
- **值得偷师的模式：** [Plugin Hook SDK]、[Heuristic Task Allocation]、[Autonomous Research Loops]、[Git Worktree Isolation]、[Phase-Gated Pipeline]

## 为什么要关心？

如果你真的在真实项目上协调过多个 AI 编码 Agent，你肯定懂这种痛：Agent 互相踩对方的文件，"规划"和"执行"与"验证"之间没有清晰的交接，会话中途从 2 个 worker 扩到 5 个 worker 就把一切搞崩了。oh-my-codex（OMX）把这些问题全部端掉了。

这是 Yeachan Heo 对多 Agent 编排问题的第二次尝试。他的第一个作品——oh-my-claudecode——拿到了 26K stars，并让整个行业看到基于文件的 IPC 配合 mkdir 锁是能跑的。OMX 保留了这套经过实战检验的地基，但加上了 OMC 从未有过的东西：一套完整支持 hook 的插件 SDK、会说韩语的关键词角色路由、带回滚的动态伸缩，以及 `autoresearch`——一个自主实验运行器，它会迭代你的代码、评估结果，然后决定保留还是丢弃变更。读这份代码库，就像看着一个开发者跟过去的自己对话，而且每一轮辩论都是他赢。

## 一览

| Metric | Value |
|--------|-------|
| Stars | 19,571 |
| Forks | 1,790 |
| Language | TypeScript |
| Lines of Code | ~124,000 |
| License | None (no license file) |
| Creator | [Yeachan Heo](https://github.com/Yeachan-Heo) |
| Install Method | npm package (`omx` CLI) |
| Data as of | April 2026 |

## 特性

| Dimension | Description |
|-----------|-------------|
| Architecture | 30-Agent 团队 + 5 阶段流水线（plan→prd→exec→verify→fix），每个实验都用 git worktree 隔离，通过文件路径重叠评分做启发式任务到 worker 分配 |
| Code Organization | 12.4 万行 TypeScript，带进程隔离的插件 hook SDK（1.5s 超时、SIGTERM→SIGKILL 升级机制），单调递增的 worker 索引 |
| Security Approach | 通过子进程 spawn 做插件进程隔离，worker 之间无共享状态，有界的 fix 循环（最多重试 3 次） |
| Context Strategy | 把上下文管理甩给宿主的 Codex CLI Agent——自己专注在编排上 |
| Documentation | Agent 角色和流水线阶段都有文档说明，role-router 里带韩语关键词，缺少 license 文件是未来要补的一项 |

## Architecture

![Architecture](architecture.png)

<details>
<summary>Mermaid 图</summary>

```mermaid
graph TB
  User["User (omx CLI)"] --> CLI["CLI Layer<br/>cli/omx.ts"]
  CLI --> Pipeline["Pipeline Orchestrator<br/>pipeline/orchestrator.ts"]
  CLI --> TeamMode["Team Mode<br/>team/runtime.ts"]
  CLI --> AutoResearch["AutoResearch<br/>autoresearch/runtime.ts"]

  Pipeline --> |"stage: ralplan"| Planning["Planning<br/>ralplan/runtime.ts"]
  Pipeline --> |"stage: team-exec"| TeamExec["Team Execution"]
  Pipeline --> |"stage: ralph-verify"| Verify["Ralph Verification<br/>ralph/"]

  TeamMode --> Orchestrator["Phase Controller<br/>team/orchestrator.ts"]
  Orchestrator --> |"plan→prd→exec→verify→fix"| Workers["Tmux Workers"]

  TeamMode --> Dispatch["Dispatch Queue<br/>team/state/dispatch.ts"]
  Dispatch --> |"mkdir lock"| Lock["Dispatch Lock<br/>team/state/dispatch-lock.ts"]
  Dispatch --> Workers

  TeamMode --> Alloc["Allocation Policy<br/>team/allocation-policy.ts"]
  TeamMode --> RoleRouter["Role Router<br/>team/role-router.ts"]
  TeamMode --> Scaling["Dynamic Scaling<br/>team/scaling.ts"]

  Workers --> |"inbox/outbox"| Mailbox["File-Based IPC<br/>team/state/mailbox.ts"]
  Workers --> |"worktree per worker"| Worktree["Git Worktrees<br/>team/worktree.ts"]

  CLI --> Hooks["Hook System<br/>hooks/extensibility/"]
  Hooks --> |"event envelope"| Plugins["User Plugins (.mjs)<br/>.omx/hooks/"]
  Hooks --> |"SDK"| PluginSDK["Plugin SDK<br/>tmux, state, log, omx"]

  CLI --> HUD["HUD<br/>hud/"]
  CLI --> Notify["Notifications<br/>notifications/"]
  Notify --> Discord & Telegram & Slack & Webhook

  CLI --> MCP["MCP Servers"]
  MCP --> CodeIntel["Code Intelligence<br/>tsc + ast-grep"]
  MCP --> Memory["Memory Server"]
  MCP --> StateServer["State Server"]
  MCP --> Trace["Trace Server"]

  AutoResearch --> |"git worktree"| Sandbox["Isolated Sandbox"]
  Sandbox --> |"evaluator command"| Evaluator["Pass/Score Result"]
  Evaluator --> |"keep/discard"| Decision["Outcome Decision"]

  style Pipeline fill:#e8f5e9
  style TeamMode fill:#e3f2fd
  style AutoResearch fill:#fff3e0
  style Hooks fill:#f3e5f5
```

</details>

**关键结构性事实：**

- **30 个 Agent 角色**，分属 5 大类：build（8）、review（6）、domain（10）、product（4）、coordination（2）——每个都有明确的模型类别、推理强度、工具访问模式
- **5 阶段团队流水线：** `plan → prd → exec → verify → fix`，带一个有界的 fix 循环（默认最多 3 次尝试）
- **基于文件的 IPC**，配合 mkdir 锁——继承自 OMC，并优化了 5 分钟的陈旧锁检测、指数退避轮询（25ms → 500ms）、可配置的锁超时（1s-120s）
- **Hook 插件系统**，带一个沙箱化的 SDK——插件是 `.omx/hooks/` 里的 `.mjs` 文件，以子进程方式 spawn，超时后被杀死（默认 1.5s）
- **AutoResearch**——带 git worktree 隔离的自主实验循环、evaluator 契约，以及基于分数提升做 keep/discard 的决策

## 核心设计决策

### 1. "每个 worker 拥有自己的 git worktree"，而不是共享工作目录

在 OMC 里，所有 worker 共享同一个文件系统。如果两个 Agent 编辑了同一个文件，你就会在一个正在运行的会话里遇到合并冲突。OMX 给每个 worker 一个自己的 git worktree——一份从同一个仓库分支出来的完整工作副本。Worker 可以自由修改文件，互不干扰。`worktree.ts` 模块负责创建、分支命名、detached HEAD 模式，以及 `scaleDown` 时的清理。代价是磁盘空间（每个 worker 一个 worktree），但回报是并行执行期间零文件级冲突。

### 2. "插件以带超时的子进程 spawn"，而不是进程内 hook

OMC 的 hook 跑在主进程里。一个有 bug 的 hook 可能把整个系统干崩。OMX 的 hook 分发器（`dispatcher.ts`）把每个插件当独立的 Node.js 子进程 spawn，通过 stdin 管道传入事件信封，并在可配置的超时后杀死进程（默认 1.5s，先 SIGTERM，250ms 宽限期后 SIGKILL）。插件通过一个魔法 stdout 前缀（`__OMX_PLUGIN_RESULT__`）回报结果。这意味着一个崩溃的插件永远拖不垮宿主，慢插件会被杀掉而不是阻塞流水线。

### 3. "通过关键词启发式做角色路由"，而不是基于 LLM 的分类

有些框架用一个 LLM 调用来决定哪个 Agent 该处理某个任务。OMX 在 `role-router.ts` 里用的是确定性的关键词匹配：把任务描述跟 8 个关键词类别比对（tests、UI、build errors、debugging、docs、review、security、refactoring），同时支持英文和韩文关键词。同一类别命中两次或以上 = 高置信度。命中一次 = 中置信度。零命中 = 回退到指定的 Agent 类型。这花费零 token、微秒级跑完——对于每次团队会话要发生几十次的分配决策，这是正确的取舍。

## 它是怎么工作的

### Level 1：流程（人人都能看懂，5 分钟）

1. **你运行 `omx team start "Build the login page"`**——CLI 解析你的任务，并在 tmux 里创建一个团队会话
2. **OMX 创建一个 phase controller**——从 `team-plan` 阶段启动。它指派 `analyst` 和 `planner` 两个 Agent，把你的任务拆解成子任务
3. **每个子任务被路由给一个 worker**——分配策略根据角色匹配度、此前分配的文件路径重叠度、以及当前负载给每个 worker 打分。一个 worker 会得到一个 tmux 窗格、一个自己的 git worktree、以及一条 inbox 消息
4. **Worker 并行执行**——每个 worker 都是一个真实的 Codex CLI 实例，跑在自己独立的 tmux 窗格里，带着一份仓库副本。它们通过基于文件的 mailbox 通信
5. **阶段转换自动发生**——当所有执行任务完成，phase controller 进入 `team-verify`。验证器检查成果。如果出问题，就循环到 `team-fix`（最多 3 次），然后要么完成、要么报告失败
6. **你会收到通知**——Discord、Telegram、Slack 或 webhook，随你选

## 你可以偷师的模式

### 1. 带进程隔离的 Plugin Hook SDK

**问题：** 你想让用户扩展你工具的行为，但进程内插件可能搞崩你的主进程，或卡在慢 I/O 上。

**方案：** OMX 把每个插件当作子进程 spawn，通过 stdin 发送事件（JSON），从一个魔法 stdout 前缀读取结果，并用 SIGTERM → SIGKILL 升级机制强制超时。插件拿到一套丰富的 SDK（tmux 控制、持久化状态、结构化日志、只读系统状态），却完全碰不到宿主进程的内存。

**怎么偷师：** 建一个 `plugins/` 目录。每个事件上 `spawn(process.execPath, ['plugin-runner.js'])`，把事件写到 stdin，设置 2 秒超时。从 stdout 解析 `__YOUR_PREFIX__ {json}`。超时就杀掉。把一个 SDK 打包成 npm 包供插件导入。总实现量：约 200 行。

**什么时候用：** 任何需要用户可扩展事件处理逻辑的工具。**什么时候别用：** 亚毫秒级事件处理、进程 spawn 开销会成为瓶颈的场景。

### 2. 带突发局部性的启发式任务到 Worker 分配

**问题：** 你有 N 个 worker 和 M 个任务。你需要分配任务，让 worker 无需显式配置就自然专业化。

**方案：** 给每个 worker 打分：角色匹配（+18/+12）、文件路径重叠（每条共享路径提示 +12）、领域重叠（每个关键词 +4）、负载惩罚（每个已有任务 -4）。已经碰过 `src/team/` 的 worker，在面对新的 `src/team/` 任务时会拿到更高分。专业化从历史中涌现。

**怎么偷师：** 在你的任务队列里，给每个 worker 维护一个 `scope_hints: Set<string>`。每次分配时，从任务描述里加入 `path:{normalized}` 和 `domain:{keyword}`。用 `overlap * 4 - assignments * 4` 给候选者打分。选最高的。约 150 行代码，零 LLM 调用。

**什么时候用：** 多 Agent 任务分发、worker 池路由，任何你想要亲和性又不想手动配置的系统。**什么时候别用：** 单 worker 系统，或者你需要保证最优分配的场景（改用整数规划）。

### 3. 带 Keep/Discard 决策的自主研究循环

**问题：** 你想要一个 AI Agent 迭代地改进代码，但你需要一张安全网——坏改动应该被自动回滚。

**方案：** 给每个实验迭代一个独立的 git 状态。Agent 提交改动并写出一份候选产物。一个 evaluator 命令跑测试并输出 `{pass, score}`。如果分数提升了，就保留这次提交。如果没有，就 `git reset --hard` 回到上一个 keeper。一个 ledger 记录每一次决策。

**怎么偷师：** 建一个循环：(1) 保存当前 commit 哈希，(2) 让 Agent 干活，(3) 跑你的 evaluator，(4) 如果 pass 且 score > last_score：更新 `last_kept_commit`，否则 `git reset --hard $last_kept_commit`。把每次迭代记进一个 TSV。加一个 trailing-noop 计数器来检测卡死的 Agent。约 300 行。

**什么时候用：** 任何迭代式优化任务：prompt 调优、配置优化、自动化重构。**什么时候别用：** 需要同时探索多个分支的任务（改用树搜索）。

### 4. 带单调索引与完整回滚的动态伸缩

**问题：** 你需要从一个正在运行的团队里加人或减人，同时不破坏共享状态、不产生命名冲突。

**方案：** OMX 用一个只会递增的 `next_worker_index` 计数器。就算 `worker-2` 被移除，`worker-3` 也还是 `worker-3`。在 `scaleUp` 时，它先持久化任务、创建窗格、写身份文件、排队 inbox 消息。如果任何一步失败，就回滚一切：杀掉窗格、删掉任务文件、恢复配置、清理 worktrees。

**怎么偷师：** 在你的 worker 池配置里加 `next_index: number`。添加时：`name = "worker-{next_index++}"`。移除时从数组 splice，但绝不递减计数器。把整个添加操作包进一个 try/catch，失败时做清理。核心模式约 50 行。

**什么时候用：** 任何有动态 worker 池的系统（构建农场、Agent 团队、分布式任务队列）。**什么时候别用：** worker 预定义好、规模固定的池子。

### 5. 带限界 Fix 循环的阶段门控流水线

**问题：** 你的多步工作流有时会在验证环节失败，你想要自动重试——但不能无限循环。

**方案：** OMX 定义了显式的阶段转换：`plan → prd → exec → verify → fix`。从 `verify` 可以进入 `fix`、`complete` 或 `failed`。从 `fix` 可以回到 `exec` 或 `verify`。一个计数器追踪 fix 尝试次数（默认上限：3）。超过上限就用 `team-fix loop limit reached` 这个原因强制进入 `failed`。

**怎么偷师：** 把你的阶段定义成一个 `Record<Phase, Phase[]>` 转换表。给状态加 `max_retries` 和 `current_attempt`。在转换函数里：如果 `to === 'fix' && ++attempt > max`，就强制转换进 `failed`。干净、有界、可调试。约 80 行。

**什么时候用：** 任何可能需要重试的自动化工作流（CI/CD 流水线、数据处理、Agent 任务循环）。**什么时候别用：** 永远不应该重试的线性工作流。

### Level 2：关键设计决策（资深以上）

#### 带完整回滚的动态伸缩

`scaling.ts` 模块让你能在会话中途加人或减人。`scaleUp` 尤其设计得精良：

- 先获取一个基于文件的伸缩锁（防止并发的伸缩操作）
- 使用一个**单调递增的 worker 索引计数器**（配置里的 `next_worker_index`），所以 worker 名字永远不会冲突，哪怕经历了多次 scale-down/scale-up 循环
- 先把任务创建成规范状态，再从任务分配里解析出 worker 角色
- 创建 tmux 窗格、写 worker 身份文件、生成 inbox 指令
- 任何一步失败，就**完整回滚**：杀掉已创建的窗格、删除 worker 文件、恢复配置、清理 worktrees

`scaleDown` 采用三阶段方法：把 worker 标记为 `draining` → 等待排干（带超时）→ 杀掉窗格并更新配置。最小 worker 守卫确保你不能把 worker 全部删光。

#### 带桥接回退的分发队列

分发系统（`team/state/dispatch.ts`）管理消息如何到达 worker。每个分发请求都会走一个状态机：`pending → notified → delivered`（或 `→ failed`）。系统先尝试 "bridge" 传输（一个运行时命令总线），如果 bridge 不可用就回退到基于文件的分发。去重机制防止同一条消息被入队两次——它会按 kind、目标 worker、消息 ID 或触发消息来检查是否存在等价的重叠请求。

#### Hook 插件 SDK 设计

插件拿到一个带四个命名空间的沙箱化 SDK：

```typescript
interface HookPluginSdk {
 tmux: { sendKeys: (options) => Promise<Result> }; // Inject keystrokes into tmux panes
 log: { info, warn, error };             // Structured logging to .omx/logs/
 state: { read, write, delete, all };        // Per-plugin persistent state
 omx: { session, hud, notifyFallback, updateCheck }; // Read-only access to OMX state
}
```

插件可以响应 15+ 种事件类型：`session-start`、`turn-complete`、`test-failed`、`handoff-needed`、`pre-tool-use`、`post-tool-use` 等等。事件信封里包含 schema 版本、session/thread/turn ID、置信度分数和解析原因。这是一个完整的可扩展平台——不只是回调 hook。

### Level 3：源码深潜（Staff+）

#### 分配策略（`team/allocation-policy.ts`）

分配策略是我读过的紧凑、结构清晰的任务路由模块。算法如下：

1. **从任务里提取提示**：文件路径被规范化为 `path:src/team/scaling.ts`，重要词汇变成 `domain:scaling`。一个正则表达式提取以已知目录开头的路径（`src/`、`scripts/`、`docs/` 等）
2. **构建 worker 状态**：对每个 worker，从当前分配的所有任务里收集 scope hints
3. **对每个 worker 针对任务打分**：
  - 角色匹配：worker 的主角色匹配 +18，次角色匹配 +12，未分配的 worker +9
  - 路径/领域重叠：每个重叠提示 +4（路径权重是领域的 3 倍）
  - 负重叠惩罚：任务有提示但 worker 无重叠，-3
  - 负载惩罚：每个当前分配的任务 -4
  - 阻塞任务惩罚：对带依赖的任务，每次分配额外 -1
4. **决胜**：先比重叠数，再比分配数，最后比原始索引

结果：worker 自然专业化。一旦某个 worker 碰过 `src/team/`，它就会拿到更多 `src/team/` 任务。这是没有显式亲和性配置的突发局部性。

```typescript
function scoreWorker(task, worker, taskHints, uniformRolePool): number {
 let score = 0;
 if (!uniformRolePool) {
  if (taskRole && worker.primaryRole === taskRole) score += 18;
  if (taskRole && workerRole === taskRole) score += 12;
  if (taskRole && !worker.primaryRole && worker.assignedCount === 0) score += 9;
 }
 const overlap = countHintOverlap(taskHints, worker.scopeHints);
 if (overlap > 0) score += overlap * 4;
 if (taskHints.size > 0 && overlap === 0 && worker.scopeHints.size > 0) score -= 3;
 score -= worker.assignedCount * 4;
 return score;
}
```

#### AutoResearch 运行时（`autoresearch/runtime.ts`）

这是 OMX 里最新颖的模块，在 OMC 里没有对应物。AutoResearch 运行自主实验循环：

1. **准备**：创建一个 git worktree、播种一次基线评估、写一份 manifest
2. **每次迭代**：Agent 做改动、提交、并写出一份候选产物 JSON（`status: candidate|noop|abort|interrupted`、`candidate_commit`、`base_commit`）
3. **评估**：运行用户提供的 evaluator 命令（任何能输出 `{pass: boolean, score?: number}` 的 shell 命令）
4. **决策**：根据 keep 策略（`score_improvement` 或 `pass_only`），要么保留提交、要么 `git reset --hard` 回到最后一个好状态
5. **循环**：把最近 3 条 ledger 条目作为上下文写出新的指令，启动下一次迭代

`decideAutoresearchOutcome` 里的决策逻辑处理 7 种结果状态（keep、discard、noop、abort、interrupted、ambiguous、error），每个都附带明确的推理。一个 trailing-noop 计数器让主管能检测出 Agent 卡死。每次迭代都会同时记录进一个 TSV 结果文件和一个 JSON ledger——完整的实验可复现性。

![AutoResearch Loop](oh-my-codex-1.png)

## 源码阅读路径

### 快速路径（15 分钟）

| Step | File | What to Read | Time |
|------|------|--------------|------|
| 1 | `src/agents/definitions.ts` | 全部 30 个 Agent 角色，含模型类别、推理强度、工具访问 | 3 分钟 |
| 2 | `src/team/orchestrator.ts` | 阶段状态机：转换、fix 循环上限、阶段到 Agent 的映射 | 3 分钟 |
| 3 | `src/team/allocation-policy.ts` | 任务到 worker 的打分算法——打分函数只有 20 行 | 4 分钟 |
| 4 | `src/hooks/extensibility/types.ts` | 事件信封 + 插件 SDK 接口 | 3 分钟 |
| 5 | `src/autoresearch/contracts.ts` | Mission 和 sandbox 契约解析——evaluator 接口 | 2 分钟 |

### 深度路径（1 小时）

| Step | File | What to Read | Time |
|------|------|--------------|------|
| 1 | `src/team/scaling.ts` | 带完整回滚的动态扩/缩容——追踪错误路径 | 15 分钟 |
| 2 | `src/team/state/dispatch.ts` | 带去重和 bridge 回退的分发队列 | 10 分钟 |
| 3 | `src/team/state/dispatch-lock.ts` | 带陈旧检测、指数退避的 mkdir 锁 | 5 分钟 |
| 4 | `src/hooks/extensibility/dispatcher.ts` | 插件进程隔离、超时升级、结果解析 | 10 分钟 |
| 5 | `src/autoresearch/runtime.ts` | 完整实验循环：prepare → iterate → evaluate → decide → record | 15 分钟 |
| 6 | `src/team/role-router.ts` | 带韩语支持的关键词角色路由 | 5 分钟 |

## 值得知道的取舍

每个设计选择都有代价。有三个值得点名：

- **git worktree 的磁盘开销。** 每个 worker 都有一份完整 worktree 副本。在大型 monorepo（几个 GB）上，`git worktree add` 很耗时，而且磁盘占用随 worker 数量线性增长。对典型项目规模这没问题；对超大仓库，shallow worktree 或 sparse checkout 会是自然的优化方向。

- **跨 5 阶段调试 30 个 Agent。** 当这么深的流水线里某个环节出错时，追根溯源需要读 tmux 窗格日志、mailbox 文件和分发队列状态。分发日志和 phase controller 状态帮了大忙，而集中式的错误聚合会让它更强大。

- **基于文件 IPC 的延迟。** inbox/outbox 的 JSONL 机制对编码任务的"发送再检查"节奏很合适。如果要亚秒级通信，你会想要一个内存消息总线；而对 OMX 的用例来说，基于文件的方式是正确的取舍——简单、可调试、可靠。

## 跨项目对比

| Feature | oh-my-codex (OMX) | oh-my-claudecode (OMC) | Claude Code | OpenClaw |
|---------|-------------------|------------------------|-------------|----------|
| **Target CLI** | Codex CLI | Claude Code | - (standalone) | - (standalone) |
| **Agent count** | 30 specialized | 19 specialized | 1 | 1 + subagents |
| **Team pipeline** | plan→prd→exec→verify→fix | plan→exec→verify→fix | N/A | N/A |
| **IPC mechanism** | File-based (inbox/outbox) | File-based (inbox/outbox) | N/A | In-process |
| **Locking** | mkdir-based (exponential backoff) | mkdir-based | N/A | N/A |
| **Worker isolation** | Git worktrees (separate copies) | Shared filesystem | N/A | N/A |
| **Hook system** | Plugin SDK (process-isolated, .mjs) | None | None | Skill-based |
| **Dynamic scaling** | Mid-session scale up/down with rollback | Fixed worker count | N/A | N/A |
| **Role routing** | Keyword heuristic (multilingual) | Manual assignment | N/A | N/A |
| **AutoResearch** | Autonomous experiment loops | | | |
| **Multi-model** | Codex (+ via hook plugins) | Claude + Codex + Gemini | Claude only | Any (configurable) |
| **Notifications** | Discord, Telegram, Slack, Webhook, Discord Bot | None built-in | None | Channel-based |
| **MCP servers** | 4 (code-intel, memory, state, trace) | None | Native tools | Native tools |
| **LOC** | ~124K | ~194K | - | - |

**OMC → OMX 的演进：** 最大的变化恰好暴露了 Yeachan 用 OMC 时踩过的真实问题。git worktrees 解决了困扰 OMC 共享文件系统的文件冲突问题。hook 插件 SDK 取代了 OMC 紧耦合的事件处理。动态伸缩回应了"我一开始只开了 2 个 worker 但需要 5 个"的痛点。而 AutoResearch 是全新的——它是 Yeachan 量化交易背景的直接产物，在那种工作流里，带 keep/discard 的迭代优化是每天的日常。

**OMC 仍然做得更好的地方：** 多模型支持。OMC 能在同一个会话里原生编排 Claude、Codex、Gemini 三种 worker。OMX 是 Codex 原生，主要通过插件来扩展。如果你需要三模型协同，OMC 仍然是标杆。

## 关键要点

- **用 git worktrees 做 worker 隔离是被低估的模式。** 如果你有多个并行 Agent 在改文件，给每个一个独立 worktree 就能消除一整类冲突。相比共享文件系统的协调成本，那点磁盘开销微不足道。

- **对于高频决策，确定性路由胜过基于 LLM 的路由。** OMX 每个会话要路由几十个任务。用 LLM 调用来做会烧 token、加延迟。微秒级、零成本的关键词启发式才是正确选择——而韩语关键词支持展现出深思熟虑的国际化。

- **autoresearch 模式可以直接复用。** 任何"带回滚的迭代式改进"工作流——prompt 优化、配置调优、自动化重构——都能用同一套候选产物 → evaluator → keep/discard 循环。ledger 顺手就给了你免费的审计追踪。

- **通过进程边界做插件隔离，那 50ms 的额外开销是值得的。** OMX 的 hook 系统永远不会因为一个坏插件而崩溃。1.5 秒超时配合 SIGTERM → SIGKILL 升级机制，是用约 100 行实现的真正生产级进程管理。

- **同一个开发者的第二个项目，才是洞察最丰富的地方。** 对比 OMC 和 OMX，能看出 OMC 的哪些设计决策活了下来（基于文件的 IPC、mkdir 锁），哪些被替换掉了（共享文件系统 → worktrees、无插件 → 插件 SDK）。如果你想学架构，就去读某个人对同一个问题的第二次尝试。

## 验证日志

<details>
<summary>事实核查日志</summary>

| Claim | Method | Result |
|-------|--------|--------|
| 19,571 stars | GitHub API `stargazers_count` | Verified 2026-04-09 |
| 1,790 forks | GitHub API `forks_count` | Verified 2026-04-09 |
| No license | GitHub API `license: null` | Verified |
| ~124K LOC TypeScript | `Get-ChildItem -Recurse -Include *.ts,*.tsx \| Measure-Object -Line -Sum` → 123,526 | Verified |
| 30 agent definitions | Counted in `src/agents/definitions.ts` | 30 entries in AGENT_DEFINITIONS |
| 5-phase pipeline (plan→prd→exec→verify→fix) | `src/team/orchestrator.ts` TRANSITIONS map | Verified |
| Max fix attempts default 3 | `createTeamState()` default parameter | Verified |
| mkdir-based locking with 5min stale detection | `src/team/state/dispatch-lock.ts` LOCK_STALE_MS = 5 * 60 * 1000 | Verified |
| Exponential backoff 25ms→500ms | `dispatch-lock.ts` DISPATCH_LOCK_INITIAL_POLL_MS=25, DISPATCH_LOCK_MAX_POLL_MS=500 | Verified |
| Plugin timeout default 1.5s | `src/hooks/extensibility/loader.ts` resolveHookPluginTimeoutMs fallback=1500 | Verified |
| SIGKILL grace 250ms | `src/hooks/extensibility/dispatcher.ts` RUNNER_SIGKILL_GRACE_MS=250 | Verified |
| Plugins enabled by default | `loader.ts` isHookPluginsEnabled: returns true unless explicit opt-out | Verified |
| Plugin result prefix | `dispatcher.ts` RESULT_PREFIX = "__OMX_PLUGIN_RESULT__ " | Verified |
| oh-my-claudecode 26K stars (comparison) | Previous teardown data + GitHub | Per last verified data |
| Scoring: role match +18, path overlap *4, load -4 | `allocation-policy.ts` scoreWorker function | Verified against source |
| Korean keywords in role-router | `role-router.ts` ROLE_KEYWORDS arrays contain Korean terms | Verified (í…ŒìŠ¤íŠ¸, ì»¤ë²"ë¦¬ì§€, ë""ìžì¸, etc.) |
| 4 MCP servers | `src/mcp/` directory: code-intel-server, memory-server, state-server, trace-server | Verified |
| 5 notification platforms | `src/notifications/dispatcher.ts`: Discord, Discord Bot, Telegram, Slack, Webhook | Verified |
| AutoResearch keep policies | `autoresearch/contracts.ts`: 'score_improvement' \| 'pass_only' | Verified |
| Monotonic worker index | `scaling.ts`: `next_worker_index` in config, only increments | Verified |
| Module LOC breakdown | Counted per-directory: team 32.7K, cli 24.7K, hooks 22.4K, scripts 12.8K, notifications 8.4K | Verified |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) - source-level teardowns of how production AI systems actually work.*  —— 属于该仓库的一部分：对生产级 AI 系统如何实际运转的源码级拆解。
