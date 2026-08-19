# 15 个 AI Agent 项目中的开发者体验（DX）与可扩展性模式

<a href="dx-patterns.md">English</a>

> 本文从开发者体验（DX）角度分析 AI agent 项目如何处理扩展性、配置、上手体验与社区建设。基于 awesome-ai-anatomy 集合中 15 个项目的源码级拆解。

---

## 1. 插件/扩展系统：真正的可扩展性与单体架构

这 15 个项目可分为四个截然不同的可扩展性层级。

### Tier 1：一流的扩展架构（评分 4-5/5）

| 项目 | 扩展模型 | DX 评分 | 说明 |
|---------|----------------|-----------|-------|
| **Goose** | MCP 作为原生协议；6 种扩展类型（stdio、builtin、platform、streamable_http、frontend、inline_python） | **5/5** | 新增一个兼容 OpenAI 的 provider 只需写一个 10 行的 JSON 文件。扩展以独立进程运行，隔离性完整。这套分类体系覆盖了所有集成模式。 |
| **Cline** | Hooks（shell 脚本）、MCP 集成、prompt 变体、skills、40+ provider 适配器 | **4/5** | Hooks 可以注入上下文、取消操作、执行任意 shell 脚本。`.cline/hooks/` 目录约定简单明了。MCP 让它接入了完整的生态。 |
| **Pi Mono** | 30+ 事件钩子、带 TUI 渲染的自定义工具定义、支持 compaction/providers/tools 的扩展 API | **4/5** | 扩展可以拦截工具调用、替换 compaction、注册 provider、渲染自定义的 TUI 组件。把游戏引擎的事件系统应用到了 agent 扩展上。 |
| **Codex CLI** | Hook 系统（生命周期拦截）、skills（markdown 驱动）、MCP、插件市场、Guardian（可插拔的检查机制） | **4/5** | Skills 是扩展能力的 markdown 文件。Hooks 拦截生命周期事件。插件市场正在成型。但 Rust 抬高了贡献门槛。 |
| **Dify** | 插件守护进程（独立进程）、市场、可视化工作流节点 | **4/5** | 插件在带进程隔离的独立守护进程中运行。市场催生了生态。但要写插件就得理解守护进程协议——不是"丢个文件进去"那么简单。 |

### Tier 2：有意义的扩展点（评分 3/5）

| 项目 | 扩展模型 | DX 评分 | 说明 |
|---------|----------------|-----------|-------|
| **oh-my-codex** | 带进程隔离的 Hook 插件 SDK，`.mjs` 文件以子进程方式启动，1.5 秒超时 | **3/5** | 插件拿到的是沙箱化 SDK（tmux、state、logging）。进程隔离避免崩溃。但 SDK 是 OMX 专有的——没有生态可移植性。 |
| **DeerFlow** | 14 层中间件链；每层中间件负责一个关注点 | **3/5** | 中间件模式很干净，方便新增横切关注点。但中间件的执行顺序是隐式且脆弱的——只写在代码注释里。 |
| **OpenHands** | 10 种 condenser 策略、3 个安全分析器、多种 agent 类型、运行时插件 | **3/5** | Condensers 能通过 pipeline 组合。安全分析器可插拔。但正处于 V0/V1 迁移期，扩展面一直在变，让人无所适从。 |
| **Hermes Agent** | Skills（自我改进、基于文件）、memory providers、6 种终端后端 | **3/5** | 自我改进的 skills 很新颖——agent 能创建和修补自己的 skills。但 9,000 行的单体 agent 循环意味着所有东西都互相纠缠。 |
| **Guardrails AI** | Validator Hub（`hub://install` 模式）、reask 循环、server/local 两种模式 | **3/5** | Hub 相当于 validator 领域的 npm。写一个 validator 就是一个独立的 Python 包。但生态是 Guardrails 专用的——validator 不可移植。 |

### Tier 3：受限或初期的可扩展性（评分 1-2/5）

| 项目 | 扩展模型 | DX 评分 | 说明 |
|---------|----------------|-----------|-------|
| **oh-my-claudecode** | 用 markdown 文件定义 agent prompt，模型分层路由 | **2/5** | agent 行为可通过 `.md` 文件定制。模型路由可配置。但它本质上是 Claude Code 之上的一个插件——无法独立扩展。 |
| **Claude Code** | 内部工具系统（`buildTool()`）、feature flags、用 CLAUDE.md 承载项目规则 | **2/5** | 40+ 个工具都是纯函数，内部很干净。但没有公开的插件 API。CLAUDE.md 是"配置，而非扩展"。皮套（pet）系统说明他们在琢磨用户粘性，而不是可扩展性。 |
| **MemPalace** | 19 个 MCP 工具、Claude Code hooks | **2/5** | 设计初衷是给其他 agent 用的 MCP server。自身不可扩展——想加新的 memory 策略或宫殿隐喻，只能 fork。 |
| **Lightpanda** | 兼容 CDP 协议——靠"符合标准"来实现扩展 | **1/5** | 并非为扩展而设计。扩展性来自 CDP 协议兼容——凡是能配合 Chrome 的都能配合 Lightpanda。这是可组合性，而非可扩展性。 |
| **MiroFish** | 没有有意义的扩展机制 | **1/5** | 单体 pipeline。想改任何东西都得 fork。真正的引擎实际上是 OASIS 依赖。 |

### 模式总结

**MCP 是伟大的均衡器。** 采用 MCP 的项目（Goose、Cline、Codex CLI、MemPalace）立刻进入了共享的扩展生态。自建专有扩展模型的项目（Dify 的守护进程协议、Guardrails 的 Hub）集成更深，但生态更小。取舍在于：MCP 用深度换广度；专有协议用广度换深度。

**最好的扩展系统都有多个入口。** Goose 有 6 种扩展类型。Pi Mono 有 30+ 事件钩子。Cline 有 hooks、MCP、prompt 变体和 skills。最差的只有一种或一种都没有。开发者想在不同层级上做扩展——有人只想放个配置文件，有人想写完整插件，有人想拦截事件。

---

## 2. 配置复杂度光谱

### 光谱

```
零配置 ◄──────────────────────────────────────────► 需要博士级技能

MemPalace    Claude Code    Hermes    Goose    Pi Mono    Cline    DeerFlow    OpenHands    Codex CLI    Dify
  │              │            │         │         │         │          │            │           │          │
  └─ pip install └─ npm -g    └─ pip    └─ brew   └─ npx    └─ ext    └─ docker    └─ docker   └─ cargo   └─ 7个容器
     + mempalace    + API key    install   + config   + run    install    compose      compose     + build     400+ 环境变量
     .yaml          + go         + go       + go                + 100+    + env         + env       + 3 个平台   1600 行
                                                                 fields    files         files      sandbox      compose
```

### 零配置（5 分钟内，少于 3 个配置项）

| 项目 | 配置说明 | 需要的文件 |
|---------|-------------|-------------|
| **Claude Code** | `npm install -g @anthropic-ai/claude-code` + 设置 `ANTHROPIC_API_KEY`。完事。CLAUDE.md 可选。 | 0-1 个文件 |
| **MemPalace** | `pip install mempalace` + 创建包含 wing/room 结构的 `mempalace.yaml`。 | 1 个文件 |
| **Pi Mono** | `npx @mariozechner/pi-coding-agent` + 设置一个 provider 的 API key。 | 0-1 个文件 |

### 轻量配置（5-15 分钟，约定清晰）

| 项目 | 配置说明 | 需要的文件 |
|---------|-------------|-------------|
| **Goose** | `brew install goose` 或 cargo build。配置放在 `~/.config/goose/`。声明式 providers 就是 JSON 文件。 | 1-2 个文件 |
| **Hermes Agent** | `pip install hermes-agent`。SOUL.md/MEMORY.md/AGENTS.md 与 OpenClaw 一致。`hermes claw migrate` 可导入现有配置。 | 3-5 个文件（工作区） |
| **Guardrails AI** | `pip install guardrails-ai`。validator 通过 `hub://` URI 安装。 | 0 个文件（纯代码配置） |

### 中等配置（15-60 分钟，多个配置文件）

| 项目 | 配置说明 | 需要的文件 |
|---------|-------------|-------------|
| **Cline** | 安装 VS Code 扩展。设置面板在 Plan/Act 两种模式下有 100+ 个字段、40+ 个 provider 配置、hooks 目录、自定义 rules 文件。 | 3-10 个文件 |
| **Codex CLI** | 跨 88 个 workspace crate 执行 `cargo build`。分层配置：global + project + env。三平台沙箱配置。 | 2-5 个文件 |
| **oh-my-claudecode** | 需要先装 Claude Code。然后 npm install OMC。配置 19 种 agent 角色、模型分层、队伍规模。 | 5-10 个文件 |
| **oh-my-codex** | 需要先装 Codex CLI。然后 npm install OMX。配置 30 种 agent 角色、扩缩容策略、hook 插件。 | 5-15 个文件 |

### 重型配置（1 小时以上，默认你懂 DevOps）

| 项目 | 配置说明 | 需要的文件 |
|---------|-------------|-------------|
| **DeerFlow** | 含 2 个后端服务的 Docker Compose。LangGraph 配置 + Gateway API 配置 + 模型 provider 配置 + 中间件顺序。 | 5-10 个文件 |
| **OpenHands** | Docker 部署。要配置 condenser pipeline、安全分析器（GraySwan API key、Invariant 策略）、运行时选择（Docker/K8s/Local）。V0/V1 拆分增加了混乱。 | 10+ 个文件 |
| **Dify** | **1,600 行的 docker-compose.yaml。400+ 个环境变量。** 最少 7+ 个容器。从 30+ 个选项里选向量数据库。插件守护进程配置。SSRF 代理配置。 | 20+ 个文件/env 块 |
| **MiroFish** | Flask + OASIS + Zep Cloud。多服务部署，含模拟配置、平台配置（Twitter/Reddit 时序）、实体配置。 | 10+ 个文件 |

### 模式总结

**约定优于配置（convention-over-configuration）胜出。** Claude Code 的"只需设一个 API key"是黄金标准。Goose 的声明式 providers（添加一个 provider 只需 10 行 JSON）是白银标准。Dify 的 400+ 环境变量则是反面教材——就算每个变量都有文档，如此庞大的配置表面积也会压垮新用户。

**定制税（Customization Tax）是真实存在的。** Cline 支持 40+ provider，也就意味着有 40+ 套配置选项。每多一个 provider，就多一个别人要去理解的配置字段。Goose 的声明式 JSON providers 优雅地解决了这个问题——新 provider 不会增加配置 UI 的复杂度。

---

## 3. 上手体验：从 Git Clone 到跑起来

### 最佳上手案例

| 排名 | 项目 | 首次运行时间 | 为什么有效 |
|------|---------|-------------------|-------------|
|  | **Claude Code** | 约 2 分钟 | 一个 npm install，一个环境变量。无构建步骤。无 Docker。无配置文件。2 分钟就能开始写代码。 |
|  | **Pi Mono** | 约 2 分钟 | `npx` 意味着零本地安装。懒加载 provider 意味着你只用配置真正用到的部分。`shittycodingagent.ai` 把预期管理做得恰到好处。 |
|  | **Guardrails AI** | 约 3 分钟 | `pip install guardrails-ai`。写 5 行 Python。`guard = Guard().use(...)`。Validator 按需安装。 |
| 4 | **Goose** | 约 5 分钟 | macOS 上 `brew install goose`。首次运行有配置向导。声明式 providers 意味着添加一个新 LLM 就是一个 JSON 文件的事。 |
| 5 | **MemPalace** | 约 5 分钟 | `pip install mempalace`。创建一个 YAML。但你需要先有 Claude Code 或另一个 MCP 宿主——它是插件，不是独立软件。 |
| 6 | **Hermes Agent** | 约 5 分钟 | `pip install`。如果从 OpenClaw 迁移过来，`hermes claw migrate` 会导入你现有的工作区。文件结构熟悉。 |

### 配置复杂的项目（值得投入）

| 排名 | 项目 | 首次运行时间 | 复杂在哪 |
|------|---------|-------------------|----------------|
| 15 | **Dify** | 30-60 分钟 | 7+ 个 Docker 容器。从 30+ 个选项中挑选向量数据库（选择困难症）。400+ 环境变量。Nginx、Redis、PostgreSQL、Celery 全都不能出错。 |
| 14 | **MiroFish** | 20-40 分钟 | Flask + OASIS + Zep Cloud。三个外部服务。模拟配置并不简单。Windows 编码问题需要 monkey-patch `open()`。 |
| 13 | **Codex CLI** | 15-30 分钟 | 编译 88 个 workspace crate 的 Rust。Cargo + Bazel 双构建系统。三平台沙箱搭建。这绝不是"周末就能提的 PR"型代码库。 |
| 12 | **OpenHands** | 15-30 分钟 | 必须用 Docker。V0/V1 拆分意味着文档可能引用已废弃的路径。Condenser pipeline 配置强大，但对新手来说过于复杂。 |
| 11 | **Lightpanda** | 15-30 分钟 | 从源码用 Zig 构建。依赖 html5ever 的 Rust FFI。V8 集成。这是浏览器引擎，不是 `pip install`。 |

### 模式总结

**包管理器就是 DX。** `npm -g`、`pip install`、`brew install`、`npx`——凡是走标准包管理器分发的项目都在上手体验上赢了。凡是要求 `git clone` + 从源码构建的项目都输了。Codex CLI 的 88-crate Rust workspace 技术上令人敬佩，但对上手来说太吓人。

**"元插件"陷阱。** MemPalace、oh-my-claudecode、oh-my-codex 都是必须先装一个宿主 agent 才能用的插件。这把上手表面积翻了一倍：装宿主、配宿主、装插件、配插件。每多一层依赖就多一个流失点。

---

## 4. 定制悖论：支持每一个 provider vs 把某一个做到最好

### 光谱

| 策略 | 项目 | 权衡 |
|----------|----------|----------|
| **只做一个 provider，做到极致** | Claude Code（只用 Anthropic） | 零配置。深度集成。feature flags、流式工具执行、prompt 缓存——都为单一 API 做了优化。但厂商锁定是彻底的。 |
| **选一个做优化，允许替换** | DeerFlow、MiroFish | 针对一个 provider 优化，但架构上支持其他。维护成本低于"全都支持"。 |
| **全支持，且抽象得好** | Goose（registry + 声明式 JSON 下 30+）、Pi Mono（懒加载下 10+） | 干净的抽象让多 provider 支持可维护。Goose 的 canonical model registry 统一了各 provider 间的模型名。Pi 的懒加载让没用的 provider 零成本。 |
| **全支持，暴力堆实现** | Cline（43 个 provider 类）、OpenHands（走 LiteLLM） | Cline 有 43 个独立的 provider 实现——每个都有自己的 SDK、错误处理、流式适配。那就是 43 个要维护的类。LiteLLM 做了抽象，但多了一个依赖。 |

### 数据说明了什么

**Claude Code 的单 provider 策略，是用缺陷包装起来的竞争优势。** 因为只针对 Anthropic，他们能做到多 provider agent 做不到的事：消除代码路径的编译期 feature flags、针对 Claude 特定响应格式优化的流式工具执行、为 Anthropic API 调校的 prompt 缓存。而每个多 provider agent 都只能向最低公分母看齐。

**Goose 的声明式 provider 模式是最好的多 provider 方案。** 添加一个兼容 OpenAI 的 provider 真的只是一个 10 行 JSON 文件。不需要 Rust 代码、不需要编译、不需要提 PR。那个统一各 provider 模型名的 canonical model registry（Anthropic 上的 `claude-3-5-sonnet` = Bedrock 上的 `anthropic.claude-3-5-sonnet`）解决了一个真实的痛点。

**Pi Mono 的懒加载是第二好的。** 动态 import + promise 缓存意味着没用的 provider 启动成本为零。把游戏引擎的纹理流式加载用在 LLM provider 加载上。但每个 provider 仍然是原生 TypeScript 实现——比 JSON 声明维护成本更高。

**Cline 的 43 个 provider 类是一颗维护定时炸弹。** 跨 provider 有 3,000+ 行格式转换代码。每个 provider 在工具调用格式、思考 token、流式分块上都存在微妙差异。`ApiConfiguration` 类型有 100+ 字段。这就是"支持一切"的代价。

**真正的悖论：** 用户*想要*多 provider 支持（每个 feature request 里都有），但做得最好的项目靠的是把 provider 差异*抽象掉*（Goose 的 registry、Pi 的懒加载），而*不是*逐个实现每个 provider（Cline 的 43 个类）。

---

## 5. 社区架构

### 面向社区设计

| 项目 | 社区信号 | 架构 |
|---------|------------------|-------------|
| **Dify** | 136K stars、21K forks、插件市场、修改过的 Apache license | 市场产生了生态效应。可视化界面降低了非开发者的贡献门槛。但"超过 100 万用户许可证"的要求限制了开源纯度。 |
| **Cline** | 60K stars、走 VS Code 市场分发、hooks + prompt 变体作为贡献点 | Hooks 和 prompt 变体是摩擦最小的贡献路径。`.clinerules/` 目录是社区贡献的 agent 配置。Provider 适配器吸引了大量集成类 PR。 |
| **OpenHands** | 71K stars、8.9K forks、6 种 agent 类型、多运行时支持 | 多种 agent 类型允许研究者型贡献。GitNexus Index（21K 节点、67K 边）表明有大量的贡献者分析。但 V0/V1 迁移造成了贡献混乱。 |
| **Goose** | 37K stars、移交 AAIF 基金会治理、扩展 registry | 基金会治理表明长期运营社区的意图。基于 MCP 的扩展意味着社区工具是标准的，而非 Goose 专有。 |
| **Codex CLI** | OpenAI 背书、Apache-2.0、带贡献指南的 `AGENTS.md` | `AGENTS.md` 明确写着"抵制往 codex-core 里加代码！"——引导贡献者去该去的地方。插件市场正在成型。但 Rust 抬高了门槛。 |

### 个人/小团队项目

| 项目 | 社区信号 | 现实 |
|---------|------------------|---------|
| **Pi Mono** | 32K stars，但 `scripts/oss-weekend.mjs` 会在重构期间自动关闭外部 PR | 单人项目（Mario Zechner/badlogic）。主动用"OSS 周末模式"管理社区预期。毫不伪装自己是社区驱动。 |
| **oh-my-claudecode / oh-my-codex** | 24K/20K stars、同一开发者（Yeachan Heo） | 一位高产得惊人的开发者。star 数反映的是概念本身的吸引力，而非社区深度。看不到贡献指南。 |
| **MemPalace** | 4 天 30K stars、明星联合作者（Milla Jovovich） | star 暴涨由明星 + 营销驱动。60 个源文件、不足 40K 行。社区已经在 AAAK 基准上发现了问题——4 天内发布了修正。透明度值得肯定。 |
| **MiroFish** | 50K stars、60 个源文件、零测试文件 | star 数对代码量的比率很不寻常。浅克隆里看不到任何社区贡献。没有贡献指南。 |

### 模式总结

**star 数 ≠ 社区健康度。** MiroFish（50K stars、零测试、无贡献指南）对比 Goose（37K stars、基金会治理、MCP 标准扩展）。Star 衡量的是营销触达；forks、PR 和扩展 registry 衡量的才是社区健康度。

**最好的社区架构让贡献在多个层级上都变得容易：**
- **配置层：** 放一个 JSON 文件（Goose 声明式 providers）、一个 markdown 文件（Cline rules）、或一个 YAML（MemPalace 宫殿结构）
- **脚本层：** 写一个 shell 脚本 hook（Cline、Codex CLI）或一个 MJS 插件（oh-my-codex）
- **代码层：** 为新的 provider、工具或 condenser 实现一个 trait/interface（Goose、OpenHands）

只允许代码层贡献的项目（MiroFish、Lightpanda、Codex CLI 的 Rust 核心）门槛更高、贡献者更少。

---

## 6. 2025-2026 年新兴的 DX 模式

### 模式 1："约定文件"（用 .md 作为配置）

| 约定 | 使用的项目 | 作用 |
|-----------|------------------|-------------|
| `CLAUDE.md` | Claude Code | 面向 agent 的项目规则、偏好、约束 |
| `AGENTS.md` | OpenClaw、Hermes Agent、Codex CLI | agent 行为配置、贡献指南、工作区结构 |
| `SOUL.md` / `MEMORY.md` / `USER.md` | OpenClaw、Hermes Agent | agent 身份、持久记忆、用户画像 |
| `.clinerules/` | Cline | 用 markdown 实现的按项目 agent 配置 |
| `.omx/hooks/` | oh-my-codex | hook 插件目录约定 |

**洞察：** 用 markdown 文件作为 agent 配置，对 AI agent 而言就是它的 `package.json` 时刻。它人类可读、可版本控制、LLM 可解析。agent 从一个开发者可以编辑的文件里读取自己的指令。没有 YAML schema、没有 JSON 校验、没有构建步骤。用自然语言写下你想要的就够了。

### 模式 2：MCP 作为通用扩展协议

| 项目 | MCP 用法 |
|---------|-----------|
| **Goose** | MCP 就是它的扩展系统。全部 6 种扩展类型都讲 MCP。 |
| **Cline** | `use_mcp_tool`、`access_mcp_resource`、`load_mcp_documentation` 作为内置工具 |
| **Codex CLI** | MCP server 模式（`codex mcp`）、客户端集成 |
| **MemPalace** | 以 MCP server 形式发布（19 个工具） |
| **DeerFlow** | 用 MCP 做外部工具集成 |

**洞察：** MCP 之于 agent 工具，就像 HTTP 之于 Web 服务——创建了一个让独立开发的组件可以互操作的通用协议。早早上 MCP 的项目（尤其是 Goose）用最少的代码换到了最大的扩展生态。自建专有扩展协议的项目（Dify 的插件守护进程、Guardrails 的 Validator Hub）集成更深，但生态更小。

### 模式 3：自我改进的 Skills

| 项目 | 模式 |
|---------|---------|
| **Hermes Agent** | 复杂任务后自动创建 skills，使用中通过定向 `patch` 操作自我改进，编辑后做安全扫描 |
| **OpenClaw** | 带市场、社区 skills、SKILL.md 约定的技能系统 |
| **Codex CLI** | Markdown 驱动的 skills、技能市场 |

**洞察：** skill 模式把 agent 能力视为可版本化、可发现、可演化的产物。与静态工具定义不同，skills 可以由 agent 自己创建、在使用中改进、并跨社区共享。这就是"agent 从经验中学习"以文件管理的方式落地，而非神经网络微调。

### 模式 4：多模型编排

| 项目 | 模式 |
|---------|---------|
| **oh-my-claudecode** | Claude（主导）+ Codex（代码审查）+ Gemini（UI）配合 Haiku/Sonnet/Opus 分层路由 |
| **oh-my-codex** | 30 种 agent 角色，按任务复杂度分配模型档位 |
| **Cline** | Plan/Act 模式使用不同 provider——思考和执行用不同模型 |
| **Pi Mono** | 带"隐身模式"优化的多 provider |

**洞察：**"一模型通吃"的时代正在结束。成熟的 agent 系统会根据成本、能力、延迟要求，把不同子任务路由给不同模型。用 Haiku 做批判（$0.25/M tokens）而不是用 Opus（$15/M tokens），对一个不需要深度推理的任务就是 60 倍的成本削减。模型分层路由正在成为一等公民级的架构关注点。

### 模式 5：结构化上下文管理

| 项目 | 策略 |
|---------|----------|
| **Claude Code** | 4 层级联（HISTORY_SNIP → Microcompact → CONTEXT_COLLAPSE → Autocompact） |
| **OpenHands** | 10 种可组合进 pipeline 的 condenser 策略 |
| **Hermes Agent** | 5 步压缩（prune → protect head → protect tail → summarize middle → iterate） |
| **Goose** | 在 80% 时 eager compaction + 后台工具对摘要 |
| **MemPalace** | 4 层记忆栈（Identity → Essential → On-Demand → Deep Search） |

**洞察：**"满了就摘要"作为唯一策略已经过时了。现在每个严肃的 agent 都有多层次的上下文管理。做得最好的（OpenHands 的 10 种可组合 condensers、Claude Code 的 4 层级联）把上下文管理当作一等公民的 pipeline，而不是事后补救。MemPalace 的贡献是把操作系统内存分层隐喻（cache → RAM → disk）套用到了 agent 记忆上。

### 模式 6：约定文件目录作为扩展点

| 项目 | 约定 |
|---------|-----------|
| **Goose** | `providers/declarative/*.json` —— 放一个 JSON 文件，得到一个新 provider |
| **Cline** | `.cline/hooks/` —— 放一个 shell 脚本，得到一个生命周期 hook |
| **oh-my-codex** | `.omx/hooks/` —— 放一个 MJS 文件，得到一个事件插件 |
| **oh-my-claudecode** | `agents/*.md` —— 放一个 markdown 文件，得到一个 agent 新角色 |

**洞察：** 文件系统正在变成扩展 registry。没有 API 调用、没有包管理器、没有市场——只要往正确的目录里丢一个文件。这是把约定优于配置应用到了 agent 扩展上，也是所有扩展模型中摩擦最小的。

---

## 7. 给 AI Agent 工具开发者的五条 DX 经验

### 1. 5 分钟内从零配置到首次见效——否则你就输了

Claude Code（`npm -g` + 一个环境变量）和 Pi Mono（`npx`）证明：最好的 DX 就是没有 DX。每一个配置文件、每一个 Docker 容器、每一个环境变量都是一个流失点。Dify 的 400+ 环境变量和 7+ 容器就是反面教材。**经验法则：如果一个开发者没法用一条终端命令就获得价值，你的上手体验就有问题。**

制胜模式：让 happy path 零配置，让高级配置只在需要时才浮出水面。Goose 的首次运行配置向导和 Pi 的懒加载 provider 都遵循这一点——按需、按时候配置你需要的东西。

### 2. 可扩展性需要在多个技能层级提供多个入口

最好的扩展系统同时服务于三类人：
- **调参党（tweaker）：** 放一个配置文件（JSON provider、markdown rules、YAML schema）——无需代码
- **自动化党（automator）：** 写一个 shell 脚本或小插件（hooks、MJS 文件）——少量代码
- **开发者党（builder）：** 实现一个 trait/interface 并提 PR（新 provider、新工具、新 condenser）——完整代码

只支持开发者党（builder）的项目（Lightpanda、Codex CLI 的 Rust 核心）贡献者池极小。三类都支持的项目（Goose、Cline、Pi Mono）在相对其体量而言欣欣向荣的生态。

### 3. MCP 是 Agent 扩展界的 HTTP——要么采纳它，要么自建护城河

存在两条可行策略：
- **采纳 MCP：** 免费获得整个生态。你的扩展能和每个兼容 MCP 的 agent 协同。Goose 证明了这条路走得通——他们的扩展系统是我们调研中最灵活的，因为把扩展交给了标准。
- **自建专有：** 用更小的生态换取更深的集成。Dify 的插件市场和 Guardrails 的 Validator Hub 都制造了转换成本。但你得大到足以支撑一个生态（136K stars 的 Dify 可以；6.6K 的 Guardrails 有风险）。

没有中间路线。半采纳 MCP 同时又维护一套专有系统，意味着你要维护两套系统。

### 4. 对 AI 原生工具而言，Markdown 文件就是新的配置文件

`.md`-即-配置模式（CLAUDE.md、AGENTS.md、SOUL.md、.clinerules）是 AI agent 时代最具意义的 DX 创新。它有效是因为：
- **LLM 能读。** 无需解析、无需 schema 校验——agent 直接读文件就行。
- **开发者能写。** 不会犯 YAML 缩进错误、JSON 语法错误。
- **版本控制喜欢它。** 干净的 diff、有意义的提交信息、可以开分支。
- **AI 也能写。** Hermes 的自我改进 skills 就是 agent 自己编辑的 markdown 文件。

这就是 AI 原生配置本应工作的方式：人类可读、机器可读、两边都能编辑。

### 5. 真正的 DX 护城河不是功能——而是扩展生态

Dify 坐拥 136K stars，不是因为它架构最好（它甚至可以说过于复杂），而是因为它有插件市场、30+ 向量数据库集成，以及非开发者也能用的可视化界面。Cline 有 60K stars，不是因为它代码最干净（它有一个 3,756 行的 god object），而是因为它有 40+ provider 适配器、hooks、MCP 集成和 VS Code 市场分发。

**模式：** 用零配置快速交付一个有用的东西。然后构建扩展系统，让它对每个人的具体场景都有用。功能吸引用户，扩展生态留住用户。Claude Code 是验证规则的例外——它能承担"不可扩展"的代价，是因为 Anthropic 同时掌控着模型和工具。其他所有人都需要一个生态。

---

## 汇总矩阵

| 项目 | 扩展 DX (1-5) | 配置复杂度 | 上手速度 | Provider 策略 | 社区设计 |
|---------|-------------------|-------------------|-------------------|-------------------|-----------------|
| Claude Code | 2 | 零配置 |  2 分钟 | 单一（Anthropic） | 专有 |
| Cline | 4 | 中-重 |  10 分钟 | 43 个 provider（暴力堆） | VS Code 市场 |
| Codex CLI | 4 | 中 |  15-30 分钟 | 多（带 Guardian） | OpenAI 背书 |
| DeerFlow | 3 | 重 |  20+ 分钟 | 可配置 | ByteDance 背书 |
| Dify | 4 | 极重 |  30-60 分钟 | 插件市场 | 市场生态 |
| Goose | 5 | 轻 |  5 分钟 | 30+（声明式 JSON） | 基金会治理 |
| Guardrails AI | 3 | 轻 |  3 分钟 | N/A（wrapper） | Validator Hub |
| Hermes Agent | 3 | 轻 |  5 分钟 | 多（基于配置） | OpenClaw 相邻 |
| Lightpanda | 1 | N/A |  15-30 分钟 | N/A（浏览器） | 小团队 |
| MemPalace | 2 | 零配置 |  5 分钟 | N/A（MCP server） | 明星驱动 |
| MiroFish | 1 | 重 |  20-40 分钟 | 单一 + OASIS | 个人项目 |
| oh-my-claudecode | 2 | 中 |  10 分钟 | 多（Claude+Codex+Gemini） | 个人开发者 |
| oh-my-codex | 3 | 中 |  10 分钟 | Codex 原生 | 个人开发者 |
| OpenHands | 3 | 重 |  15-30 分钟 | 多（LiteLLM） | 大型社区 |
| Pi Mono | 4 | 零配置 |  2 分钟 | 10+（懒加载） | 个人开发者 |

---

*属于 [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) 的一部分——对生产级 AI 系统真实工作方式的源码级拆解。*
