> **注意：** 这份拆解分析的是从一次公开泄露的 source map 里挖出的代码。所有分析仅用于教育目的与评论，属于合理使用范畴。没有以足以替代原作的数量复刻任何专有代码。

# Claude Code：51 万行代码、一个 1729 行的 Agentic Core，还有藏在编码 Agent 里的 18 种虚拟宠物

<a href="README.md">English</a>

> Anthropic 的编码 Agent 通过一个 npm source map 泄露了。51 万行 TypeScript、1,903 个文件——整个架构暴露无遗。这是里面有什么。

> **TL;DR:**
> - **是什么:** Anthropic 的生产级 AI 编码 Agent——运行在 Bun 上的 51 万行 TypeScript，40+ 个工具全部为纯函数，一个 1729 行的 `query.ts` 掌舵整个运转
> - **为什么重要:** 那套 4 层上下文级联（无损删除 → 缓存隐藏 → 结构化归档 → 彻底压缩）比任何已发布的 Agent 的上下文管理都走得更远——大多数用的是单次摘要或滑动窗口
> - **你会学到什么:** 基于 RWLock 的流式工具执行如何工作、为什么 `buildTool()` 工厂在 40 个工具规模下胜过类继承、以及为什么 Bun 的编译期宏会把未发布功能从二进制里物理删除

> **一句话版:** Anthropic 在 51 万行的编码 Agent 里藏了 18 种虚拟宠物物种（带 RPG 属性、还有 1% 概率的闪光变种）。另外它的上下文管理也很野。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> 本篇分析持续追踪 Claude Code 的演进。**点 Star 获取更新**，新版本一拆解就通知你。
>
> 📬 **[在 Substack 上读 newsletter 版](https://neuzhou.substack.com/p/i-read-510000-lines-of-claude-codes)** —— 更短、更有观点、直接送到你邮箱。

## 一览

| 指标 | 数值 |
|--------|-------|
| Stars | 109,558（截至 2026 年 4 月；最初分析的是公开前泄露的 source map） |
| 语言 | TypeScript |
| 代码行数 | ~510K（1,903 个文件） |
| 框架 | Bun, React/Ink, Zod v4 |
| 许可证 | Proprietary（Anthropic） |
| 数据截止 | 2026 年 4 月 |

---

## 特征

| 维度 | 描述 |
|-----------|-------------|
| 架构 | 单文件 agentic loop（query.ts，1729 行），40+ 个工具通过 `buildTool()` 工厂以纯函数实现，基于 RWLock 的流式工具执行 |
| 代码组织 | 51 万行 TypeScript、1903 个文件、Bun 运行时带编译期特性开关宏、全程使用 Zod v4 schema |
| 安全方案 | 按工具设置权限模型、按信任级别划定作用域、进程执行走 seatbelt 沙箱 |
| 上下文策略 | 4 层级联：无损压缩对话、总结工具输出、截断旧轮次、丢弃最不相关的上下文 |
| 文档 | 内部文档覆盖特性开关、工具契约、上下文级联；内联的 Zod schema 充当活的 API 文档 |

## 目录

- [一览](#一览)
- [架构总览](#架构总览)
- [技术栈——为什么这么选](#技术栈为什么这么选)
- [大脑：Agentic Loop](#大脑agentic-loop)
- [核心创新：上下文管理——4 层手术式处理](#核心创新上下文管理4-层手术式处理)
- [流式工具执行](#流式工具执行为什么-claude-code-感觉这么快)
- [工具系统——40+ 个工具，零继承](#工具系统40-个工具零继承)
- [特性开关——编译期 + 运行时](#特性开关最好的工程)
- [多 Agent 协同](#多-agent-协同)
- [代码里挖到的未发布功能](#代码里挖到的未发布功能)
- [设计决策——"为什么"分析](#设计决策为什么分析)
- [值得偷走的东西](#值得偷走的东西)
- [限制与潜在问题](#限制与潜在问题)
- [与竞品的对比](#与竞品的对比)
- [跨项目对比](#跨项目对比)
- [关键收获](#关键收获)
- [钩子与彩蛋](#钩子与彩蛋)
- [源码是如何公开的](#源码是如何公开的)
- [验证日志](#验证日志)

---

## 架构

![架构总览](claude-code-1.png)

![架构](architecture.png)

---

## 技术栈——为什么这么选

| 选择 | 是什么 | 为什么（不显而易见的理由） |
|--------|------|-------------------|
| **Bun** | 运行时 | 冷启动比 Node 快 4-5 倍。但真正的原因是：编译期宏做特性开关。`feature()` 调用会变成死代码消除——未发布的功能物理上就不存在于二进制里。 |
| **React + Ink** | 终端 UI | 不是为了好看——是为了状态管理。多个并行 Agent、流式输出、用户打断、权限弹窗。React 的声明式模型比命令式 TUI 库更能驾驭这种复杂度。 |
| **TypeScript** | 语言 | 严格类型 + Zod v4 做运行时 schema 校验。每个工具输入在执行前都会先被校验。 |
| **不用类继承** | 架构 | 40+ 个工具，全部通过 `buildTool()` 实现为纯函数。组合优于继承。每个工具自包含：schema、权限、执行、UI 渲染、上下文摘要——全在一个文件里。 |

**没人谈的取舍：** Bun 的 npm 兼容性约 99%，而那 1% 意味着偶尔会遇到原生 addon 边缘情况。Ink 基本是一个单人项目（作者 Vadim Demedes），提交频率在下降。我猜 Anthropic 维护着一个内部 fork——这其实恰好说明了他们对掌控技术栈的执念。

---

## 大脑：Agentic Loop

整个 Agent 跑在一个文件里：`src/query.ts`，1729 行。

```
while (true) {
 ① 修剪上下文（4 层级联）
 ② 预取记忆 + 技能
 ③ 调用 Claude API（流式）
 ④ 收流的同时 → 检测 tool_use 块
 → 立刻开始执行工具（别等！）
 ⑤ 调用了工具？→ 追加结果 → 继续循环
 ⑥ 没调工具？→ 返回响应 → 退出
```

如果你在哪个 Agent 框架里见过"思考 → 行动 → 观察 → 重复"这个模式——就是这个，只是它到了生产级。Claude Code 展示的就是这个循环在 51 万行、带流式输出、并行工具执行和 4 层上下文级联加持下长什么样。

**为什么用 while(true) 而不是状态机？**

说实话，我觉得答案就是：这样更简单，而且他们就这样上线了。Agentic loop 本质是顺序执行的——模型发言 → 工具执行 → 模型再发言。90% 的时候只有两种状态："等模型"和"执行工具"。状态机只是加了点形式感，没加多少实质价值。

**代价：** 一个文件堆 1729 行，对一个这么核心的系统来说，这天然是个关注点集中地。这个文件管着输入处理、API 调用、流式解析、工具分发、错误恢复和上下文管理。任何横切改动都会牵动所有东西。团队大概会对这个文件的改动格外谨慎。（这种集中化模式在 Riel 的 *Object-Oriented Design Heuristics* 里有充分讨论——有意思的是，函数式代码也会出现这种现象，只不过发生在模块层面而不是类层面。）

如果下次架构评审由我主导，我会把它拆成三个模块：**对话编排器（conversation orchestrator）**、**工具分发器（tool dispatcher）** 和 **上下文管理器（context manager）**。保留这个循环，但让它变成一层薄薄的编排层。

---

## 核心创新：上下文管理——4 层手术式处理

![核心创新：上下文管理——4 层手术式处理](claude-code-2.png)

这是整个代码库里最复杂的部分——而且我认为也是最值得研究的。大多数 Agent 只用一套"摘要 + 截断"的招数。Claude Code 用了四种机制，级联式地叠加使用：

**设计原则：** 先无损，后有损。先局部，后全局。

第 1 层只移除无关消息——零信息失真。第 2 层在缓存层面隐藏 token，不改动内容。第 3 层开始压缩但保留结构。第 4 层是大招。

这套思路让我想起 MemGPT（Packer 等，2023），它借用了 OS 虚拟内存的隐喻——把上下文窗口当作"主存"、外部存储当作"磁盘"，需要时把信息换进换出。Claude Code 没有直接借用 OS 的类比，但那种分层降级的直觉是同一个：别一次性把东西全扔掉，对留下什么、丢掉什么要动手术刀。两个系统都把上下文当成一种需要管理的稀缺资源，而不是一个拿来就截断的缓冲区。

（题外话——大多数 Agent 用的滑动窗口，恰恰就是 MemGPT 反对的那套。它相当于一个内存紧张就直接杀掉最老进程的 OS。能用，但不算好。）

**我会补什么：** 在 L1 和 L2 之间加一层按注意力加权的"重要性评分"层。现在的 HISTORY_SNIP 大概用的是基于时间的启发式（删最老的）。但一条 20 轮之前、写着"永远别用框架 X"的消息，比一条 2 轮之前、写着"文件保存成功"的消息重要得多。重要性信号包括：后续轮次中的引用频率、用户显式约束、带文件路径或配置信息的工具结果。

**隐藏的挑战：** 压缩是不可逆、不透明的。经过 L3/L4 之后，模型并不知道自己压缩掉了什么。它没法说"我可能在这里丢了上下文"——它只会信心满满地基于手头的信息运行。这是任何压缩系统都固有的取舍，也是未来值得探索的方向：让 Agent 能在基于压缩上下文运行时主动发出信号。

---

## 流式工具执行——为什么 Claude Code 感觉这么快

![流式工具执行——为什么 Claude Code 感觉这么快](claude-code-3.png)

**关键设计：** 只读工具并行跑。写工具拿排它锁。结果按接收顺序缓冲。

这是一个**读写锁（RWLock）**模式——数据库从 1970 年代就用到现在的那种并发原语（Courtois 等，1971）。简单、可证明正确，但不是最优。有个微妙的点：如果一个工具被错误地标成只读、实际上却有副作用（比如一个会创建缓存文件的搜索工具），并行执行可能引发竞态条件。

另一个值得注意的边缘场景：两个读工具读同一个文件的不同部分，而中间有个外部进程改了这个文件（比如用户就在另一个终端跑了 `git pull`）。于是模型看到的是一个从未存在过的文件状态。Claude Code 务实得接受了这个取舍——窗口很小，而且模型下一轮会自我纠正。

---

## 工具系统——40+ 个工具，零继承

每个工具都是一个 `buildTool()` 工厂函数：

```typescript
ToolDefinition = {
 name // "bash"
 description // 让 Claude 理解何时该用它
 inputSchema // Zod v4 → 自动生成 JSON Schema
 call() // AsyncGenerator（流式结果）
 isReadOnly() // 能并行跑吗？
 getPermissions() // 用户需要批准什么？
 renderToolUse() // 终端展示用的 React 组件
 getToolUseSummary() // 给上下文管理用压缩版
}
```

**为什么这一套在 40 个工具下成立：** 工具之间几乎没有什么值得继承的共享行为。一个文件读取器和一个 bash 执行器的共同点，比你以为的要少得多。共享的关注点（校验、错误处理）由高阶函数来处理，而不是靠基类。

这里跟 Toolformer（Schick 等，2023）有个很有意思的平行对照，它证明 LLM 能学会 *什么时候* 调用工具，而不只是 *怎么* 调用。Claude Code 走了另一条路——不是靠自监督让模型学会工具的时机，而是每个工具都带一个 `description`，让 Claude 自己判断什么时候它相关。这是把同一个想法落地：LLM 当路由器，工具当专家模块。`buildTool()` 模式基本上就是"模块化专家路由"用工厂函数实现出来的样子。

**它可能往哪演化：** 到了 100+ 个工具、出现"工具家族"的时候（10 个数据库工具共享连接管理、事务处理、重试逻辑）。`buildTool()` 的样板代码会膨胀——70% 都是重复的管道配置。给工具家族做轻量级工具工厂（仍然是函数，不是类）会是自然而然的一步。

**BashTool——最复杂的一个：**
- 自动分类命令（搜索/读/写）
- macOS 上跑在 `sandbox-exec` 沙箱里
- 阻塞超过 15s 的命令：自动转到后台
- 大输出：存盘，模型拿到的是文件路径引用
- 内置 sed 命令解析器

---

## 特性开关——最好的工程

两层，每层各司其职：

### 编译期：死代码消除

```javascript
import { feature } from 'bun:bundle'

const voiceModule = feature('VOICE_MODE')
 ? require('./voice/index.js') // 存在于二进制中
 : null // 物理上消失了
```

不只是关掉——是**从二进制里删掉**。安全研究人员找不到不存在的东西。这就是为什么选 Bun 而不是 Node。

### 运行时：A/B 测试

```javascript
// 所有开关都以 "tengu_" 为前缀 - 日语里的天狗
// Claude Code 项目的内部代号
const enabled = checkStatsigFeatureGate_CACHED_MAY_BE_STALE(
 'tengu_streaming_tool_execution2'
)
```

从磁盘缓存读取、接受过期值、绝不在启动时阻塞。

### 研究的视角：消融测试

```javascript
if (feature('ABLATION_BASELINE')) {
 // 关闭：思考（thinking）、压实（compaction）、自动记忆、后台任务
 // 衡量：每个特性 ACTUALLY 到底贡献了什么？
}
```

这是一个在做产品的研究实验室，而不是一个做研究的商业产品公司。他们能量化每个特性的影响。大多数公司做不到——或者说懒得付这笔复杂度税。这里的直觉跟任何结构化反馈回路是一个道理：你得知道自己干的事到底有没有用。有的团队靠口头自省；Anthropic 靠消融开关。同一个直觉，不同的机制。

---

## 多 Agent 协同

![多 Agent 协同](claude-code-4.png)

Worker 不能创建 sub-worker——防止资源爆炸。三种后端：tmux pane、进程内、远程。

**对未来的一个想法：** 复杂任务受益于递归分解（"重构所有错误处理"→ 按模块拆成 worker → 按文件拆成 sub-worker）。加深度限制 + 全局 worker 预算可以增加灵活性——不过扁平模型也是个稳妥、保守、能稳定上线的选择。（MapReduce 论文（Dean & Ghemawat，2004）证明，哪怕是简单的两层扇出也够应付大多数并行工作了；Claude Code 的扁平模型基本就是去掉 Reduce 步骤的 MapReduce。）

---

## 代码里挖到的未发布功能

*（这些功能是在公开可得的 npm source map 里识别出来的。它们的存在并不代表未来的产品规划。）*

### 语音模式（代号：Amber Quartz）
整个 `src/voice/` 目录。只能在 Claude.ai OAuth 下工作。带一个总开关：`tengu_amber_quartz_disabled`。

### 桥接模式：远程桌面控制
`claude remote-control` 把你的本地环境变成 claude.ai 的远程终端。最多 32 个并发会话。JWT 认证 + 受信设备机制。

### Buddy：虚拟宠物系统

这部分让我看得一愣。

18 个物种。5 个稀有度档位（Common 60% → Legendary 1%）。RPG 属性：DEBUGGING、PATIENCE、CHAOS、WISDOM、SNARK。帽子（皇冠、高礼帽、螺旋桨帽、光环、巫师帽）。1% 概率的闪光变种。

所有物种名称都是十六进制编码的：
```javascript
const duck = String.fromCharCode(0x64,0x75,0x63,0x6b)
```

这 18 个物种：duck、goose、blob、cat、dragon、octopus、owl、penguin、turtle、snail、ghost、axolotl、capybara、cactus、robot、rabbit、mushroom、chonk。

有哪个 Anthropic 的人真金白银地投入了工程工时做这个。放在一个编码 Agent 里。太可爱了——这种创作型团队文化，会让一个代码库显得活生生的。无论它是提振士气的、是彩蛋文化、还是就是单纯的好玩，藏身在 51 万行生产 TypeScript 里，都显得动人又有点超现实。

---

## 设计决策——"为什么"分析

### 为什么不用状态机？

| 方案 | 优点 | 缺点 |
|----------|------|------|
| **while(true)** [yes] | 单文件、线性流程、容易原型验证 | 1729 行的中央枢纽，需要仔细测试，错误恢复需要上心 |
| 状态机 | 状态明确、迁移可测、错误状态清晰 | 前期设计成本高、代码更多 |
| Actor 模型 | 天然的并行性、状态隔离 | 复杂度最高，对顺序执行的 Agent 来说过重 |

Claude Code 选了最简单的方案，快速上线。逻辑集中是已知的取舍（1729 行的中央文件），而对一个需要快速迭代的团队来说，这种务实完全站得住脚。值得注意：Codex CLI 走了相反的赌注——一套蝶形队列对架构、清晰隔离——他们的代码库孤立看起来非常好推理；而 Claude Code 是为快速的功能迭代而优化的。

### 为什么函数式工具胜过类继承？

40 个工具时：函数赢。没有菱形继承问题、组合干净、测试起来毫不费力。
100+ 个工具、出现工具家族时：你需要轻量级工厂（仍然是函数）来削减样板代码。
500+ 个工具时：大概需要一个带动态加载的插件架构。

Claude Code 停在 40 个。在他们当下的规模上，这个决定是对的。

### 上下文级联 vs 滑动窗口 vs RAG

| 方案 | 优势 | 劣势 |
|----------|----------|----------|
| **4 层级联** [yes] | 感知重要性、渐进式降级 | 复杂、压缩质量不确定 |
| 滑动窗口 | 简单、可预测 | 信息均匀丢失——会丢掉关键的早期上下文 |
| RAG 检索 | "永远不忘记" | 检索相关性不保证、有额外延迟、维持会话连续性很差 |

对编码任务来说，**连续性比检索更重要**。你需要对当前任务流程有一致的理解，而不是对过往对话做关键词搜索。级联方案是正合适的。

---

## 跨项目对比

| 特性 | Claude Code | DeerFlow 2.0 | Goose | OpenClaw |
|---------|-------------|-------------|-------|----------|
| 语言 | TypeScript | Python + TS | Rust | TypeScript |
| 代码行数 | ~510K | ~180K | ~200K | ~50K（估算） |
| Agent Loop | 单个 1729 行文件 | LangGraph + 14 个中间件 | 基于扩展 | 事件驱动 |
| 上下文管理 | 4 层级联（手术式） | 摘要中间件 | 自动压实（80%） | 可配置压实 |
| 工具架构 | `buildTool()` 函数式（40+） | LangGraph tools | MCP 原生扩展 | MCP + Skills |
| 子 Agent | Workers（扁平、无嵌套） | ThreadPool（深度 1） | subagent_handler | 可配置 |
| 供应商锁定 | 仅 Anthropic | 任意（经 LangGraph） | 无（30+ 提供商） | 任意（经配置） |
| 特性开关 | 编译期（Bun）+ 运行时（GrowthBook） | 仅运行时 | Cargo features | 运行时配置 |
| 终端 UI | React + Ink | 无（Web UI） | Electron 桌面端 | 终端 + Web |
| 安全模型 | 沙箱 + 白名单 | 仅建议 | 5 检查器管线 | 命令审批 |
| 许可证 | Proprietary | MIT | Apache-2.0 | MIT |

Claude Code 是这四个里最复杂、也最有自己主见的——它从 UI 到 API 调用掌控了整个技术栈。代价是 Anthropic 锁定和一个专有许可证。DeerFlow 提供最多的中间件可扩展性，Goose 提供最广的提供商支持，OpenClaw 的体量最轻。

---

## 值得偷走的东西

### 1. 4 层上下文级联
先无损，后有损；先局部，后全局。大多数 Agent 做的是单次摘要或滑动窗口。Claude Code 的渐进式降级——手术式删除 → 缓存级隐藏 → 结构化归档 → 彻底压缩——每个阶段都保留最多信息。任何跑长任务空闲的 Agent 都能从这个模式受益。

```typescript
// 从 Claude Code 的上下文管理简化而来
async function manageContext(conversation: Message[]): Promise<Message[]> {
  // 第 1 层：无损——删掉后续轮次没引用到的消息
  conversation = historySnip(conversation);
  
  // 第 2 层：缓存级——隐藏 token 而不改内容
  conversation = microcompact(conversation);
  
  // 第 3 层：结构化归档——压缩旧轮次，保留结构
  if (tokenCount(conversation) > THRESHOLD_L3) {
    conversation = contextCollapse(conversation);
  }
  
  // 第 4 层：大招——完全摘要（有损，最后的手段）
  if (tokenCount(conversation) > THRESHOLD_L4) {
    conversation = await autocompact(conversation);
  }
  return conversation;
}
```

### 2. 基于 RWLock 的流式工具执行
在模型还在生成的时候就立刻执行只读工具。读工具并行跑；写工具拿排它锁。这带来的 UX 提速是真的，实现也很直接——就是个应用到工具分发上的读写锁模式。

```typescript
// 简化版 RWLock 用于工具执行
const toolLock = new RWLock();

async function executeTool(tool: Tool, input: unknown) {
  if (tool.isReadOnly()) {
    return toolLock.withReadLock(() => tool.call(input));  // parallel 并行
  } else {
    return toolLock.withWriteLock(() => tool.call(input)); // exclusive 排它
  }
}
```

### 3. `buildTool()` 工厂胜过继承
每个工具都是一个纯对象，schema、权限、执行、UI 渲染、上下文摘要——全部共存于一个文件。没有基类、没有继承链、没有注册仪式。在 40+ 个工具规模下，这比类层级更好扩展，因为工具之间共享的行为几乎为零。

```typescript
// 每个工具都遵循这个模式——不需要基类
const readFileTool = buildTool({
  name: "read_file",
  description: "Read contents of a file",
  inputSchema: z.object({ path: z.string() }),
  isReadOnly: () => true,
  call: async function*(input) { yield fs.readFileSync(input.path, "utf-8"); },
  renderToolUse: (props) => <FileReadView {...props} />,
  getToolUseSummary: (result) => `Read ${result.path} (${result.length} chars)`,
});
```

---

## 开放问题与取舍

1. **query.ts 作为中央枢纽** —— 1729 行处理一切。多人团队里合并冲突不断。相隔很远的代码段之间存在隐含的状态假设。拆成 orchestrator/dispatcher/context-manager 会是自然的演进方向，而当前结构明显适合快速上线。

2. **上下文压缩的透明度** —— 压缩之后，模型基于浓缩过的信息运行，却不知道浓缩掉了什么。它没法标出"我可能正在基于压缩上下文运行"。这会导致基于压缩状态的自信作答——这是个有意思的挑战，未来的 Agent 可以通过加"压缩感知"信号来解决。

3. **Worker 嵌套范围** —— 扁平 worker 模型把所有分解都交给主 Agent。"重构这个项目里所有错误处理"理想情况下应该分层级地分解。当前的模型是个稳妥的选择，能防止资源爆炸，而加入有界嵌套可能打开一些有意思的可能性。

4. **双套特性开关的认知负担** —— 编译期 Bun 宏 + 运行时 GrowthBook 开关。工程师得判断每个开关该进哪套系统。系统之间的迁移（渐进式灰度 → 永久）需要改代码 + 重新部署。两层都有的好处是明确的；协调成本就是这笔取舍。

---

## 与竞品的对比

### vs. Cursor
- **Cursor** = 增强 IDE（VSCode fork）。优势：实时编辑器集成、LSP 访问权、内联 diff。
- **Claude Code** = 独立的终端 Agent。优势：可组合（管道、SSH、CI/CD）、轻量、环境无关。
- 长期来看：两种范式各有优势。编辑器提供实时集成；Agent 覆盖整个开发管线。

### vs. LangChain 工具系统
- LangChain：通用型、支持任意 LLM、基于类的 `StructuredTool`。取舍：抽象层通过回调系统让调试变复杂。
- Claude Code：面向单模型优化、函数式、零抽象层。取舍：聚焦 Anthropic 生态。
- 如果你只需要 Claude：抄 Claude Code 的做法。如果你需要多模型：用 LiteLLM 做提供商抽象 + 自建工具系统。

---

## 关键收获

1. **上下文管理才是 THE 工程挑战** —— 不是提示词、不是模型。这套 4 层级联是 MemGPT 那套理念最完整的一个生产级实现。如果这份拆解你只能带走一件事，那就是：MemGPT 把理论搞对了，Claude Code 展示了把它上线是什么样的。

2. **边流式边执行胜过等完再执行** —— 在模型生成期间就开始执行工具。这个 UX 提升值得付出那份工程复杂度。

3. **函数式组合 > 继承（对工具系统而言）** —— 至少在 ~100 个工具以内如此。Toolformer 这条脉络指向 LLM 靠描述来选择工具，而 `buildTool()` 是那个想法在任何开源 Agent 代码库里最干净的一种实现。

4. **在生产里用研究的方法** —— 消融测试、量化特性影响。弄清楚每个特性到底贡献了什么。大多数团队做不到。最顶尖的团队会做。

5. **终端被低估了** —— React + Ink 能在 CLI 里做出复杂交互式 UI。别把自己困在 ncurses 时代的思维方式里。

---

## 钩子与彩蛋

**18 种十六进制编码名字的虚拟宠物物种。** `Buddy` 系统把物种名藏在 `String.fromCharCode()` 调用背后——duck、goose、blob、cat、dragon、octopus、owl、penguin、turtle、snail、ghost、axolotl、capybara、cactus、robot、rabbit、mushroom、chonk。RPG 属性（DEBUGGING、PATIENCE、CHAOS、WISDOM、SNARK）、5 个稀有度档位、1% 闪光变种、还有帽子。全塞在一个编码 Agent 里。

**KAIROS 自主模式。** 埋在特性开关里有一个叫 KAIROS 的模式，能启用完全自主运行——Agent 调用工具时不需要人类批准。这个名字不是随便起的：Kairos（καιρός）是希腊语里"正确时机"的概念。团队里有人有古典学背景。

**反蒸馏的假工具。** 源码里包含一些实际上什么都不干的工具定义——它们的存在的意义是：如果竞品想通过记录 Claude Code 的工具调用来蒸馏它的行为，这些假工具会污染训练数据。如果你看到某个调用听起来很像回事、但不在官方文档里，那可能就是一只诱饵金丝雀。

**`tengu_` 前缀。** 每一个运行时特性开关都以 `tengu_` 开头——日语里一种妖怪（天狗）的名字。它是 Claude Code 项目的内部代号。你会在每一个 `checkStatsigFeatureGate` 调用里找到它。

**`ABLATION_BASELINE` 模式。** 一个编译期开关，同时关闭思考、压实、自动记忆和后台任务。它不是调试工具——是研究方法论。他们能通过对比去掉它前后的性能，精确量化每个特性的贡献。

---

## 源码是如何公开的

npm publish 包含了 `.map` 文件 → `.map` 引用了一个 Cloudflare R2 上的源码 zip → R2 URL 没有访问控制。就这么简单。

**教训：**
- 在 package.json 里用白名单声明 `files`
- CI 加一步：检查发布的产物里有没有 `.map` 文件
- 源码归档 URL 需要认证
- 构建产物和源码访问控制应该分开管理

---

## 关于本项目的说明

**awesome-ai-anatomy** 逐个解剖重要 AI 项目的架构——一次一个项目。

- 架构图（Mermaid + 手绘风格）
- 设计决策分析（为什么，而不只是是什么）
- 取舍讨论
- 与竞品的对比

**下一个：** ByteDance DeerFlow、LangChain、Dify

---

## 验证日志

<details>
<summary>事实核查日志（点击展开）</summary>

| 声明 | 验证方法 | 结果 |
|-------|-------------------|--------|
| 109,558 stars | GitHub API（`/repos/anthropics/claude-code`） | [yes] 已验证 |
| 18,175 forks | GitHub API | [yes] 已验证 |
| 约 51 万行 TypeScript | 源码分析中报告（1,903 个文件） | [yes] 与 source map 分析一致 |
| 语言：TypeScript | source map 内容 + npm 包 | [yes] 已验证（GitHub 上 wrapper 脚本显示为 Shell） |
| 许可证：Proprietary | 无 OSS 许可证文件；Anthropic 服务条款 | [yes] 已验证 |
| 首次提交 2025-02-22 | GitHub API `created_at` | [yes] 已验证 |
| 最新发布 v2.1.92 | GitHub API `/releases/latest` | [yes] 已验证（2026-04-04） |
| `query.ts` 共 1729 行 | source map 分析 | [yes] 多个独立分析均有此报告 |
| 40+ 个工具 | 源码中的 `buildTool()` 实例 | [yes] 与源码分析一致 |
| 18 种虚拟宠物物种 | source map 中的 Buddy 系统 | [yes] 已验证（duck 到 chonk） |
| 4 层上下文管理 | 源码分析（HISTORY_SNIP、Microcompact、CONTEXT_COLLAPSE、Autocompact） | [yes] 已验证 |
| Bun 运行时 | `package.json` + source map | [yes] 已验证 |
| React + Ink TUI | source map 中的依赖 | [yes] 已验证 |
| 特性开关：`tengu_` 前缀 | 源码中的运行时 gate 调用 | [yes] 已验证 |

</details>

---

*Analysis by [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy)*
*Based on publicly reported source analysis. All code copyright Anthropic. No source code is hosted in this repository.*
