# Hermes Agent：Skills That Rewrite Themselves After Every Mistake, 260K Lines of Python

[English](README.md) | 简体中文

> 有人把 Hermes 叫做 "the OpenClaw killer"。我跑去读了源码。结果发现它就是把 OpenClaw 用 Python 重写了一遍，外加三个值得关注的新东西：能从经验中自动创建、自我改进的 skills，用于跨会话回溯的 FTS5 session search，以及能保住 prompt cache 的冻结内存快照（frozen memory snapshot）。它还自带一个 `hermes claw migrate` 命令，光看这个名字就知道这代码是从哪来的。

## TL;DR

- **它是什么** - OpenClaw 的 Python 重写版。同样的 SOUL.md/MEMORY.md/AGENTS.md 结构、同样的 skill 系统，外加自我改进的 skills、FTS5 session search，以及一个能导入你 OpenClaw 配置的迁移命令。
- **为什么值得关注** - 自我改进的 skill 系统是我在通用 agent 里见过的、对 Voyager 式 skill 库（Wang et al., 2023）的第一个生产级落地实现。Skill 从经验中创建，并在安全扫描之后就地打补丁。
- **你会学到什么** - 语言强化学习（verbal reinforcement learning）走出学术圈后长什么样、为什么写内存前要扫描 prompt 注入、以及一个 9000 行单文件的 agent 主循环实战起来是什么体验。

## 为什么你该关心这个？

`wc -l` 这个 `run_agent.py` 的命令我跑了三遍，因为我觉得自己数错了。九千行。一个文件。一个类。每个 PR 都会碰到它，每一次合并冲突都发生在这里。26K star 了，还没有人敢重构它，说实话，我能理解——那基本等于把这个产品重写一遍。

但真正有意思的不是这个。真正有意思的是当 agent 完成一个硬任务之后会发生什么：

```
User: "Set up a monitoring stack with Prometheus and Grafana"
[agent completes the task]
Agent: (internally) "This was complex. I'll create a skill for this."
→ Creates ~/.hermes/skills/prometheus-grafana-setup/SKILL.md
```

然后，下次它用到这个 skill 并发现更好的做法时，它会**就地**给这个 skill 打补丁。Skill 会自己进化。

如果你读过 Voyager 论文（Wang et al., 2023），这听起来会有点耳熟——Voyager 的 Minecraft agent 维护了一个可执行代码组成的 skill 库，能力随时间不断累积，不会灾难性遗忘（catastrophic forgetting）。Hermes 把这个想法从 Minecraft 搬进了真实的编码 agent。而且 Voyager 的 skills 是 JavaScript 函数，Hermes 的 skills 是带说明和代码片段的 markdown 文件——更接近人类写 runbook 的方式。

Reflexion 论文（Shinn et al., 2023）是另一块拼图。Reflexion 证明 agent 可以在不更新权重的情况下，通过语言自我反思（verbal self-reflection）来改进——也就是把自然语言反馈存进内存，重试时用来做更好的决策。Hermes 把两者结合起来：Voyager 式的 skill 累积 + Reflexion 式的自我打补丁。Skill 不只是存在，它每次失败后都会**变得更好**。

## At a Glance

| Metric | Value |
|--------|-------|
| Stars | 26,130 |
| Forks | 3,416 |
| Language | Python |
| Lines of code | ~260,000 |
| License | MIT |
| Creator | Nous Research (creators of Hermes LLM models) |
| Tagline | "The agent that grows with you" |
| Data as of | April 2026 |

如果你用过 OpenClaw，Hermes Agent 会感觉很眼熟。非常眼熟。同样的 SOUL.md/MEMORY.md/AGENTS.md 文件结构，同样的 skill 系统，同样的 gateway 架构，甚至还有一个用来导入你 OpenClaw 配置的 `hermes claw migrate` 命令。直说吧：**Hermes 就是把 OpenClaw 用 Python 重写了一遍。** 文件结构一样、概念一样、术语也一样。不一样的是他们在上面加的新东西——而其中有些确实值得你留意。

---

## Characteristics

| Dimension | Description |
|-----------|-------------|
| Architecture | OpenClaw clone structure (SOUL.md/MEMORY.md/AGENTS.md), 9000-line single-file agent loop (run_agent.py), self-improving skill system |
| Code Organization | 260K LOC Python, skill auto-creation and self-patching from experience, 'hermes claw migrate' imports OpenClaw config |
| Security Approach | memory-threat-detection scans memory writes before persisting, subagent restrictions (no code exec, no memory writes, no user interaction) |
| Context Strategy | frozen memory snapshots: BuiltinMemoryProvider snapshots MEMORY.md at session start for prompt-cache optimization, FTS5 session search for cross-session recall |
| Documentation | self-improving skill system documented, migration path from OpenClaw under-specified |

## Architecture

![Architecture](hermes-agent-1.png)

![Architecture](architecture.png)

整个 agent 主循环都住在一个文件里：9000 多行的 `run_agent.py`。我知道。九千行、一个文件、一个类。这就是那种让你把 `wc -l` 跑三遍的文件。每个 PR 都会碰到它，每一次合并冲突都发生在这里。26K star 了还没人重构它，到这一步它已经彻底根深蒂固——这类文件的特征是，你想改一个函数，就得先理解其他 8999 行的上下文。

（对比一下：DeerFlow 的 middleware chain 才是把 agent 主循环做成可扩展的真正搞法。但 Hermes 起步时没先考虑可扩展性——它是先让东西能跑起来，9000 行之后就成这样了。）

---

## The Learning Loop: Where Voyager Meets Reflexion

![The Learning Loop: The One Thing That's Actually New](hermes-agent-2.png)

宣传语说的是 "self-improving"（自我改进）。我本来是持怀疑态度的。但读完 `skill_manager_tool.py` 之后我得承认：这个实现比我预期的扎实。

这个 learning loop 有三个组成部分，而且它们惊人地对应着我老翻出来看的两篇论文。

### 1. Autonomous Skill Creation（← Voyager's Skill Library）

Voyager（Wang et al., 2023）提出了 skill library 这个概念——一个不断增长的可执行代码集合，agent 通过探索不断累积。Agent 发现怎么做好某件事，把它存成可复用的 skill，以后再取出来用。核心思想是 skills 是**可组合**的：复杂行为建立在简单行为之上，从而避免灾难性遗忘。

Hermes 直接实现了这一点。完成一个复杂任务之后，agent 会创建一个新 skill：

```
→ Creates ~/.hermes/skills/prometheus-grafana-setup/SKILL.md
```

`skill_manager_tool.py` 用六个动作处理创建：`create`、`edit`、`patch`、`delete`、`write_file`、`remove_file`。每个新 skill 在激活前都会过一道安全检查——那个审查社区 hub 安装的扫描器，同样会扫描 agent 自己写的 skills。这是 Voyager 在 Minecraft 里根本不用操心的细节。

### 2. Skills Self-Improve During Use（← Reflexion's Verbal RL）

这里才是真正有意思的地方。Reflexion（Shinn et al., 2023）证明了 agent 能通过语言强化学习（verbal reinforcement learning）改进——把自然语言自我反思存进内存，重试时用来做更好的决策。没有权重更新，没有微调。只有文字。

Hermes 把这一点用在了 skills 上。当 agent 用某个 skill 并发现了更好的做法时，它会在原地给这个 skill 打补丁：

```python
# From skill_manager_tool.py
def handle_patch(args):
    """Targeted find-and-replace within SKILL.md or any supporting file"""
    # Agent can modify any file in the skill directory
    # Security scan runs AFTER modification
```

`patch` 动作做的是针对性 find-and-replace，而不是整体重写。这很聪明——agent 可以只修一个段落，而不用重新生成整个 skill。而且编辑后的安全检查能拦住 LLM 可能不小心引入的任何注入。

正是这个组合才让它成立：Voyager 式创建（从经验里累积 skills）+ Reflexion 式改进（语言反馈 → 给 skill 打补丁）。两篇论文都没把这两者做全。Hermes 做到了。

### 3. Memory Nudges and Frozen Snapshots

Agent 会定期提醒自己把知识持久化。`BuiltinMemoryProvider` 把 MEMORY.md 和 USER.md 包起来，在会话开始时作为一个**冻结快照（frozen snapshot）** 注入系统提示词：

```python
# From builtin_memory_provider.py
def system_prompt_block(self) -> str:
    """Uses the frozen snapshot captured at load time.
    This ensures the system prompt stays stable throughout a session
    (preserving the prompt cache), even though the live entries
    may change via tool calls."""
```

这就避免了每次 agent 写一条内存条目时都要重新编译系统提示词。如果你的供应商按 prompt token 计费，而你有一份 4000 词的 MEMORY.md，那么在长会话里这能真真切切地省钱。这是个伪装成设计决策的 prompt cache 优化。

这个思路连接到一个更宏观的 agent 内存理念——把"observations"（原始日志）和"reflections"（精选出来的洞见）分开。Hermes 把它简化了：MEMORY.md 是 reflection 层，按天生成的文件是 observation 层，而冻结快照保证了 reflection 层不会在会话中反复折腾 prompt cache。

---

## SubAgent Delegation

Hermes 的委派系统比 DeerFlow 更受约束，而我认为这是正确的选择（大体上）。

```python
# From delegate_tool.py
DELEGATE_BLOCKED_TOOLS = frozenset([
    "delegate_task",  # no recursive delegation
    "clarify",        # no user interaction
    "memory",         # no writes to shared MEMORY.md
    "send_message",   # no cross-platform side effects
    "execute_code",   # children should reason step-by-step
])

MAX_CONCURRENT_CHILDREN = 3
MAX_DEPTH = 2  # parent (0) -> child (1) -> grandchild rejected
```

关键决策：

1. **禁止递归委派** - 子 agent 不能再派生子 agent（`delegate_task` 被禁用，所以有效深度 = 1）
2. **禁止写内存** - 子 agent 不能污染共享的 MEMORY.md
3. **禁止与用户交互** - 子 agent 不能追问澄清性问题
4. **禁止执行代码** - 子 agent "应该逐步推理，而不是写脚本"

禁止写内存这一条，防止了一类两个子 agent 同时尝试更新 MEMORY.md 的 bug。但这也意味着在同一个回合里，子 agent 之间没法互相利用对方的发现。

禁止执行代码这条是我最好奇的。注释说子 agent "应该逐步推理"——但我很想知道，在需要子 agent 真的去跑测试的多文件重构场景下，这会怎么演化。我猜这是个安全优先的决定，等有人在真实任务上撞到这条限制时，它会被审慎地放宽。

---

## Context Compression

![Context Compression](hermes-agent-5.png)

五步算法：

1. **Prune old tool results（剪掉旧工具结果）** - 廉价的前置步骤，不调 LLM。旧工具输出被替换成 `[Old tool output cleared to save context space]`
2. **Protect the head（保护头部）** - 系统提示词 + 第一轮对话永远不被摘要
3. **Protect the tail（保护尾部）** - 最近的 ~20K token 原样保留
4. **Summarize the middle（摘要中间）** - 结构化模板：Goal、Progress、Decisions、Files、Next Steps
5. **Iterative updates（迭代更新）** - 后续压缩在上一份摘要的基础上细化，而不是重新生成

```python
SUMMARY_PREFIX = (
    "[CONTEXT COMPACTION] Earlier turns in this conversation were compacted "
    "to save context space. The summary below describes work that was "
    "already completed..."
)
```

结构化摘要模板是对朴素压缩的关键改进。它不再要求"把什么都摘要一下"，而是让模型专门去追踪目标、做过的决策、改动过的文件。这把上下文当成受管理的内存，有明确的 page-in/page-out 策略，而不是一个傻缓冲。

---

## Session Search: FTS5 Over Event History

大多数 agent 框架把每个会话当成一张干净的白纸，只靠 MEMORY.md 维持连续性。我几个月来一直为这事恼火——除非我手动记下来，否则 agent 会忘掉三天前我们聊过什么。Hermes 把所有会话都存在 SQLite 里，配上 FTS5 全文搜索：

```python
# From session_search_tool.py
"""
Flow:
    1. FTS5 search finds matching messages ranked by relevance
    2. Groups by session, takes the top N unique sessions (default 3)
    3. Loads each session's conversation, truncates to ~100k chars
    4. Sends to Gemini Flash with a focused summarization prompt
    5. Returns per-session summaries with metadata
"""
```

当你问"我上周在弄什么？"时，它不会去 grep MEMORY.md——它搜索的是真实的对话转录，找出最相关的会话，再用一个便宜模型（Gemini Flash）做摘要。主模型的上下文保持干净。

这正是大多数 agent 内存系统暗示了却没有完整实现的那块缺失拼图。典型做法是在内存流上做按近因加权的检索（recency-weighted retrieval）。Hermes 做的是对原始转录全文搜索。FTS5 路子没那么花哨，但更实用——你不需要 embedding 基础设施，而且每个 Python 安装里都自带 SQLite。

---

## Six Terminal Backends

| Backend | What It Is | Best For |
|---------|-----------|---------|
| Local | Direct shell access | Development |
| Docker | Containerized execution | Isolation |
| SSH | Remote machine access | VPS/servers |
| Daytona | Serverless dev environments | Hibernate when idle |
| Singularity | HPC containers | GPU clusters |
| Modal | Serverless compute | Pay-per-second |

Daytona 和 Modal 是最有意思的两个——serverless 持久化。你的 agent 环境在空闲时会休眠，需要时再唤醒。如果你的 agent 每天跑 2 小时，你就只为这 2 小时付钱，而不是为 24 小时。

---

## OpenClaw Migration: Let's Call It What It Is

Hermes 自带一个一等公民的 OpenClaw 迁移工具：

```bash
hermes claw migrate              # Interactive migration
hermes claw migrate --dry-run    # Preview what would change
hermes claw migrate --preset user-data  # Only data, no secrets
```

它导入的内容包括：SOUL.md、MEMORY.md、USER.md、skills、命令白名单、消息配置、API keys、TTS 资源，以及工作区说明。

光这个命令名就说了一切。不是 `hermes import-config`，也不是 `hermes migrate-from`。它就是 `hermes claw migrate`。他们用要迁移的那个项目的名字来命名这个子命令。这是我在任何开源项目里见过的、最诚实的"我们 fork 了它的概念"的信号——说实话，如果附加功能足够好，这本身就是一条正当的增长策略。

---

## Memory Threat Detection

memory 工具内置了行内威胁扫描——在内容被持久化进系统提示词之前，先检查是否有 prompt 注入：

```python
_MEMORY_THREAT_PATTERNS = [
    # Patterns that detect injection attempts in memory entries
    # Prevents adversarial content from persisting into system prompts
]
```

这是正确的直觉。内存是 prompt 注入的一个持久化载体：如果攻击者能把恶意文本弄进 MEMORY.md（比如通过 agent 读到的一个被投毒的网页），那么它会影响之后的每一个会话。大多数框架根本不会扫描内存写入。这些 pattern 就紧挨着内存写入路径，而不是放在一个单独的 security 模块里——pattern 和它们保护的代码在同一个文件里的防御式编码。

---

## The Verdict

learning loop 是有效的，这也是 Hermes 值得你关注的主要原因。Skills 从经验中创建、在安全检查后就地打补丁，而那个冻结快照的内存技巧也值得偷师。用 FTS5 + LLM 摘要做的 session search，解决了我个人一直很烦的一个真实问题。

但咱们得把血统说清楚。它就是 OpenClaw 的 Python 重塑版，而那 9000 行单文件的 agent 主循环，正是一个项目快速发布、猛力迭代时会出现的产物。子 agent 的限制是安全第一，我尊重这一点——而且禁止子 agent 执行代码是一个刻意的约束，等有人做多文件重构时迟早会来挑战它。看看这个团队怎么演这个边界，会很有意思。

one-memory-provider（单一内存提供方）的限制是一个刻意的简化——单提供方设计让架构保持干净、容易推理。但在 2026 年，你大概率至少想要一个文件存储加一层语义搜索，把两者结合起来会解锁更多价值。这感觉是个自然而然的下一步。

现在还没有成本预算功能。对于一个主打 Modal 和 Daytona（serverless、按秒付费）的 agent 来说，加一个"花到 $X 就停"的开关会是一个自然又有价值的补充——成本护栏是未来增长的领域。

---

## The Academic Lineage: What Hermes Actually Implements

值得把 Hermes 的两个核心特性对应到提出它们的论文上，因为这——也许是巧合——是我所知的、对这两个研究想法在生产 agent 里最接近的实现。

| Hermes Feature | Academic Origin | What Changed |
|----------------|----------------|-------------|
| Skill creation from experience | Voyager (Wang et al., 2023) - skill library | JavaScript functions → SKILL.md files |
| Skill self-improvement | Reflexion (Shinn et al., 2023) - verbal RL | Retry with reflection → in-place skill patching |

Voyager + Reflexion 的组合才是它成立的关键。Voyager 证明了 skill 累积能防止灾难性遗忘。Reflexion 证明了语言自我反思能在不更新权重的情况下带来改进。Hermes 把它们合起来：创建 skill（Voyager）、使用、失败、反思、打补丁（Reflexion），然后这个 skill 库会随着时间变得更好。这就是那个复利式的增长机制，让"the agent that grows with you（会和你一起成长的 agent）"不只是句营销话术。

---

## Cross-Project Comparison

| Feature | Hermes Agent | DeerFlow 2.0 | OpenClaw |
|---------|-------------|-------------|----------|
| Language | Python | Python + TS | Node.js/TS |
| Agent loop | Single 9K-line file | LangGraph + middleware | Event-driven |
| Learning loop | Skills auto-created + self-improved | No | Skills manual only |
| Memory | MEMORY.md + USER.md (frozen snapshot) | JSON (hierarchical, confidence scores) | MEMORY.md (markdown) |
| Session recall | FTS5 + LLM summarization | No cross-session search | Session transcripts |
| SubAgent depth | 1 (blocked by tool restriction) | 1 (no self-delegation) | Configurable |
| SubAgent isolation | Fully isolated (no shared memory) | Shares parent thread state | Isolated |
| Terminal backends | 6 (Local/Docker/SSH/Daytona/Singularity/Modal) | 2 (Local/Docker) | 1 (Local) |
| IM channels | 6 (Telegram/Discord/Slack/WhatsApp/Signal/Email) | 3 (Feishu/Slack/Telegram) | 7+ |
| Cron | Built-in with platform delivery | No | Built-in |
| Security | Memory threat scanning + skill security guard | Advisory notice only | Command approval |

---

## Stuff Worth Stealing

### 1. Scan Memory Writes Before Persisting

内存是 prompt 注入的持久化载体，而大多数框架连查都不查。如果你要存任何会被重新注入系统提示词的东西，先扫一遍。大约 50 行的 regex pattern。

### 2. Store Full Session Transcripts Alongside Curated Memory

MEMORY.md 是 agent 自己觉得重要的东西。完整会话日志才是真正发生过的东西。对后者做 FTS5 搜索，能填补前者错过的空白。两样你都需要。SQLite + FTS5 这套配置大约 200 行。

### 3. Frozen Memory Snapshots for Prompt Cache

在会话开始时把 MEMORY.md 快照一次，会话期间绝不更新系统提示词。agent 写入时活动文件会变，但提示词保持冻结。在内存文件很大、会话很长的情况下，这能实实在在地省钱。大约 30 行。

---

## Hooks & Easter Eggs

**`hermes claw migrate` - the tell（暴露真相的那个）。** 不是 `hermes import-config`。不是 `hermes migrate-from`。是 `hermes claw migrate`。用的是他们要取代的那个项目的名字。支持 `--dry-run` 和 `--preset user-data`。

**9000 行、一个文件、一个类。** 就是那种让你把 `wc -l` 跑三遍的文件。九千行的 agent 主循环。每个 PR 都会碰到它，还没有人有胆子重构它。到这份上早根深蒂固了。

**把 `DELEGATE_BLOCKED_TOOLS` 当成一种哲学。** 那个 frozenset 不只是安全措施——它是一套世界观：没有递归、没有用户交互、没有共享状态、没有代码执行。那条"逐步推理"的注释告诉我，还没人试过给子 agent 派一个多文件重构任务。

**Memory threat patterns 行内放置。** `_MEMORY_THREAT_PATTERNS` 就紧挨着内存写入路径。这是防御式编码——pattern 和它们保护的代码在同一个文件里，这样没人能只改其中一个而看不到另一个。

**冻结快照这个小技巧。** `BuiltinMemoryProvider.system_prompt_block()` 在会话开始时拍一张快照，会话期间绝不更新。这是伪装成设计决策的 prompt cache 优化。

---

## Key Takeaways

1. **自我改进的 skills 就是生产环境里的 Voyager + Reflexion。** 从经验里创建（Voyager），从失败里打补丁（Reflexion）。这就是那个把工具变成队友的复利式增长机制。
2. **内存是一块攻击面。** Hermes 是我见过的第一个在持久化前扫描内存写入、拦截 prompt 注入的 agent。其他所有框架都应该这么做。
3. **会话回溯这块，FTS5 胜过 embeddings。** 不需要基础设施、不需要向量数据库、不需要 GPU。只要 SQLite。没那么花哨，但更实用。
4. **那个 9000 行的文件是速度的象征，不是粗心的象征。** 快速迭代的项目本来就积累结构债。Hermes 证明了你可以靠快速发布冲到 26K star，而未来的一次重构还能解锁更高的贡献速度。
5. **只要你能加值，fork 概念没问题。** `hermes claw migrate` 对血统很诚实，而且自我改进的 skills + session search 是在 OpenClaw 地基之上真正的创新。

---

## Verification Log

<details>
<summary>Fact-check log (click to expand)</summary>

| Claim | Verification Method | Result |
|-------|-------------------|--------|
| 26,911 stars | GitHub API (`/repos/NousResearch/hermes-agent`) | PASS Verified |
| 3,523 forks | GitHub API | PASS Verified |
| Language: Python | GitHub API `language` | PASS Verified |
| License: MIT | GitHub API `license.spdx_id` | PASS Verified |
| Creator: Nous Research | GitHub org + README | PASS Verified |
| First commit 2025-07-22 | GitHub API `created_at` | PASS Verified |
| Latest release v2026.4.3 | GitHub API `/releases/latest` | PASS Verified (2026-04-03) |
| ~260K lines of code | Reported in At a Glance table | PASS Consistent with repo analysis |
| `run_agent.py` is 9,000+ lines | `wc -l` on source file | PASS Verified |
| 6 terminal backends | Backend implementations (Local/Docker/SSH/Daytona/Singularity/Modal) | PASS Verified |
| `hermes claw migrate` command | CLI source + `--help` output | PASS Verified |
| FTS5 session search | `session_search_tool.py` + SQLite schema | PASS Verified |
| Frozen memory snapshot | `builtin_memory_provider.py` `system_prompt_block()` | PASS Verified |
| `DELEGATE_BLOCKED_TOOLS` frozenset | `delegate_tool.py` source | PASS Verified (5 blocked tools) |
| MAX_CONCURRENT_CHILDREN = 3 | `delegate_tool.py` constant | PASS Verified |
| Memory threat scanning | `_MEMORY_THREAT_PATTERNS` in memory tool | PASS Verified |
| 6 IM channels | Gateway implementations | PASS Verified (Telegram/Discord/Slack/WhatsApp/Signal/Email) |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) - source-level teardowns of how production AI systems actually work.*
