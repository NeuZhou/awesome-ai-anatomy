# MemPalace：9000 行 Python、30000 颗星，外加一位女演员

<a href="README.md">English</a>

> 《生化危机》的女主角和一位开发者，开源了一个带隐喻层的 ChromaDB 封装。四天之后它就拿到了 30K 星，还有一群疯狂用 README 里的声明做压力测试的社区。这个 4 层记忆栈是货真价实的好设计。AAAK 很有野心但仍在演进中。基准数据是真的——前提是你得把那些小字脚注读完。

## 一览（At a Glance）

| 指标 | 数值 |
|--------|-------|
| Stars | 30,078 |
| Forks | 3,820 |
| Language | Python |
| Framework | ChromaDB（向量存储）、SQLite（知识图谱）、MCP（工具服务） |
| Lines of Code | 7,625（核心 `mempalace/`）、15,534（全部 Python，含 tests/benchmarks） |
| License | MIT |
| First Commit | 2026-04-05 |
| Version | 3.0.14 |
| Creators | Milla Jovovich + Ben Sigman |
| Data as of | April 9, 2026 |

MemPalace 是一个 AI 记忆系统：把逐字记录的对话文本存进 ChromaDB，用空间隐喻（wing 翼、room 房间、hall 大厅、tunnel 隧道、closet 收纳、drawer 抽屉）来组织，并对外暴露 19 个 MCP 工具给 Claude Code / 任何兼容 MCP 的客户端。它还自带 AAAK——一种有损的缩写方言，社区已经证明它在小规模场景下并不能省 token，反而让基准分数倒退了 12.4 分。发布四天后，作者们发布了更正声明。那条更正声明，是这个仓库里最诚实的东西。

---

## 特性（Characteristics）

| 维度 | 描述 |
|-----------|-------------|
| Architecture | 4 层记忆栈（身份→核心事实→按主题召回→全量搜索），ChromaDB 宫殿隐喻，含 wing/room/hall/tunnel/closet/drawer |
| Code Organization | 15.5K 行 Python，分布在 25 个文件，19 个 MCP 工具，类型注解是未来可改进的方向，一个才 4 天大的项目已经跑到 3.0.14 版 |
| Security Approach | hooks 里的 shell 注入（issue #110）——SESSION_ID 有文本净化（sanitization）的机会，MCP 工具参数的输入校验是未来需要加固的方向 |
| Context Strategy | 分层加载：约 600 token 的唤醒成本（identity + essential facts）、按需的主题范围召回、只在必要时做全量 ChromaDB 搜索 |
| Documentation | 4 月 7 日的更正说明，承认了错误的 AAAK token 计数和误导性的基准数据，通过 MCP status 工具响应实现自动教学 |

## 架构（Architecture）

![Architecture](architecture.png)

<details>
<summary>Mermaid 源码（点击展开）</summary>

```mermaid
graph TD
    subgraph Ingest["Ingestion Layer"]
        CLI["cli.py\n(460 lines)"]
        Onboard["onboarding.py\n(398 lines)"]
        Miner["miner.py\n(558 lines)\nProject files"]
        ConvoMiner["convo_miner.py\n(336 lines)\nChat exports"]
        Splitter["split_mega_files.py\n(252 lines)"]
    end

    subgraph Storage["Storage (ChromaDB)"]
        Collection["mempalace_drawers\n(ChromaDB collection)"]
        KG["knowledge_graph.py\n(338 lines)\nSQLite temporal triples"]
    end

    subgraph MemoryStack["4-Layer Memory Stack (layers.py, 415 lines)"]
        L0["L0: Identity\n~100 tokens\nAlways loaded"]
        L1["L1: Essential Story\n~500-800 tokens\nTop drawers by importance"]
        L2["L2: On-Demand\n~200-500 tokens per call\nWing/room filtered"]
        L3["L3: Deep Search\nUnlimited\nFull semantic search"]
    end

    subgraph Access["Access Layer"]
        MCP["mcp_server.py\n(718 lines)\n19 MCP tools"]
        Search["searcher.py\n(126 lines)\nChromaDB.query()"]
        AAAK["dialect.py\n(952 lines)\nLossy abbreviation"]
        Graph["palace_graph.py\n(191 lines)\nRoom navigation"]
    end

    subgraph Hooks["Claude Code Hooks"]
        SaveHook["mempal_save_hook.sh\nEvery 15 messages"]
        PreCompact["mempal_precompact_hook.sh\nBefore compaction"]
    end

    subgraph Entities["Entity System"]
        Detector["entity_detector.py\n(759 lines)"]
        Registry["entity_registry.py\n(561 lines)"]
    end

    CLI --> Miner
    CLI --> ConvoMiner
    CLI --> Onboard
    Splitter --> ConvoMiner
    Miner --> Collection
    ConvoMiner --> Collection
    Onboard --> Registry
    Detector --> Registry

    L0 --> |"identity.txt"| L0
    L1 --> Collection
    L2 --> Collection
    L3 --> Search --> Collection

    MCP --> MemoryStack
    MCP --> KG
    MCP --> Graph
    MCP --> AAAK

    Hooks --> MCP
```

</details>

架构分了三层：最上面是数据摄入（ingest），中间是 ChromaDB + SQLite，再往下是用于检索的 4 层记忆栈。所有东西都汇入同一个 ChromaDB collection（`mempalace_drawers`）。MCP server 坐在最顶上，把整个系统暴露成 19 个工具。

最重要的设计决策是：**逐字存储，结构化检索。** 文件按原样放进 drawer，摄入阶段不调用任何 LLM 做摘要。结构化（wing、room、hall、tunnel）提供的是检索优势——而不是抽取或改写。这正好跟 Mem0（用 LLM 抽取事实）和 Letta/MemGPT（用 LLM 管理记忆编辑）相反。

**关键文件：**
- `mempalace/layers.py` - 4 层栈（415 行）。这是核心思想。
- `mempalace/mcp_server.py` - MCP server，含 19 个工具（718 行）。这是集成面。
- `mempalace/dialect.py` - AAAK 方言（952 行）。这是争议点。
- `mempalace/searcher.py` - 搜索实现（126 行）。本质就是带 metadata 过滤的 `ChromaDB.query()`。

---

## 核心创新（Core Innovation）

### 4 层记忆栈

这才是真正的产品。不是 AAAK，不是宫殿隐喻，而是分层加载策略。

| 层 | 它做什么 | Token 成本 | 何时触发 |
|-------|-------------|------------|------|
| **L0 - Identity** | 读取 `~/.mempalace/identity.txt` | ~100 tokens | 每次会话 |
| **L1 - Essential Story** | 按重要性取前 15 个 drawer，按 room 分组，硬上限 3,200 字符 | ~500-800 tokens | 每次会话 |
| **L2 - On-Demand** | 按 wing/room 过滤的 `col.get()` - 每次调用最多 10 个 drawer | ~200-500 每次调用 | 当某个主题被提起时 |
| **L3 - Deep Search** | 带语义搜索 + 可选 wing/room where 条件的 `col.query()` | 无限制 | 显式搜索 |

唤醒成本：L0 + L1 = 约 600-900 tokens。这样能空出 95%+ 的上下文给真正的对话。

`MemoryStack` 类用 42 行就把这一切串起来了：

```python
stack = MemoryStack()
print(stack.wake_up())                # L0 + L1 (~600-900 tokens)
print(stack.recall(wing="my_app"))     # L2 on-demand
print(stack.search("pricing change"))  # L3 deep search
```

这是好设计。它的洞见在于：大多数 AI 会话只需要身份 + 关键事实（便宜），偶尔才需要深度检索（昂贵）。想一来就把所有东西全部加载——也就是 Letta/MemGPT 的做法——会把上下文浪费在那些你可能永远都不会引用的东西上。MemPalace 的分层加载更接近操作系统的内存管理方式：热数据进缓存、温数据按需换入、冷数据躺在磁盘上。

L1 层会按 `importance` 这个 metadata 字段给 drawer 排序（1-5 分制，取不到就默认 3），取前 15 个，按 room 分组，每个截断到 200 字符，总数硬上限 3,200 字符。这纯粹是启发式——没有 LLM 来评判重要性——但当它在每次会话启动时都要跑一遍，"便宜且通常正确"就是比"昂贵且稍微更正确"更划算。

### "+34% 宫殿加成"（诚实版）

README 声称宫殿结构带来"+34% 检索提升"。它的真实含义是这样的：

```
Search all drawers (no filter):     60.9%  R@10
Search within wing:                 73.1%  (+12%)
Search wing + hall:                 84.8%  (+24%)
Search wing + room:                 94.8%  (+34%)
```

这就是 ChromaDB 的 `where` 子句带着 metadata 过滤。本质是 `col.query(where={"wing": "my_app"})`。说白了……就是 metadata 过滤。任何向量数据库都支持这个。这个提升确实是真的——把搜索范围圈到向量的一个子集确实能提升精确度——但它并不是什么新颖的检索机制。它只是加了一层隐喻的数据库索引而已。

隐喻本身才是贡献所在。Wing 和 room 给了用户（以及 AI）一个直观的方式来圈定搜索范围。"在 driftwood 翼的 auth 房间里搜"比"应用 where 子句 wing=driftwood AND room=auth-migration"要好推理得多。检索的数学是标准的。创新在 UX 层。

---

## 它到底怎么工作（How It Actually Works）

### 摄入：Miner + ConvoMiner

两条摄入路径，同一个目的地：

**`miner.py`（558 行）** - 项目文件摄入。遍历目录，跳过标准忽略目录（`.git`、`node_modules` 等），读取可读扩展名（`.py`、`.md`、`.js` 等）的文件，切成 800 字符的块（重叠 100 字符），给每块做哈希来去重，然后连同 metadata（source_file、wing、room、timestamp）一起存进 ChromaDB。

**`convo_miner.py`（336 行）** - 对话摄入。同样的目的地，不同的分块方式：不用固定大小分块，而是按对话交换对（一条人类消息 + 一条 AI 回复 = 一个 drawer）来分块。如果找不到 `>` 引用标记，就回退到按段落分块。通过 `normalize.py`（284 行）把 5 种聊天格式（Claude Code、ChatGPT、Slack、通用）统一规范化。

两个 miner 在插入前都会对块做哈希以避免重复。摄入阶段不调用任何 LLM。room/wing 的分配来自项目目录下的 YAML 配置（`mempalace.yaml`），而不是靠内容分类。

### 搜索：126 行 ChromaDB

`searcher.py` 是项目里最简单的文件。它的核心长这样：

```python
results = col.query(
    query_texts=[query],
    n_results=n_results,
    include=["documents", "metadatas", "distances"],
)
if where:
    kwargs["where"] = where
```

就这些。语义搜索是 ChromaDB 的默认 embedding + 余弦相似度。所谓"宫殿加成"就是按 wing/room metadata 过滤的 `where` 子句。默认模式下没有重排序、没有查询扩展、也没有多阶段检索。（那个 100% 的基准分数用了一个可选的 Haiku reranker，但它只存在于基准脚本里，不在产品代码里。）

### AAAK 方言：952 行争议

AAAK 是一套基于正则的缩写系统。它把实体名替换成 3 字母代码（`Alice` → `ALC`），用星号标记情绪（`*warm*`、`*fierce*`），并用竖线分隔的字段来表达结构。

格式如下：

```
FILE_NUM|PRIMARY_ENTITY|DATE|TITLE
ZID:ENTITIES|topic_keywords|"key_quote"|WEIGHT|EMOTIONS|FLAGS
T:ZID<->ZID|label
ARC:emotion->emotion->emotion
```

问题在于——社区在发布后几个小时内就发现了：

1. **token 计数是错的。** README 用的是 `len(text)//3` 而不是真正的 tokenizer。真实计数：一段英文样本是 66 个 token，而 AAAK 版本是 73 个 token。在小规模下，AAAK 反而*更费*。

2. **"30x 无损压缩"是胡扯。** AAAK 按定义就是有损的——它会截断句子、把名字替换成代码。"lossless（无损）"这个词是错的。30x 这个数字也从来没被复现过。

3. **基准倒退。** 在 LongMemEval 上，AAAK 模式得分 84.2% R@5，而原始模式是 96.6%。头条数字来自原始模式。AAAK 让检索*更差*了。

AAAK 的理论依据：在非常大的宫殿里，数千个会话都提到同样的实体时，3 字母代码就能摊平成本。如果"Alice"出现了 500 次，把它替换成"ALC"能省大约 1,500 tokens。但在那种规模下你反正也在用 L3 搜索、只加载相关块，所以每个块的节省就变得微不足道了。

值得肯定的是，作者们于 4 月 7 日（发布两天后）发布了更正声明，把这些全认了。README 里那条更正说明，直白得让人耳目一新。

### 知识图谱：SQLite 时间三元组

`knowledge_graph.py`（338 行）是一个存在 SQLite 里的时间实体-关系图。两张表：`entities`（id、name、type、properties）和 `triples`（subject、predicate、object、valid_from、valid_to、confidence、source）。

时间有效性是最有意思的部分。Triples 带 `valid_from` 和 `valid_to` 字段，所以你就能问"一月份关于 Kai 的事实是什么？"事实可以被作废：

```python
kg.invalidate("Kai", "works_on", "Orion", ended="2026-03-01")
```

这样一来，当前查询会跳过它，历史查询仍然能找到它。

这块跟 Zep 的 Graphiti（Neo4j、云端、$25/mo）是竞品。同样的思路——带时间界定的实体关系——但用的是 SQLite 而不是图数据库。对于 10K 实体以下的规模，SQLite 完全够用。到企业级规模，你就得换别的东西了。但"免费且本地化"是个很硬的卖点。

### MCP Server：19 个工具

`mcp_server.py`（718 行）通过 MCP 把整个宫殿暴露出来：

**Read（7 个工具）：** status、list_wings、list_rooms、get_taxonomy、search、check_duplicate、get_aaak_spec

**Write（2 个工具）：** add_drawer、delete_drawer

**Knowledge Graph（5 个工具）：** kg_query、kg_add、kg_invalidate、kg_timeline、kg_stats

**Navigation（3 个工具）：** traverse、find_tunnels、graph_stats

**Agent Diary（2 个工具）：** diary_write、diary_read

`status` 工具在首次调用时会自动传授 AAAK 规范和一套"记忆协议"（5 步指令）。这很聪明——AI 通过调工具来学习系统，而不是去读 README。

### Hooks：自动保存与 PreCompact

两个用于集成 Claude Code 的 shell 脚本：

**`mempal_save_hook.sh`** - 在 Claude Code 的 `Stop` 事件时触发。统计 transcript 里的人类消息数。每 15 条消息，它就阻止 AI 停下来，并叫它把关键主题保存进宫殿。用 `stop_hook_active` 标记来防止死循环（阻止 → AI 保存 → 尝试停止 → hook 看到保存循环 → 放行）。

**`mempal_precompact_hook.sh`** - 在上下文压缩之前触发。总是阻止。它让 AI 在上下文窗口缩小之前把*所有东西*都保存下来。这是安全网。

**shell 注入的修复机会（issue #110）：** 在 `mempal_precompact_hook.sh` 里，`SESSION_ID` 从 JSON 中被提取出来，却在净化（sanitization）之前就使用了——把 save hook 里那套 `tr -cd` 净化逻辑用上去就能补上这个漏洞。

---

## 结论（The Verdict）

MemPalace 的价值浓缩在一个文件里：`layers.py`。这个 4 层记忆栈——唤醒时加载身份 + 核心事实、按需做主题召回、必要时做全量搜索——是每个 AI 记忆系统都该考虑的模式。这是正确的抽象：唤醒便宜，昂贵的搜索只在触发时才发生。

剩下的是一锅好坏参半的扎实组件。带 metadata 过滤的 ChromaDB 存储工作良好、直接了当。知识图谱是时间三元组一个不错的 SQLite 实现。MCP server 是一个干净的工具面。实体系统（1,320 行）做得很彻底——随着时间推移做做精简，能减少维护面积。

AAAK 是一个还在寻找立足之地的野心实验——952 行基于正则的缩写系统，在小规模下还没证明自己的价值，也许当宫殿长大了它会发光。4 月 7 日的更正说明表明这个团队诚实又响应迅速，这对于一个项目的未来是很好的信号。

那个星数——四天 30K——反映的是 Milla Jovovich 的影响力已经超出了普通开发者渠道。在把星数当作质量信号去校准的时候，这是个值得注意的语境；同时也意味着这个项目有着异常广泛的潜在贡献者群。

我会用它吗？分层加载模式——会，任何 agent 记忆系统都值得采用。带 wing/room metadata 的 ChromaDB 存储直接了当、运行良好。AAAK 还在成熟中。等净化修复落地之后，hooks 就很扎实了。

---

## 跨项目对比（Cross-Project Comparison）

| 特性 | MemPalace | OpenHands (Condenser) | Claude Code | Letta/MemGPT | Goose |
|---------|-----------|----------------------|-------------|--------------|-------|
| Language | Python | Python | TypeScript | Python | Rust |
| Storage Backend | ChromaDB | In-memory event stream | Local files | Postgres + pgvector | SQLite |
| Context Strategy | 4 层栈（按需加载） | 10 段 condenser 流水线（满了就压缩） | 4 层压缩 | 基于编辑的记忆（LLM 管理块） | 自动压缩 + 配对摘要 |
| LLM During Ingest | None | N/A | N/A | Yes（决定编辑什么） | N/A |
| LLM During Retrieval | None（原始模式），可选 Haiku 重排 | 可选（LLM condensers） | Yes（用于摘要） | Yes（总是） | Yes（用于摘要） |
| Wake-up Cost | ~600-900 tokens | 压缩前的全部历史 | 加载近期上下文 | 加载核心块 + 召回块 | 加载近期历史 |
| Benchmark | 96.6% LongMemEval R@5（原始模式） | N/A | N/A | ~90% LocOMO | N/A |
| Cost | Free | Free | API costs | API costs | API costs |
| Privacy | 完全本地 | Docker 沙箱 | 本地 | 云端或自托管 | 本地 |
| Temporal Queries | Yes（SQLite KG） | No | No | No | No |
| Security | hooks 里的 shell 注入 | 3 层安全系统 | 权限白名单 | 标准认证 | 5-inspector 流水线 |

哲学上的分野：**MemPalace 什么都存、有选择地检索。** OpenHands 什么都存、*有选择地压缩*。Letta/MemGPT 用 LLM *就地编辑*记忆块。Claude Code 溢出时压缩。

MemPalace 的做法最便宜（摄入和默认检索都不碰 LLM），也保留了最多的信息（逐字文本）。代价是搜索质量完全取决于 ChromaDB 的 embedding + metadata 过滤——默认路径里没有智能重排或上下文检索。OpenHands 的 condenser 流水线更精巧但也更贵。Letta 的做法把"记住什么"的控制权交给 LLM，这很强大，但也引入了"由 LLM 决定什么重要"的问题——而这是 MemPalace 明确回避的。

时间知识图谱（带有效性窗口的 SQLite 三元组）在这些项目里是独一份。没有一个会追踪事实*在什么时候*为真。对"一月份我们关于 auth 做了什么决定？"这种用例来说，这很重要。

---

## 值得借鉴的东西（Stuff Worth Stealing）

### 1. 分层加载模式

用便宜的身份 + 核心事实唤醒（约 600 tokens）。按需加载主题上下文。只在显式需要时做全量搜索。这是会话作用域 AI 记忆的正确抽象。

```python
class MemoryStack:
    def wake_up(self, wing=None) -> str:       # L0 + L1, ~600 tokens
    def recall(self, wing=None, room=None):     # L2, on-demand
    def search(self, query, wing=None):          # L3, expensive
```

我愿意为任何 agent 记忆系统偷走这个接口。关键的洞见：大多数会话只需要身份 + 顶层事实。深度检索是例外，不是常态。

### 2. 通过 Status 工具自动教学

MCP 的 `status` 工具会在它的响应里返回 AAAK 规范和一套 5 步"记忆协议"。AI 通过调用一个工具来学习系统，而不是去读文档，也不用把指令烘焙进 system prompt。

```python
PALACE_PROTOCOL = """IMPORTANT - MemPalace Memory Protocol:
1. ON WAKE-UP: Call mempalace_status to load palace overview + AAAK spec.
2. BEFORE RESPONDING about any person, project, or past event: call mempalace_search FIRST.
...
```

这是个好模式——把工具响应当成运行时文档。

### 3. PreCompact Hook 策略

阻止上下文压缩来强制做一次"保存所有东西"这种思路，简单又正确。压缩一旦触发，你就会丢掉详细上下文。拦截那个时刻把所有有价值的状态倒出来，是任何带压缩的 agent 系统都该有的安全网。

### 4. SQLite 里的时间知识图谱

带时间边界的三元组 + 作废机制：

```python
kg.add_triple("Max", "does", "swimming", valid_from="2025-01-01")
kg.invalidate("Max", "does", "swimming", ended="2026-03-01")
kg.query_entity("Max", as_of="2026-01-15")  # finds swimming
kg.query_entity("Max", as_of="2026-04-01")  # doesn't
```

对大多数 AI 记忆用例（< 10K 实体）来说，SQLite 比 Neo4j 是正确的选择。零基础设施、零成本、速度够快。

---

## 花絮与彩蛋（Hooks & Easter Eggs）

**女演员这个角度是真的。** Milla Jovovich（《生化危机》里的 Alice、《第五元素》里的 Leeloo）被列为第一作者。GitHub 账号是 `milla-jovovich`。Ben Sigman 看起来是技术上的联合创作者。这不是一个玩票项目——代码真实且可用——但它的星数增速确实有一部分是名人放大效应。

**4 月 7 日的更正说明是 README 里最好的部分。** 发布两天后，作者们发布了一份详细的自我检讨，承认自己哪里错了：token 计数、压缩声明、基准的框架、矛盾检测。他们还点名感谢了发现问题的那几位社区成员。开源就该是这个样子。

**AAAK 的情绪代码。** 这套方言有 20 个情绪标记（`vul=vulnerability`、`joy=joy`、`fear=fear`、`raw=raw_honesty`、`convict=conviction`、`passion=quiet_passion`）。系统是为个人/情感记忆设计的，而不只是代码和技术决策。引导流程会问工作/个人/混合模式。

**一个 4 天大的项目，跑着 v3.0.14 的版本。** `pyproject.toml` 写的版本是 3.0.14。首次提交是 4 月 5 日。这个……版本号走得可真快。要么有一段私有历史，要么他们直接从 v3.0.0 起步。

**通过 JSON 配置的专家 agent。** `~/.mempalace/agents/` 目录里放着专家 agent 的 JSON 文件（reviewer、architect、ops）。每个都有自己的 wing 和 diary。README 拿这个去对标 Letta 的 $20-200/mo 定价。实际上，它就是带命名空间的 ChromaDB 存储 + 一个日记追加工具。

**ChromaDB 是唯一真正的依赖。** `pyproject.toml` 只列了 `chromadb>=0.5.0,<0.7` 和 `pyyaml>=6.0`。就这些。没有 langchain、没有 llama-index、没有 torch。整个系统就是 ChromaDB + SQLite + Python 标准库。这是一个被低估的设计选择——依赖越少，破坏性升级就越少。

---

<details>
<summary>事实核查日志（点击展开）</summary>

| 声明 | 验证方式 | 结果 |
|-------|-------------------|--------|
| 30,078 stars | Pre-research notes (GitHub API) | Verified |
| 3,820 forks | Pre-research notes (GitHub API) | Verified |
| First commit 2026-04-05 | Pre-research notes (GitHub API) | Verified |
| 7,625 lines in mempalace/ | `Get-Content *.py \| Measure-Object -Line` on all 24 .py files | Verified（各文件计数之和） |
| 15,534 total Python lines | Recursive line count on all .py files in repo | Verified |
| layers.py: 415 lines | `Get-Content layers.py \| Measure-Object -Line` | Verified |
| dialect.py: 952 lines | `Get-Content dialect.py \| Measure-Object -Line` | Verified |
| searcher.py: 126 lines | `Get-Content searcher.py \| Measure-Object -Line` | Verified |
| mcp_server.py: 718 lines | `Get-Content mcp_server.py \| Measure-Object -Line` | Verified |
| miner.py: 558 lines | `Get-Content miner.py \| Measure-Object -Line` | Verified |
| knowledge_graph.py: 338 lines | `Get-Content knowledge_graph.py \| Measure-Object -Line` | Verified |
| entity_detector.py: 759 lines | `Get-Content entity_detector.py \| Measure-Object -Line` | Verified |
| entity_registry.py: 561 lines | `Get-Content entity_registry.py \| Measure-Object -Line` | Verified |
| 19 MCP tools | `Select-String "def tool_" mcp_server.py \| Measure-Object` → 19 | Verified |
| 4-layer stack (L0-L3) | Read layers.py classes: Layer0, Layer1, Layer2, Layer3, MemoryStack | Verified |
| L1 MAX_DRAWERS=15, MAX_CHARS=3200 | Read Layer1 class constants | Verified |
| Chunk size 800, overlap 100 | Read miner.py constants | Verified |
| AAAK 84.2% vs raw 96.6% | Read README.md April 7 correction note | Verified（作者声明） |
| "+34% palace boost" is where-clause filtering | Read searcher.py: `kwargs["where"] = where` | Verified |
| Shell injection in hooks | Read mempal_precompact_hook.sh: SESSION_ID used before sanitization | Verified |
| Save hook uses SESSION_ID sanitization (tr) | Read mempal_save_hook.sh line 70 | Verified |
| PreCompact hook sanitization opportunity | Read mempal_precompact_hook.sh: tr -cd call not yet applied | Verified |
| Version 3.0.14 | Read pyproject.toml and version.py | Verified |
| License MIT | Read LICENSE file and pyproject.toml | Verified |
| ChromaDB + PyYAML only dependencies | Read pyproject.toml dependencies | Verified |
| Tests: 1,114 lines | Line count on tests/*.py | Verified |
| KG tables: entities and triples | Read knowledge_graph.py CREATE TABLE statements | Verified |
| Temporal validity (valid_from/valid_to) | Read knowledge_graph.py triples schema | Verified |
| 20 emotion codes in AAAK | Read dialect.py EMOTION_CODES dict | Verified (20+ mapped codes) |
| SAVE_INTERVAL=15 | Read mempal_save_hook.sh line 60 | Verified |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) - source-level teardowns of how production AI systems actually work. This teardown was produced using GitNexus for structural analysis combined with manual source code review for architectural judgment.*
