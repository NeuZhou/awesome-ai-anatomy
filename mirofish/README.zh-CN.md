# MiroFish：在 5 万星的模拟引擎里，"集体智慧"到底意味着什么

<a href="README.md">English</a>

> 我原本以为会看到一个精巧的集体智慧（collective intelligence）算法——粒子群、蚁群，或者至少某种进化计算变体。克隆仓库、读代码。结果核心预测能力完全跑在 LLM 角色扮演 + 社交媒体模拟上。这个发现让我重新思考 "collective intelligence" 在 2026 年意味着什么——而我对他们把这套思路产品化得如此到位，是真的服气。

## 概览

| 指标 | 值 |
|--------|-------|
| Stars | 50,223 |
| Forks | 7,385 |
| 语言 | Python（后端）+ Vue.js（前端） |
| 框架 | Flask + OASIS (camel-ai) + Zep Cloud |
| 代码行数 | ~38,800（Python 20,025 + Vue/JS 18,790） |
| 许可证 | AGPL-3.0 |
| 首次提交 | 2025-11-26（仓库创建） |
| 最近提交 | 2026-04-02 |
| 数据截至 | 2026 年 4 月 |

用大白话说 MiroFish 是干嘛的：你喂给它一份文档（新闻稿、政策草案、小说章节），它用 LLM 抽取其中的人物和机构，为每个角色生成一个"社交账号人设"，把这些 LLM 驱动的 agent 扔进模拟的 Twitter/Reddit 环境里互动 N 轮，最后把互动日志汇编成一份"未来预测报告"。

---

## 特点

| 维度 | 描述 |
|-----------|-------------|
| 架构 | Vue.js 向导式 UI → Flask API → 5+ 步 LLM 调用链（本体→人设→模拟配置→agent 行为→报告），核心模拟交给 OASIS (camel-ai) |
| 代码组织 | 38.8K 行（20K Python + 18.8K Vue/JS），60 个源文件，backend/app/services/ 每个流水线阶段一个文件 |
| 安全策略 | 上传输入清洗和认证层是未来需要加固的方向，内置 `open` 的 monkey-patch 强制 Windows 上使用 UTF-8 |
| 上下文策略 | 无状态模拟流水线，每次运行相互独立——上下文交给 OASIS 处理 |
| 文档 | README 主打 'collective intelligence' 叙事，模拟方法论文档还有成长空间 |

## 架构

![Architecture](mirofish-1.png)

![Architecture](architecture.png)

MiroFish 的架构分三层：最外层是 Vite 打包的 Vue.js 分步向导 UI，中间层是 Flask API，底层是一连串 LLM 调用。

项目的"核心引擎"并不在 MiroFish 自己的代码里。真正的 agent 社交模拟由 OASIS（来自 camel-ai 团队）负责。MiroFish 在 OASIS 之上包了一层自动化——一条"文档到模拟"的流水线。流水线里至少有 5 个独立的 LLM 调用点：本体生成、人设生成、模拟配置生成、模拟过程中的 agent 行为决策、以及报告生成。每一步都是一次或多次 LLM API 请求。跑一次完整模拟不会便宜。

不过文件结构很干净。`backend/app/services/` 每个流水线阶段一个文件，`backend/scripts/` 放着 OASIS 模拟启动脚本。前后端完全分离，通过 REST API 通信。

**值得参考的文件：**
- `backend/run.py` — Flask 应用入口
- `backend/app/services/graph_builder.py` — Zep 知识图谱构建
- `backend/app/services/simulation_runner.py` — OASIS 模拟运行管理器（最长文件，700+ 行）
- `backend/app/services/report_agent.py` — ReACT 报告生成（最复杂文件，1400+ 行）
- `backend/scripts/run_parallel_simulation.py` — 双平台并行模拟脚本（900+ 行）

---

## 核心创新

MiroFish 的核心卖点不是算法创新，而是**把 LLM 驱动的多 agent 社交模拟打包成一个端到端的"预测"产品**。它的工程贡献在于：把"上传文档 → 抽取实体 → 生成人设 → 配置模拟 → 跑模拟 → 生成报告"整条链路串成一个流程，而以前这需要大量手工操作。

最有趣的设计是人设生成阶段的"二次检索"机制：

```python
# From backend/app/services/oasis_profile_generator.py:283
def _search_zep_for_entity(self, entity: EntityNode) -> Dict[str, Any]:
 """
 Use Zep graph hybrid search to retrieve rich entity information
 """
 comprehensive_query = t('progress.zepSearchQuery', name=entity_name)
 
 def search_edges():
 """Search edges (facts/relationships) - with retry"""
 return self.zep_client.graph.search(
 query=comprehensive_query,
 graph_id=self.graph_id,
 limit=30,
 scope="edges",
 reranker="rrf"
 )
 
 def search_nodes():
 """Search nodes (entity summaries) - with retry"""
 return self.zep_client.graph.search(
 query=comprehensive_query,
 graph_id=self.graph_id,
 limit=20,
 scope="nodes",
 reranker="rrf"
 )
 
 # Parallel execution of edges and nodes search
 with concurrent.futures.ThreadPoolExecutor(max_workers=2) as executor:
 edge_future = executor.submit(search_edges)
 node_future = executor.submit(search_nodes)
```

在给每个实体生成人设之前，它会并行向 Zep 的图谱搜索 API 查询相关的 "edges"（事实关系）和 "nodes"（实体摘要），然后把检索到的上下文塞进 LLM 提示词里。这意味着生成的人设不是凭空捏造的——背后有图谱数据支撑。务实的手法。

另一个值得一提的设计是 ReportAgent 的 ReACT 循环——它要求 LLM 每章至少调用工具 3 次、至多 5 次，并且主动追踪哪些工具还没用：

```python
# From backend/app/services/report_agent.py:695
# Build unused tools hint
unused_tools = all_tools - used_tools
unused_hint = ""
if unused_tools and tool_calls_count < self.MAX_TOOL_CALLS_PER_SECTION:
 unused_hint = REACT_UNUSED_TOOLS_HINT.format(
 unused_list="ã€€".join(unused_tools)
 )
```

这种"强制多次调工具"的策略在原生 ReACT 之上额外加了一层约束——它防止 LLM 只用一种检索方式就草草收工。

---

## 实际是怎么运作的

### 从文档到 Agent：人设生成流水线

![From Document to Agent: the Profile Generation Pipeline](mirofish-2.png)

这条流水线里几个设计决策值得聊聊：

本体阶段硬编码了"恰好 10 种实体类型，最后 2 种必须是充当兜底的 Person 和 Organization"。看起来死板，但考虑到 Zep API 把自定义类型数量封顶在 10 个，这是在 API 约束下务实的选择。

人设生成区分了"单个实体"和"群体/机构实体"两套提示词模板。单个实体会拿到年龄、性别、MBTI、口头禅；机构实体拿到的是"账号定位、说话风格、禁忌话题"。这个区分是必要的——一个大学的官方账号不该有 MBTI 人格。

生成过程支持实时写文件（每生成一个人设就保存一次）。当要生成 20+ 个 agent 时，这能让前端实时显示进度，代价是频繁的文件 I/O。

### 双平台并行模拟

![Dual-Platform Parallel Simulation](mirofish-3.png)

模拟是怎么跑的：Flask 后端 spawn 一个子进程跑 `run_parallel_simulation.py`，它用 `asyncio.gather` 并行启动 Twitter 和 Reddit 两个平台的模拟。每个平台维护自己的 SQLite 数据库，记录所有 agent 的行动。

时间模拟设计硬编码了中国式的每日活跃规律（午夜到凌晨 5 点活跃度 0.05，晚上 7 点到 10 点活跃度 1.5）。虽然 README 号称支持"预测一切"，但这个默认配置明显是为中国舆情场景打造的。

一个有意思的细节：在 Windows 上，模拟脚本 monkey-patch 了内置的 `open()` 函数，强制所有未显式指定编码的文件操作都使用 UTF-8：

```python
# From backend/scripts/run_parallel_simulation.py:30
import builtins
_original_open = builtins.open

def _utf8_open(file, mode='r', buffering=-1, encoding=None, errors=None, 
 newline=None, closefd=True, opener=None):
 if encoding is None and 'b' not in mode:
 encoding = 'utf-8'
 return _original_open(file, mode, buffering, encoding, errors, 
 newline, closefd, opener)

builtins.open = _utf8_open
```

粗暴但有效。这说明他们在 Windows 上被编码问题坑过，而且 OASIS 库本身也处理不好编码。

### 访谈系统：模拟结束后的 agent 对话

模拟结束后，MiroFish 并没有关停环境，而是进入"等待指令"模式——通过文件系统 IPC 接收访谈请求（`ipc_commands/` 和 `ipc_responses/` 目录里的 JSON 文件）。前端可以向任意 agent 提问，agent 会结合自己在两个平台上的上下文来回答。

这个 IPC 设计很直白——每 0.5 秒轮询一次 JSON 文件，没有 WebSocket 也没有消息队列。小规模下运行良好；如果是高频交互，升级到内存消息总线会是自然演进的方向。

---

## 结论

MiroFish 做了件有真实工程价值的事：它把"LLM 多 agent 社交模拟"从学术实验代码变成了可用的交互式 Web 产品。5 步向导的 UX 设计降低了门槛——从上传文档到看到报告全自动完成，零编码要求。ReportAgent 的 ReACT 模式配合强制多工具调用，确保生成的报告有数据支撑而不是纯编造。双平台并行模拟和模拟后访谈都体现了真正的产品思维。

"集体智慧"这个框架很有野心——也发人深省。这里没有经典的集体智慧算法（没有粒子群、没有蚁群、没有进化计算、也没有对涌现机制做数学建模）。取而代之的是，"集体智慧"= "多个 LLM agent 按照各自人设在模拟社交平台上发帖互动"。所有"智能"都来自底层 LLM 的能力。"涌现"就是 LLM 读到其他 agent 的帖子然后做出符合角色设定的回应。这是对"集体智慧"在 LLM 时代能意味着什么的一次全新重构。OASIS（来自 camel-ai 团队）才是真正的模拟引擎——MiroFish 自己的代码负责编排和封装，把它变成一个可用的产品。

项目里代码质量参差不齐。`report_agent.py` 单个文件 1400+ 行，混着日志类、数据类、提示词常量、ReACT 循环逻辑和报告管理——它承担了太多重活。`simulation_runner.py` 在众多类方法之间维护着复杂的状态。相比之下，`ontology_generator.py` 和 `graph_builder.py` 就干净、架构清晰得多。测试覆盖是成长空间——`backend/scripts/test_profile_format.py` 从文件名看像个"测试"，但实际是个格式校验脚本。

再说那 5 万颗星的增速：这个项目 2025 年 11 月创建，到 2026 年 4 月就有 5 万 stars，代码量却相当精简（我克隆的浅历史里只有一个提交）。仓库只有 60 个源文件，总行数不到 4 万，前后端 Vue 组件和 Python 差不多对半。这个代码体量配上 5 万 stars 很惊人——通常一个 5 万 star 的项目会积累出更深的代码和社区贡献。显然这个理念引起了共鸣："预测一切"是个极具吸引力的愿景，LLM 社交模拟这套叙事踩准了人们对基于 agent 建模的真实兴趣。star 数反映了理念的共鸣，而代码也在愿景背后交付了一个能跑的产品。

再说预测准确性：MiroFish 的 README 号称能做"金融预测"和"政治新闻预测"，而展示的 demo 是"高校舆情模拟"和"红楼梦结局推演"——这些创意应用展示了平台的多面性。正式的预测准确率评估、基准测试以及对真实事件的回测，会大大强化"预测"这个招牌，而这套验证基础设施感觉是项目顺理成章的下一步里程碑。

我会用这个项目吗？如果目标是把控"场景推演"（注意：不是"预测"）——探索"如果 X 事件发生，各方可能会怎么反应"——那 MiroFish 提供了一个扎实的框架。如果是要支撑带置信度的决策，那输出本质上是 LLM 的创意写作而不是统计推断，相应地调整预期是值得知道的。

---

## 跨项目对比

| 特性 | MiroFish | Deer-Flow | Claude Code |
|---------|----------|-----------|-------------|
| 语言 | Python + Vue.js | Python | TypeScript |
| 核心能力 | LLM 多 agent 社交模拟 | Deep Research 多 agent 协作 | AI 辅助编程 |
| Agent 数量 | 数十到数百并行 | 5-6 个固定角色 | 单 agent |
| LLM 调用密度 | 极高（每个 agent、每轮、1 次调用） | 高（研究过程中多次调用） | 高（每次交互） |
| 外部依赖 | Zep Cloud + OASIS | LangGraph | Anthropic API |
| 核心：自研 vs 借用 | OASIS（借用） | LangGraph（借用） | 自研 |
| 测试覆盖 | 待加强 | 有 | 有 |
| 可复现性 | 低（LLM 输出随机） | 中 | 高 |

MiroFish 在这份对比里的独特位置：它可能是唯一一个让 LLM agent"在模拟社交平台上自由互动"的产品化项目。Deer-Flow 的 agent 通过结构化研究流程协作，Claude Code 的 agent 在编程语境里协助，而 MiroFish 让 agent 像真人一样发帖、评论、转发、关注。这个方向有真实的研究价值——而如果能从"模拟"跨越到经过验证的"预测"，会更有说服力。

---

## 值得偷师的点

**1. 双平台并行模拟的日志架构**

每个平台的行动日志写入独立的 `actions.jsonl` 文件，监控线程通过记录文件位置做增量读取。这个设计避开了跨进程共享状态的复杂度：

```python
# From backend/app/services/simulation_runner.py:317
# Read Twitter action log
if os.path.exists(twitter_actions_log):
 twitter_position = cls._read_action_log(
 twitter_actions_log, twitter_position, state, "twitter"
 )
```

简单、可靠、可恢复。如果模拟中途崩溃，重启会从上次的文件位置接着跑。

**2. 强制多工具检索的 ReACT 策略**

ReportAgent 不只是实现了一个 ReACT 循环——它还把"最少 3 次工具调用"和"未用工具提醒"作为约束加进去。这种"逼着 agent 探索多个信息来源"的做法可以直接移植到任何 RAG+Agent 系统：

```python
# From backend/app/services/report_agent.py:636
if tool_calls_count < min_tool_calls:
 unused_tools = all_tools - used_tools
 unused_hint = (
 f"(These tools haven't been used yet, try them: {', '.join(unused_tools)})"
 ) if unused_tools else ""
```

**3. 实体到 agent 的类型区分策略**

`OasisProfileGenerator` 维护了 `INDIVIDUAL_ENTITY_TYPES` 和 `GROUP_ENTITY_TYPES` 两个列表，对不同类型使用不同的提示词模板。这种"先分类、再分别处理"的模式适用于任何需要批量处理异构数据的 LLM 应用。

---

## 钩子与彩蛋

中文版 README 标题翻译过来是"简单通用的集体智慧引擎——预测一切"，但代码里默认的事件配置示例用的是高校舆情场景（`Student`、`Professor`、`University`）。默认的 agent 活跃规律也是完全围绕中国时区的作息来设计的。这说明尽管主打"通用"，实际开发和测试都聚焦在中国舆情场景上。

致谢部分提到"MiroFish 得到了盛大集团（Shanda Group）的战略支持和孵化"。一个盛大背书的项目在做舆情模拟/预测工具——商业角度不难看懂。

代码里的 `builtins.open` monkey-patch 是 Windows 兼容的"核选项"——粗暴但有效。这说明团队在实际部署中踩过真实的编码坑，而 OASIS 库自己处理不好编码。

---

## 验证日志

<details>
<summary>事实核查日志（点击展开）</summary>

| 声明 | 验证方法 | 结果 |
|-------|-------------------|--------|
| 50,223 stars | GitHub API `stargazers_count` | 已核实 已核实（2026-04-06） |
| 7,385 forks | GitHub API `forks_count` | 已核实 已核实 |
| Python + Vue.js | 仓库文件结构 | 已核实 已核实 |
| ~38,800 行 | 对 *.py + *.vue + *.js 执行 PowerShell `Measure-Object -Line` | 已核实 已核实（Python 20,025 + Vue/JS 18,790） |
| AGPL-3.0 许可证 | `LICENSE` 文件头 | 已核实 已核实 |
| 创建于 2025-11-26 | GitHub API `created_at` | 已核实 已核实 |
| 60 个源文件 | `Get-ChildItem -Include *.py,*.vue,*.js \| Measure-Object` | 已核实 已核实 |
| OASIS (camel-oasis==0.2.5) | `requirements.txt` | 已核实 已核实 |
| Zep Cloud 依赖 | `requirements.txt` (zep-cloud==3.13.0) + `config.py` | 已核实 已核实 |
| `backend/app/services/report_agent.py` 存在 | 读取文件 | 已核实 已核实 |
| `backend/scripts/run_parallel_simulation.py` 存在 | 读取文件 | 已核实 已核实 |
| monkey-patch `builtins.open` | `run_parallel_simulation.py:30` | 已核实 已核实 |
| 测试覆盖有待加强 | 仓库文件结构 | 已核实 已核实（只有 test_profile_format.py） |
| 盛大集团支持 | `README.md` 致谢部分 | 已核实 已核实 |
| 双平台并行模拟 | `run_parallel_simulation.py` + `asyncio.gather` | 已核实 已核实 |
| 文件系统 IPC | `ParallelIPCHandler` 类 | 已核实 已核实 |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) — source-level teardowns of how production AI systems actually work.*
