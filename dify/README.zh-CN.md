# Dify: 30+ 种向量数据库、一个独立运行的插件守护进程，以及 120 万行"让 AI 变简单"

<a href="README.md">English</a>

## TL;DR

- **它是什么** — 最流行的可视化构建 AI 应用的开源平台：拖拽式工作流、内置 RAG、插件市场、全套多租户能力
- **为什么值得关注** — 它的图引擎（`graphon`）被抽成独立的 PyPI 包，插件守护进程以独立进程运行以保证安全，而 RAG 管线支持的向量数据库多到我不滚动屏幕根本数不过来
- **你会学到什么** — 如何构建基于 layer 的工作流引擎、为什么"子引擎派生"胜过"循环 hack"，以及"平台级复杂度"在 docker-compose 里到底是什么样子

## 为什么值得看？

我打开 Dify 的 `docker-compose.yaml`，开始数环境变量。数到 400 我就停手了。

这不是笔误。一个把自己定位成让 AI 变得"简单"的项目，配了 400 个配置旋钮。老实说？对于目标用户（需要多租户 AI 应用基础设施的企业团队），这 400 个变量确实比"自己造一个"要简单。对其他人来说……那可真是够多的。

但真正让我意外的是——Dify 最近把它的核心图执行引擎抽成了一个独立的 PyPI 包，叫 `graphon`。这就是那个 DAG 运行器，负责把你的可视化工作流逐节点执行。这意味着 Dify 最有趣的部分现在在技术上可移植了。你可以脱离平台单独用这个引擎。（我还没在真实项目里试过，所以这话你听听就好——但在 `pyproject.toml` 里这个依赖是干净的。）

另一个让我眼前一亮的地方：当工作流遇到循环或迭代节点时，Dify 不会在现有引擎里硬塞一个计数器。它会派生一个全新的 `GraphEngine`，配一个自己的 `VariablePool`。每次迭代都有隔离的状态。干净，稍微有点费资源，而恰恰是这种决定在生产环境的循环里至关重要。

## 一览

| 指标 | 值 |
|--------|-------|
| Stars | 136,306 |
| Forks | 21,259 |
| 语言 | Python（后端）+ TypeScript（前端） |
| 框架 | Flask/Gunicorn + Celery + Next.js + ReactFlow |
| 代码行数 | ~1,283,000（513K Python + 770K TypeScript） |
| 许可证 | 修改版 Apache 2.0（商业使用 >100 万用户时需要许可证） |
| 首次提交 | April 2023 |
| 最新版本 | v1.13.3 (March 27, 2026) |
| 数据截止 | April 2026 |

Dify 是一个通过可视化拖拽界面构建 AI 应用的平台。打开浏览器，把节点连成工作流，接入知识库（RAG），选一个模型供应商，点发布。以 7+ 个 Docker 容器交付。从聊天机器人到带人在回路审批闸门的多步 agent 工作流，全都支持。"LLM 应用的 Zapier"是它的电梯游说——但它还自带 RAG 引擎、代码沙箱和插件市场。

> **论文背景:** Dify 的 RAG 管线实现了基础 RAG 论文——*"Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"*（Lewis 等，2020，arXiv:2005.11401）——中的思想，但通过混合检索、LLM 驱动的元数据过滤，以及基于 Jieba 的中日韩（CJK）专用关键词处理做了大幅扩展。工作流引擎的 DAG 执行模型契合更广泛的 agent-as-workflow 趋势——Planning 模块把任务分解成可执行的图。Dify 只是把这个图变得可见，并让非工程师也能编辑。

---

## 特性

| 维度 | 描述 |
|-----------|-------------|
| 架构 | graphon DAG 引擎抽成独立 PyPI 包，7+ 个 Docker 容器，插件守护进程作为独立进程 |
| 代码组织 | 128 万行（513K Python + 770K TypeScript），Flask/Gunicorn + Celery + Next.js + ReactFlow，1600 行 docker-compose |
| 安全方案 | SSRF 代理（Squid）做 HTTP 节点隔离，Go 编写的代码沙箱执行用户提交的代码 |
| 上下文策略 | 把上下文管理委托给子引擎；子引擎派生让每次循环迭代都有全新的 VariablePool 和运行时状态 |
| 文档 | 终端用户文档完善，30+ 种向量数据库集成逐一成档，docker-compose 里 400+ 个环境变量 |

## Architecture

![Architecture](architecture.png)

![Architecture Detail](dify-1.png)

首先冲击到你的是容器数量。Dify 的 `docker-compose.yaml` 有 1600 行。核心部署：7 个容器——API server、Celery worker、Celery beat、Next.js 前端、Redis、PostgreSQL、Nginx。然后再加一个 Go 编写的代码沙箱、一个插件守护进程（独立进程）、一个 SSRF 代理（Squid）。在这个基础上，再选一个向量数据库——而这个清单有点离谱：Weaviate、Qdrant、pgvector、Milvus、Chroma、Elasticsearch、OpenSearch、OceanBase、TiDB、Oracle，还有大约 15 个。

这不是一个 `pip install` 的项目。它期待的是一个 DevOps 团队，或者至少是一个熟悉 Docker Compose 和大量 YAML 的人。

但这个取舍是实实在在的。你开箱即得生产级的多租户基础设施。认证、工作区隔离、模型密钥管理、用量追踪——全都处理好了。这种复杂度不是偶然的；它正是"平台"这个词的含义。

`graphon` 的抽取在架构上是最有意思的一笔。`core/workflow/` 里 Dify 特有的代码大多是胶水——把 `graphon` 节点接到 Dify 的模型系统、插件系统和持久化层上。核心执行引擎（理论上）可测试、可移植。很好的解耦。

**关键文件：**
- `api/core/workflow/workflow_entry.py` — 工作流执行的主入口
- `api/core/workflow/node_factory.py` — 把 `graphon` 节点接到 Dify 的 LLM/工具/插件系统的工厂
- `api/core/rag/retrieval/dataset_retrieval.py` — 这个 1800 行的检索编排器
- `api/core/plugin/impl/plugin.py` — 与插件守护进程通信的插件安装器
- `docker/docker-compose.yaml` — 这个 1600 行的部署清单

---

## 核心创新

Dify 的主要贡献，是把整个 AI 应用生命周期变得可视化和多租户化。大多数 agent 框架给你的是 Python 和一个 CLI。Dify 给你的是一个浏览器画布，产品经理可以在上面搭工作流，还有一个管理后台，运维可以在里面管 API 密钥、监控 token、发布应用——全部在认证和租户隔离后面。

图引擎是技术上皇冠上的明珠。`graphon` 支持 layer——一种包裹节点执行的中间件：

```python
# From api/core/workflow/workflow_entry.py
self.graph_engine = GraphEngine(
 workflow_id=workflow_id,
 graph=graph,
 graph_runtime_state=graph_runtime_state,
 command_channel=command_channel,
 config=GraphEngineConfig(
 min_workers=dify_config.GRAPH_ENGINE_MIN_WORKERS,
 max_workers=dify_config.GRAPH_ENGINE_MAX_WORKERS,
 scale_up_threshold=dify_config.GRAPH_ENGINE_SCALE_UP_THRESHOLD,
 scale_down_idle_time=dify_config.GRAPH_ENGINE_SCALE_DOWN_IDLE_TIME,
 ),
 child_engine_builder=self._child_engine_builder,
)

# Layers stack like middleware
limits_layer = ExecutionLimitsLayer(
 max_steps=dify_config.WORKFLOW_MAX_EXECUTION_STEPS,
 max_time=dify_config.WORKFLOW_MAX_EXECUTION_TIME
)
self.graph_engine.layer(limits_layer)
self.graph_engine.layer(LLMQuotaLayer())
```

Layer 负责执行限制（默认最多 500 步、1200 秒）、LLM 配额追踪和可观测性（OpenTelemetry spans）。子工作流会派生自己的引擎实例——这就是迭代和循环节点的工作方式。它们以 `WORKFLOW_CALL_MAX_DEPTH=5` 递归进子图。

节点工厂才是事情变得……包罗万象的地方。`DifyNodeFactory.create_node()` 有 150 行，用一个字典把每种节点类型映射到它的初始化 kwargs。LLM 节点需要凭据、memory、prompt 序列化器。Tool 节点需要运行时上下文。Agent 节点需要策略解析器。这是一种从真实世界需求里有机长出来的代码——每种节点类型确实都需要不同的初始化管道。

```python
# From api/core/workflow/node_factory.py
node_init_kwargs_factories: Mapping[NodeType, Callable[[], dict[str, object]]] = {
 BuiltinNodeTypes.CODE: lambda: {
 "code_executor": self._code_executor,
 "code_limits": self._code_limits,
 },
 BuiltinNodeTypes.LLM: lambda: self._build_llm_compatible_node_init_kwargs(
 node_class=node_class,
 node_data=node_data,
 wrap_model_instance=True,
 include_http_client=True,
 include_llm_file_saver=True,
 # ... 4 more boolean flags
 ),
 BuiltinNodeTypes.AGENT: lambda: {
 "strategy_resolver": self._agent_strategy_resolver,
 "presentation_provider": self._agent_strategy_presentation_provider,
 "runtime_support": self._agent_runtime_support,
 "message_transformer": self._agent_message_transformer,
 },
 # ... 8 more node types
}
```

---

## 它到底是怎么运作的

### 工作流引擎

![Workflow Engine](dify-2.png)

前端是 ReactFlow，后端是 `graphon`。用户把节点拖到画布上，用边连起来，前端把 JSON 图结构发给 API。

这些节点类型会告诉你 Dify 眼中的"工作流"是什么：

| 节点类型 | 它做什么 |
|-----------|-------------|
| `start` | 入口点，用户定义的输入变量 |
| `llm` | 用模板化 prompt 调用任意 LLM |
| `knowledge_retrieval` | 对知识库做 RAG 查询 |
| `code` | 在沙箱容器里执行 Python/JS |
| `tool` | 调用内置或插件提供的工具 |
| `if_else` | 条件分支 |
| `iteration` | 遍历数组（派生子图引擎） |
| `loop` | While 循环，最多 100 次 |
| `parameter_extractor` | 基于 LLM 的结构化输出 |
| `question_classifier` | 基于 LLM 的意图路由 |
| `human_input` | 暂停并等待人工审批 |
| `http_request` | HTTP 调用（经 SSRF 代理路由） |
| `template_transform` | Jinja2 模板渲染 |
| `agent` | 带工具使用的完整 agent 循环 |
| `answer` | 输出节点 |

迭代节点值得仔细看看。它不是简单地在现有引擎里循环——它会构建一个带自己 `VariablePool` 和运行时状态的子 `GraphEngine`。每次迭代都有全新的变量作用域。代价是：遍历 50 个元素，你就派生 50 个迷你引擎。所以才有 `MAX_ITERATIONS_NUM=99` 和 `LOOP_NODE_MAX_COUNT=100`。

这种子引擎方案是处理迭代的正确做法——隔离的计划上下文不会污染父级状态。每次迭代都有自己的变量作用域、自己的运行时、自己的失败边界。

### RAG 管线

![RAG Pipeline](dify-3.png)

Dify 的 RAG 管线覆盖面可能比任何开源竞品都广。完整生命周期：从文档摄入一直到检索。

`dataset_retrieval.py` 里的 `DatasetRetrieval` 大约有 1800 行。处理单数据集检索（LLM 路由器选哪个数据集）、多数据集检索（并行查询、结果合并），还有一大堆后处理。

四种检索方式：
- **语义检索** — 向量相似度
- **全文检索** — 向量数据库内置的 FTS 或面向中日韩的 Jieba 关键词索引
- **混合检索** — 语义 + 全文，合并结果
- **关键词检索** — Jieba 关键词表，为中文文本而建

后处理包括重排（独立的 rerank 模型）和元数据过滤。这个过滤器是 LLM 驱动的——它通过把数据集元数据 schema 喂给 prompt，从用户查询生成过滤条件。巧妙之处在于：用户不用写过滤语法，LLM 自己悟出来。（我很好奇它在复杂过滤逻辑的生产查询上表现如何——对简单场景它很优雅，也值得看看它怎么扩展。）

Jieba 对中日韩文本的关键词支持值得一提。多数 RAG 框架都是为英语构建的，中文只是事后补丁。Dify 的中文支持不是插件——它就在核心检索路径里。

向量数据库支持清单嘛……相当惊人。docker-compose 里有 Weaviate、Qdrant、pgvector、Milvus、Chroma、Elasticsearch、OpenSearch、OceanBase、TiDB、Oracle、Couchbase、Hologres、AnalyticDB、Lindorm、Baidu VectorDB、Viking DB、Tencent VectorDB、Upstash、TableStore、ClickZetta、InterSystems IRIS、MatrixOne 等的配置块。`core/rag/datasource/` 里的抽象层把它们统一起来，而且跑得通。维护 30+ 个适配器是严肃的工程活——对未来的一个想法是：把前 10 个列为核心维护，其余标为社区维护，分散一下负载。

### 插件系统

Dify 的插件架构很不寻常：插件跑在一个**独立的守护进程**里（`dify-plugin-daemon`），而不是主 API 里。通过 HTTP 通信。插件可以提供模型供应商、工具、agent 策略和数据源。

守护进程负责：
- 安装/卸载（市场或本地上传）
- 运行时隔离（独立进程、可配置超时）
- 存储（本地文件系统、S3、Azure Blob、各种云）
- 签名校验（官方插件强制启用）

```python
# From api/core/plugin/impl/plugin.py
class PluginInstaller(BasePluginClient):
 def fetch_plugin_readme(self, tenant_id: str, plugin_unique_identifier: str, language: str) -> str:
 response = self._request_with_plugin_daemon_response(
 "GET",
 f"plugin/{tenant_id}/management/fetch/readme",
 PluginReadmeResponse,
 params={
 "tenant_id": tenant_id,
 "plugin_unique_identifier": plugin_unique_identifier,
 "language": language,
 },
 )
 return response.content
```

每次插件调用都走守护进程。增加延迟（每次调用一次 HTTP 往返），但换来进程隔离——坏插件不会把主 API 干崩。相比进程内插件（DeerFlow 的中间件、OpenClaw 的 skills），这个取舍是用安全换速度和部署复杂度。多一个要监控的服务，多一条日志流，多一个容器。在多租户场景下，当你并不信任第三方插件代码时，安全收益是显而易见的。

---

## 结论

特性清单你知道了——很长。真正的问题：这个广度值不值那套部署复杂度？

对有 DevOps 能力、又有非技术干系人需要搭 AI 工作流的团队来说——值。Dify 大概是这个领域最好的选择了。可视化工作流编辑器 + 多租户隔离 + 内置 RAG，这个组合在这个量级上没有别家做得到。

`graphon` 的抽取是个扎实的架构动作。把执行从应用层解耦出来，让引擎可测试。layer 体系（限制、配额、可观测性）设计得很好，也可扩展。

那种复杂度就是"完整"的代价。最少 7 个容器。加上向量数据库：8-9 个。再加插件守护进程和沙箱：直奔小型 Kubernetes 集群去了。400+ 个环境变量。节点工厂里那个按类型区分的 init 字典有 10+ 个条目，每个都要把凭据提供方、文件管理器、HTTP 客户端和模板渲染器拼在一起。对自托管用户，你在拿走这些能力的同时，也接下了整套基础设施。平台让终端用户变简单了；但总得有人去运行这个平台。

修改版 Apache 2.0 许可证（超过 100 万用户时需要商业授权）意味着有一个需要注意的商业天花板——不像纯 MIT/Apache 项目。源代码可得，但有一条清晰的分界线。对大多数用户没问题，但值得了解。

我会用它吗？对一个需要托管式 AI 平台、又有 DevOps 带宽的企业团队——会。对一个只想搭单个 agent 的个人开发者？一旦你需要多租户隔离、给非工程师用的可视化工作流、或者插件市场，这套开销才真正开始回本。没人拿 Kubernetes 跑自己个人项目是有原因的——而 Kubernetes 撑起了全世界的基础设施也有原因。

---

## 跨项目对比

| 特性 | Dify | DeerFlow | Hermes Agent |
|---------|------|----------|-------------|
| 架构 | 平台（7+ 容器） | 单体（2 个服务） | 单进程 |
| 主要界面 | 浏览器 GUI | 浏览器 GUI + CLI | 仅 CLI |
| 工作流引擎 | graphon（带 layer 的 DAG） | LangGraph（中间件链） | 普通函数调用 |
| RAG | 内置，30+ 种向量数据库 | 无内置 | FTS5 会话检索 |
| 插件系统 | 守护进程式（进程隔离） | MCP servers | Skills（基于文件） |
| 多租户 | 是（工作区/团队模型） | 否 | 否 |
| 代码执行 | 沙箱容器（Go） | 沙箱容器 | 直接执行 |
| 模型支持 | 任意（经插件市场） | 固定集合 | 固定集合 |
| 部署复杂度 | 高（7+ 容器，400+ 环境变量） | 中（2 个容器） | 低（pip install） |
| 许可证 | 修改版 Apache 2.0 | MIT | MIT |
| 目标用户 | 团队 / 企业 | 开发者 | 个人开发者 |
| 代码行数 | ~1,283,000 | ~260,000（估计） | ~260,000 |

Dify 和 DeerFlow 都有可视化工作流编辑器，但面对的是不同的问题。DeerFlow 是开发者工具——中间件链和 LangGraph 提供细粒度控制，假设你会写代码。Dify 是平台——假设非技术用户搭工作流，技术用户管基础设施。

Hermes 正好站在对立面。Dify 在加服务，Hermes 在减服务。Dify 做 GUI，Hermes 待在终端里。同一个问题（AI 应用），复杂度光谱的两端。

平台赢的情形：多个团队、合规要求、非技术干系人。CLI 赢的情形：一个开发者、快速交付、没有要管的基础设施。

---

## 值得偷师的招

### 1. 基于 Layer 的图引擎中间件

不用动引擎本体就能扩展工作流执行的 `graphon` layer 体系：

```python
# From api/core/workflow/workflow_entry.py
limits_layer = ExecutionLimitsLayer(
 max_steps=dify_config.WORKFLOW_MAX_EXECUTION_STEPS,
 max_time=dify_config.WORKFLOW_MAX_EXECUTION_TIME
)
self.graph_engine.layer(limits_layer)
self.graph_engine.layer(LLMQuotaLayer())

# Observability only when needed
if dify_config.ENABLE_OTEL or is_instrument_flag_enabled():
 self.graph_engine.layer(ObservabilityLayer())
```

Layer 是观察事件而不是修改消息管线。比中间件链更可组合，排序也更安全。

### 2. LLM 驱动的元数据过滤

与其写过滤语法，不如把数据集元数据 schema + 用户查询喂给 LLM，让它返回结构化的过滤条件，在向量检索前应用。"找出 2025 年 Q1 关于 embeddings 的文档" → 系统自己算出日期范围和主题过滤器。对用户简单，对直白的查询意外地有效。

### 3. 迭代用子引擎派生

当循环/迭代节点触发时，派生一个带自己 `VariablePool` 的全新 `GraphEngine`：

```python
# From api/core/workflow/workflow_entry.py
class _WorkflowChildEngineBuilder:
 def build_child_engine(self, *, workflow_id, graph_init_params,
 parent_graph_runtime_state, root_node_id,
 variable_pool=None) -> GraphEngine:
 child_graph_runtime_state = GraphRuntimeState(
 variable_pool=variable_pool if variable_pool is not None
 else parent_graph_runtime_state.variable_pool,
 start_at=time.perf_counter(),
 execution_context=parent_graph_runtime_state.execution_context,
 )
 child_engine = GraphEngine(
 workflow_id=workflow_id, graph=child_graph,
 graph_runtime_state=child_graph_runtime_state,
 command_channel=command_channel, config=config,
 child_engine_builder=self,
 )
 child_engine.layer(LLMQuotaLayer())
 return child_engine
```

隔离的状态，共享的资源追踪。干净的递归。

### 4. 进程隔离的插件守护进程

别在进程内加载插件。跑一个独立守护进程，用 gRPC 通信。插件崩了不会拖垮你的 API。只要你接受第三方扩展，这点部署复杂度是值得的。

---

## 彩蛋 & 小细节

- 测试图创建里代码沙箱节点的默认尺寸是 `114 × 514`。懂的都懂。（来自 `workflow_entry.py:_create_single_node_graph`）
- `WORKFLOW_CALL_MAX_DEPTH=5` — 工作流调用子工作流，最深 5 层。这个递归护栏之所以存在，是因为只要你不拦，用户*绝对*会搭出无限循环。
- SSRF 代理不是摆设——每个 HTTP 请求节点和插件 HTTP 调用都经 Squid 路由。这是少数把 SSRF 当基础设施问题、而不是正则问题来对待的 AI 平台之一。
- Dify 同时支持 PostgreSQL *和* MySQL 作为主数据库。对一个这么大的项目来说不寻常。迁移系统两个方言都处理。
- 插件守护进程对官方（langgenius）插件有签名校验，但第三方插件可以跳过。有个 `FORCE_VERIFYING_SIGNATURE` 开关。值得对照你自己的安全策略看看。

---

## 校验日志

<details>
<summary>Fact-check log (click to expand)</summary>

| 声明 | 校验方法 | 结果 |
|-------|-------------------|--------|
| 136,306 stars | GitHub API (`stargazers_count`) | Verified |
| 21,259 forks | GitHub API (`forks_count`) | Verified |
| ~1,283,000 LOC (513K Python + 770K TS) | PowerShell `Get-Content \| Measure-Object -Line` | Verified |
| 首次提交 2023 年 4 月 | GitHub API (`created_at: 2023-04-12`) | Verified |
| 最新版本 v1.13.3 | GitHub API releases/latest (`tag_name: 1.13.3`) | Verified |
| 修改版 Apache 2.0 许可证 | `LICENSE` 文件内容 | Verified |
| `graphon>=0.1.2` 依赖 | `api/pyproject.toml:31` | Verified |
| `workflow_entry.py` 存在 | 通过 `read` 工具读文件 | Verified |
| `node_factory.py` 存在 | 通过 `read` 工具读文件 | Verified |
| `dataset_retrieval.py` ~1,800 行 | 文件在 offset 101 处有 `[1774 more lines]` → 总计约 1,875 行 | Verified |
| docker-compose 中 7+ 容器 | 容器定义：api, worker, worker_beat, web, db, redis, nginx, sandbox, plugin_daemon, ssrf_proxy | Verified |
| 30+ 种向量数据库支持 | docker-compose 环境变量列出 Weaviate、Qdrant、pgvector、Milvus、Chroma、ES、OpenSearch、OceanBase、TiDB、Oracle 等 | Verified |
| `WORKFLOW_MAX_EXECUTION_STEPS=500` | docker-compose 环境变量 | Verified |
| `WORKFLOW_MAX_EXECUTION_TIME=1200` | docker-compose 环境变量 | Verified |
| `WORKFLOW_CALL_MAX_DEPTH=5` | docker-compose 环境变量 | Verified |
| 节点尺寸 `114 x 514` | `workflow_entry.py:_create_single_node_graph` 默认参数 | Verified |
| 插件守护进程作为独立容器运行 | docker-compose `plugin_daemon` 服务，镜像 `langgenius/dify-plugin-daemon:0.5.3-local` | Verified |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) — source-level teardowns of how production AI systems actually work.*
