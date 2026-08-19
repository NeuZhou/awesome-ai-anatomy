# Guardrails AI：用 1076 行核心类守护 LLM 输出——以及让它运转起来的 Reask 循环

<a href="README.md">English</a>

> Guardrails AI 更像是一个「带验证引擎的包管理器」，而不是安全工具——这个区别比品牌给人的印象重要得多。

## 一览

| 指标 | 数值 |
|--------|-------|
| Stars | 6,635 |
| Forks | 561 |
| 语言 | Python |
| 框架 | Pydantic v2, LiteLLM, OpenTelemetry, lxml |
| 代码行数 | 18,079（178 个 Python 文件，`guardrails/` 目录） |
| 许可证 | Apache-2.0 |
| 首次提交 | 2023-01-29 |
| 最新版本 | v0.10.0 (2026-04-03) |
| 数据截至 | 2026 年 4 月 |

Guardrails AI 包裹 LLM API 调用，并根据你定义的 schema 验证输出。你声明自己想要什么（JSON 结构、内容约束），挂上一堆 validators，剩下调用 LLM、检查输出、以及在验证失败时（可选地）重新询问的工作都由 Guardrails 负责。把它理解为你代码和 LLM 之间的中间件层，负责强制输出契约。

---

## 特点

| 维度 | 描述 |
|-----------|-------------|
| 架构 | 洋葱形状：Guard 包裹 Runner，Runner 包裹 ValidatorService，ValidatorService 包裹一个个独立的 Validators；默认异步执行 validator |
| 代码组织 | 178 个文件共 18K 行 Python，1076 行的 Guard 中央编排类，Pydantic v2 + LiteLLM + OpenTelemetry |
| 安全方式 | validators 通过 Validator Hub 从 git URL 用 pip 安装（npm-for-LLM-constraints 即 LLM 约束界的 npm），供应链完整性取决于 Hub 的包审核 |
| 上下文策略 | 流式分块累积：累积 LLM 响应块直到句子边界再验证 |
| 文档 | API 文档和 validator 目录很详尽，`@experimental` 装饰器下有 jsonformer 逃生舱，reask 循环机制是未来文档增长的方向 |

## 架构


![Architecture](guardrails-ai-1.png)

![Architecture](architecture.png)



整个流程都流经一个中央类：`Guard`。它持有你的 validators、输出 schema、执行历史、API 客户端、遥测配置——一切。当你调用它时，它会构建一个 `Runner`，在 LLM 调用和验证步骤之间循环，直到输出通过或者 reask 预算耗尽。

一个细节：验证服务默认异步执行。`validator_service/__init__.py` 会先尝试抓取事件循环并使用 `AsyncValidatorService`，只有失败才回退到 `SequentialValidatorService`。大多数用户大概都没意识到自己的 validators 默认跑在异步上下文里。

架构有明显的「洋葱」形状：Guard 包裹 Runner，Runner 包裹 ValidatorService，ValidatorService 包裹一个个独立的 Validators。每一层都加上自己的错误处理、遥测和状态管理。这意味着你的代码和实际验证逻辑之间有 4+ 层栈帧——出事的时候会体现在堆栈轨迹里。

**参考文件：**
- `guardrails/guard.py` — 中央编排器，1,076 行
- `guardrails/run/runner.py` — LLM 调用 + 验证循环，457 行
- `guardrails/validator_service/__init__.py` — 同步/异步分发
- `guardrails/validator_base.py` — 基础 `Validator` 类和注册表

---

## 核心创新

Guardrails 有两个让它区别于「直接写个 if 语句」的想法：

### 1. Validator Hub——LLM 约束界的 npm

`guardrails/hub/install.py` 里的 `install()` 函数之于 validators，就好比 `npm install`。你可以这样用：

```python
# From guardrails/hub/install.py
from guardrails import install
RegexMatch = install("hub://guardrails/regex_match").RegexMatch
```

在底层，它会从 Guardrails Hub 服务拉取一份 manifest，从 git `pip install` validator 包（如果有 `uv` 就用 `uv install`），可选地下载本地推理用的 ML 模型，并把该 validator 注册到本地的 `.guardrails/hub_registry.json`。

```python
# From guardrails/hub/validator_package_service.py:68
@staticmethod
def detect_installer() -> str:
 env_installer = os.environ.get(_GUARDRAILS_INSTALLER_ENV, "").strip().lower()
 if env_installer in ("uv", "pip"):
 return env_installer
 if shutil.which("uv") is not None:
 return "uv"
 return "pip"
```

每个 validator 都是一个独立的 Python 包，有自己的版本、依赖和可选 ML 模型。注册表只是一个把 validator 名称映射到导入路径的 JSON 文件：

```python
# From guardrails/types/validator_registry.py:6
class ValidatorRegistryEntry(BaseModel):
 import_path: Optional[str] = Field(default=None)
 exports: list[str] = Field(default_factory=list)
 installed_at: Optional[str] = Field(default=None)
 package_name: Optional[str] = Field(default=None)
```

这是项目里商业意义最重大的一块。Hub 建立了一道生态护城河——一旦你有了 50+ 个社区 validator，迁移成本就变得真实了。

### 2. Reask 循环——自动化的 LLM 自我修正

当验证失败时，Guardrails 能自动带着错误信息重新提示 LLM，让它再试一次。这是在 `Runner.__call__` 里用简单循环实现的：

```python
# From guardrails/run/runner.py:100
for index in range(self.num_reasks + 1):
 iteration = self.step(
 index=index,
 api=self.api,
 messages=messages,
 prompt_params=prompt_params,
 output_schema=output_schema,
 output=self.output if index == 0 else None,
 call_log=call_log,
 )
 if not self.do_loop(index, iteration.reasks):
 break
 (output_schema, messages) = self.prepare_to_loop(
 iteration.reasks,
 output_schema,
 parsed_output=iteration.outputs.parsed_output,
 validated_output=call_log.validation_response,
 prompt_params=prompt_params,
 )
```

Reask 机制支持三种场景：无法解析的输出（LLM 返回了解析不了的输出）、骨架错误（JSON 结构不匹配 schema）、以及字段级错误（单个值验证失败）。每种都有不同的提示模板。

这就是 `OnFailAction` 枚举登场的场合——`REASK` 触发循环，`FIX` 应用静态修正，`FIX_REASK` 先尝试修正，只有修正也失败才 reask。想法很简单，但内置到框架里就省去了一大堆样板代码。这个总体概念可以追溯到 Madaan et al. (2023) 在 *Self-Refine: Iterative Refinement with Self-Feedback* 中描述的「self-refine」模式——LLM 在循环中生成、评估、修订。Guardrails 把评估这一步外部化了（用 validators 而不是自我批判），但循环结构是一样的。

### Reask 循环流程

```mermaid
flowchart TD
    A[User calls Guard] --> B[Runner: Call LLM]
    B --> C{Parse output}
    C -->|Parse failure| D[Build reask prompt<br/>with parse error]
    C -->|Parse OK| E[Run validators<br/>DFS over schema]
    E --> F{All validators pass?}
    F -->|Yes| G[Return validated output]
    F -->|No| H{Reask budget<br/>remaining?}
    H -->|No| I[Return with<br/>validation errors]
    H -->|Yes| J{OnFailAction?}
    J -->|REASK| D
    J -->|FIX| K[Apply fix_value]
    J -->|FIX_REASK| L[Try fix → still fails? → reask]
    J -->|FILTER/REFRAIN| M[Remove/skip field]
    D --> B
    K --> G
    L --> D
    M --> G

    style A fill:#e1f5fe
    style G fill:#e8f5e9
    style I fill:#fce4ec
```

---

## 它到底怎么工作的

### Validator 流水线



![The Validator Pipeline](guardrails-ai-2.png)

验证遍历是一个深度优先搜索。对于嵌套 JSON 对象，它先验证叶子节点，再向上冒泡。`SequentialValidatorService.validate()` 里的代码是递归的——对 List，它遍历元素；对 Dict，它遍历键。每个节点都有自己的一批 validators，按 JSON path 从 `validator_map` 里查出来。

`ValidatorServiceBase` 里的 `perform_correction` 方法就是一个对 8 种 `OnFailAction` 变体的直接 switch 语句。`CUSTOM` 选项让你传入一个接收值和 `FailResult` 的 lambda，这是内置动作覆盖不了时用的逃生舱。

有件事要注意：validators 在单个属性路径内是顺序执行的。如果你在同一个字段上挂了三个 validators，它们会按顺序跑，每个都接收前一个（可能已修正过的）输出。这是一条流水线，不是一组相互独立的检查。

### RAIL XML 规范

RAIL（Reliable AI Language，可靠 AI 语言）是一种基于 XML 的规范，用来以内联 validators 定义输出 schema。它先于现在的 JSON Schema 方案，现在基本算遗留功能，但它揭示了项目最初是怎么思考这个问题的：

```xml
<!-- From test_spec.rail -->
<rail version="0.1">
<output>
 <string name="answer" description="A simple answer"/>
</output>
<prompt>
Answer the question: What is 2+2?
</prompt>
</rail>
```

`guardrails/schema/rail_schema.py`（550+ 行）里的 RAIL 解析器把 XML 元素转换成 JSON Schema 外加一个 validator 映射。它支持 `<string>`、`<integer>`、`<float>`、`<bool>`、`<date>`、`<list>`、`<object>`，甚至 `<choice>`（鉴别联合 discriminated unions）等类型。反向方向——从 JSON Schema 回到 RAIL——也已实现，用于构建提示词。

```python
# From guardrails/schema/rail_schema.py:66
def extract_validators(
 element: _Element, processed_schema: ProcessedSchema, json_path: str
):
 validators = get_validators(element)
 for validator in validators:
 validator_reference = ValidatorReference(
 id=validator.rail_alias,
 on=json_path,
 on_fail=validator.on_fail_descriptor,
 kwargs=validator.get_args(),
 )
 processed_schema.validators.append(validator_reference)
```

RAIL 规范是一个大胆的设计选择——为 LLM 输出验证专门创造一门 DSL。实践中它败给了 Pydantic 模型方案（`Guard.for_pydantic()`），后者更 Python 化，也不用学习一门新的 XML 方言。但代码库里仍然带着全套 RAIL 解析基础设施，这让它的体量变重了。

### 服务器架构

Guardrails 有一种大多数人不知道的客户端-服务器模式。设置 `use_server=True` 或调用 `guard.save()` 会把你的 Guard 配置发送到远程 Guardrails API 服务器，后续验证都在服务端进行：

```python
# From guardrails/guard.py:377
def _single_server_call(self, *, payload: Dict[str, Any]) -> ValidationOutcome[OT]:
 if self._use_server and self._api_client:
 validation_output: IValidationOutcome = self._api_client.validate(
 guard=self,
 openai_api_key=get_call_kwarg("api_key"),
 **payload,
 )
```

这是它的商业切入点。开源库在本地验证；付费服务用托管基础设施、托管 ML 模型和仪表盘在远程验证。代码路径在 `_execute` 处分叉——如果 `use_server` 为 True 且模型受支持，它会调用 `_call_server` 而不是跑本地 `Runner`。

---

## 结论

Guard 类干了很多活——schema 容器、validator 注册表、LLM 调用者、API 客户端、历史存储、遥测管理、序列化目标，全部塞进 1,076 行——这里有机会提取出其中一部分职责，让它更容易扩展。

另一方面，validator 流水线设计得相当周到。带 8 种选项的 `OnFailAction` 枚举覆盖了每一种合理的修正策略。对嵌套 schema 做 DFS 遍历、配上按路径划分的 validator 映射，这是一个能处理真实世界 JSON 结构的干净设计。而流式验证支持——累积块直到句子边界再验证——显示出对生产用例的关注。

Hub 模式在商业上很精明，架构上也值得关注。每个 validator 都是独立从 git 安装的 pip 包，所以依赖管理是线性扩展的——合并成更少的包（比如 ClawGuard 的 285+ 模式单包方案）是简化生产固定依赖的一个有趣对比。

RAIL XML 规范基本被取代了——代码库已经转向 Pydantic 模型和 JSON Schema 作为主要接口，新用户直接上手这些就很好。那 815 行 XML 解析代码仍然保留着，作为项目演进和向后兼容承诺的见证。

遥测集成意外地全面。OpenTelemetry 追踪包裹了每一个重要操作——guard 调用、validator 执行、LLM 调用、reask 循环。来自 `hub_tracing.py` 的 `@trace` 装饰器出现在每个重要方法上。这正是区分周末项目和生产工具的那类可观测性基础设施。

我会用吗？验证结构化的 LLM 输出——会，它用一个合理的上手体验解决了真实问题。任何跟安全相关的场景——不会，而这里正是跟 ClawGuard 品牌混淆的关键所在。Guardrails AI 验证输出格式和内容约束。ClawGuard 防御提示注入、数据外泄和 Agent 生命周期威胁。它们听起来像，但运行在技术栈的不同层面。

---

## 跨项目对比

| 特性 | Guardrails AI | ClawGuard | Claude Code | Hermes Agent |
|---------|--------------|-----------|-------------|--------------|
| 主要语言 | Python | TypeScript | TypeScript | Python |
| 核心用途 | LLM 输出验证 | Agent 安全（免疫系统） | AI 编程 Agent | Agent 框架 |
| 代码行数 | 18K | ~15K | 510K | ~8K |
| Validator/模式数量 | Hub 生态（N 个包） | 285+ 内置 | N/A | N/A |
| Reask/重试 | 内置（预算可配置） | N/A | 内置（工具重试） | 可配置 |
| 流式支持 | 是（分块累积） | 是（实时扫描） | 是（SSE） | 否 |
| 服务器模式 | 是（付费） | 否 | 否 | 否 |
| Schema 定义 | Pydantic / JSON Schema / RAIL XML | 威胁模式 YAML | 工具 JSON Schema | Pydantic |
| LLM 无关性 | 是（经由 LiteLLM） | 是 | 仅 Claude | 是 |

Guardrails 坐拥自己的细分领域：输出验证中间件。它没打算做 Agent 框架（那是 Hermes）或安全系统（那是 ClawGuard）。最贴切的类比自己说是「面向 LLM 输出的 Pydantic」——带自动修正的 schema 强制。Hub 模式把它从纯库推向了一个平台级的打法。

---

## 值得偷师的东西

### 1. OnFailAction 模式

`OnFailAction` 的八个变体——`reask`、`fix`、`filter`、`refrain`、`noop`、`exception`、`fix_reask`、`custom`——覆盖了验证失败的整个错误处理决策树。任何验证外部输入的系统都能把这个枚举当作「输入不对时我该怎么办」的通用模式。

```python
# From guardrails/types/on_fail.py:7
class OnFailAction(str, Enum):
 REASK = "reask"
 FIX = "fix"
 FILTER = "filter"
 REFRAIN = "refrain"
 NOOP = "noop"
 EXCEPTION = "exception"
 FIX_REASK = "fix_reask"
 CUSTOM = "custom"
```

### 2. 流式分块累积

`Validator` 上的 `validate_stream` 方法会累积 LLM 块直到句子边界再验证。句子检测用的是受 WordTokenizers.jl 启发的正则分割器。任何需要验证流式文本的系统都值得抄这个模式。

```python
# From guardrails/validator_base.py:166
def validate_stream(self, chunk: Any, metadata: Dict[str, Any], ...) -> Optional[ValidationResult]:
 accumulated_chunks = self.accumulated_chunks
 accumulated_chunks.append(chunk)
 accumulated_text = "".join(accumulated_chunks)
 split_contents = self._chunking_function(accumulated_text)
 if len(split_contents) == 0:
 return None # Not enough accumulated yet
 [chunk_to_validate, new_accumulated_chunks] = split_contents
 self.accumulated_chunks = [new_accumulated_chunks]
 return self.validate(chunk_to_validate, metadata)
```

### 3. Validator 即 pip 包的注册表

针对动态安装 validators 的本地 JSON 注册模式（`hub_registry.json`）是一种干净的插件管理方式。每个 validator 都知道自己的导入路径、导出内容和安装时间戳。任何需要追踪动态安装组件的插件系统都能借鉴它。

### 4. 带预算上限的 Reask 循环

`reask` 流程用具体的验证失败信息重新提示 LLM，但把重试次数封顶在可配置的 `num_reasks`，防止无限循环。发回给 LLM 的错误信息包含确切的失败字段和 validator 的错误输出——不只是「再试一次」。这种有目标的反馈循环比盲目重试更省 token，也直接适用于任何输出质量至关重要的 LLM 流水线。

---

## 钩子与彩蛋

**`jsonformer` 逃生舱：** `Guard.for_pydantic()` 上有个实验性的 `output_formatter` 参数，它接入 jsonformer 做受约束的 JSON 生成。启用后，它把 LLM 可调用对象整个包裹起来，绕过了正常的「文本生成 → 解析 → 验证」流水线。它藏在 `@experimental` 装饰器后面，几乎没文档。

**`text2sql` 应用：** 有一个完整的 `applications/text2sql.py` 模块，实现了一条带 schema 验证的 text-to-SQL 流水线。它是构建在 Guardrails 之上的完整应用，却像从没被抽出去的 demo 一样躺在库的源码里。

**一个随版本发布的错别字：** `_configure_hub_telemtry` 方法（注意 telemetry 少了个 'e'）从早期版本就一直在代码里。它内部使用，不影响 API，但多少说明了评审流程的情况。

**远程推理架构：** 每个 Hub validator 都可以选择通过 Guardrails Hub 服务在远程跑推理。validator 的 `_inference_remote` 方法会调用 Hub 上经 JWT 认证的端点。这意味着你的验证可能涉及发往 Guardrails 服务器的网络调用——在延迟敏感或离线（air-gapped）环境里需要留意。

---

## ClawGuard vs Guardrails AI：坦率的对比

这两个项目都带「guard」这个词，但在不同层面解决不同的问题。

**Guardrails AI 更强的地方：**
- 结构化输出验证（JSON schema 强制、类型转换、字段级约束）
- LLM 自我修正（带可配置预算的 reask 循环）
- 生态广度（Hub 里从正则、毒性到 PII 什么 validator 都有）
- LangChain/LlamaIndex 集成（一流的 `Runnable` 支持）
- 生产可观测性（OpenTelemetry 追踪无处不在）

**ClawGuard 更强的地方：**
- 安全优先的威胁建模（提示注入、越狱、数据外泄）
- Agent 生命周期防护（不只是输出，而是整个 Agent 执行过程）
- 单包简洁（285+ 模式，每个模式零外部依赖）
- 实时威胁检测（为拦截设计，而非事后验证）
- OWASP 合规映射（安全标准，而非数据质量标准）

坦率的看法：如果你在构建一个需要返回带特定字段约束的合法 JSON 的聊天机器人，Guardrails AI 是合适的工具。如果你在部署一个处理敏感数据、并且担心对抗性输入的自主 Agent，ClawGuard 是合适的工具。它们甚至能一起用——Guardrails 管输出格式，ClawGuard 管安全边界。

---

## 验证日志

<details>
<summary>事实核查日志（点击展开）</summary>

| 声明 | 验证方法 | 结果 |
|-------|-------------------|--------|
| 6,635 颗 stars | GitHub API `Invoke-RestMethod` | Verified Verified (2026-04-06) |
| 561 个 forks | GitHub API `Invoke-RestMethod` | Verified Verified (2026-04-06) |
| Apache-2.0 许可证 | GitHub API `license.spdx_id` | Verified Verified |
| 18,079 行 Python | 对 `guardrails/` 下 178 个 .py 文件执行 `Get-Content | Measure-Object -Line` | Verified Verified |
| 首次提交 2023-01-29 | GitHub API `created_at` | Verified Verified |
| v0.10.0 | `pyproject.toml` 的 version 字段 | Verified Verified |
| `guard.py` 行数 | `Get-Content | Measure-Object -Line` | Verified Verified: 1,076 行 |
| `runner.py` 行数 | `Get-Content | Measure-Object -Line` | Verified Verified: 457 行 |
| 8 种 OnFailAction 变体 | `types/on_fail.py` 源码 | Verified Verified |
| `rail_schema.py` 中的 RAIL XML 解析 | 文件存在，815 行 | Verified Verified |
| `_configure_hub_telemtry` 错别字 | `guard.py` 源码 grep | Verified Verified |
| `text2sql.py` 存在 | `applications/text2sql.py` 文件检查 | Verified Verified |
| Hub 注册表是 JSON | `types/validator_registry.py` + `hub/registry.py` 源码 | Verified Verified |
| `@experimental` 装饰器 | `guardrails/decorators/experimental.py` 文件存在 | Verified Verified |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) — source-level teardowns of how production AI systems actually work.*
