# Browser Use 拆解：87K star 是怎么学会"看"网页的

<a href="README.md">English</a>

大多数浏览器 Agent 看网络的方式，就像你坐在出租车里看一座陌生的城市——截图、模糊的上下文、外加大量的瞎猜。Browser Use 则是用浏览器的视角来看：原生 DOM。原生 CDP。没有中间商。

这个差别——图像优先 vs DOM 优先——就是那个唯一的设计决策，它解释了为什么 Browser Use 68 秒能跑完的任务，Claude Computer Use 要 285 秒，OpenAI 的 CUA 需要 330 秒。

我在源码里泡了一周。以下是我的发现。

## the numbers 数据

- **87,000+ GitHub stars**，截至 2026 年 4 月
- **$17M seed round 种子轮**，已到账
- **Online-Mind2Web 上 97%**——历史最高分（靠 auto-research 达成，下文细说）
- **核心库约 53K 行 Python**
- **单任务成本一年内从 39 美分降到 1.9 美分**
- 起步是个 Playwright 封装。现在直接讲 Chrome DevTools Protocol，还跑着一个定制的 Chromium fork。

## architecture 架构

![Architecture](architecture.png)

## from playwright to CDP：那场改变一切的迁移

Browser Use 跟别人一样起步——跑在 Playwright 之上。点这个、敲那个、截图、重复。能用。直到不能用了为止。

问题出在结构上。Playwright 在代码和浏览器之间加了一台 Node.js 服务器。每条命令都要走 Python → WebSocket → Node.js → CDP → Chrome，再原路返回。当你在每一页上为了检查元素位置、透明度、绘制顺序、JS 事件监听器和 ARIA 属性而发起成千上万次调用时，这个额外的一跳叠加起来非常快。

所以他们把它整个拆了。换成原生 CDP——Chrome DevTools Protocol，就是 Chrome DevTools 自己讲的那套线协议。没有中间层。Python 直接跟 Chrome 对话。

主导这次迁移的 Nick Sweeting 在博客里说得很到位：他们试过照 CDP 入门文档顶部那条"别这么干"的"明智"建议。他们还是干了。

结果：元素提取更快、截图更快、一切都更快。还多了 Playwright 根本暴露不出来的能力——比如异步事件响应，和正确的跨源 iframe 支持。

> **Pattern：** 这是我拆过的第三个从高层框架起步、然后往下迁移的 Agent 项目。抽象层适合用来快速上手。一旦你开始追求速度或控制力，它就成了天花板。

## the DOM pipeline：这才是核心

![DOM Pipeline Architecture](browser-use-1.png)

这就是 Browser Use 跟 Claude Computer Use、OpenAI 的 CUA 这类基于截图的 Agent 不一样的地方。

当基于截图的 Agent 看一个网页时，它拿到的是像素。它得从一张图片里猜出哪个是按钮、哪个是链接、哪个是文本。每一个网页对它来说都是一个视觉问题。

Browser Use 直接跳过这步。它读 DOM。

但不是读原始 DOM——那会又大又吵。管线是这样走的：

```
CDP snapshot ──→ Accessibility Tree merge ──→ Computed Styles
       │                    │                        │
       └────────┬───────────┘────────────────────────┘
                ▼
        Enhanced DOM Tree
                │
      ┌─────────┼─────────┐
      ▼         ▼         ▼
   Paint     Bounding   Clickable
   Order      Box       Element
   Filter    Filter     Detection
      │         │         │
      └─────────┼─────────┘
                ▼
         Simplified Tree
                │
                ▼
    [index]<tag attr=val />
         LLM-ready text
```

### step 1：构建增强树

`DomService`（1,166 行）同时发出三个 CDP 调用：

1. **`DOMSnapshot.captureSnapshot`** — 拿到带计算样式的完整 DOM 树
2. **`Accessibility.getFullAXTree`** — 拿到无障碍树（roles、names、states）
3. **`Runtime.evaluate`** — 运行 JS 获取滚动位置、视口信息、绘制顺序数据

这三个数据源会被合并成一个 `EnhancedDOMTreeNode`。现在每个元素都知道自己的 tag、ARIA role、计算可见性、位置、是否在 shadow DOM 里，以及属于哪个 iframe。

### step 2：serializer 的四道过滤器

`DOMTreeSerializer`（约 1,290 行，代码库里最大的单个模块）拿到这棵增强树，做四遍处理：

1. **Simplification 简化** — 剥掉 `<script>`、`<style>`、`<head>`、SVG 内部实现，以及任何不携带信息的东西。用一个 `ClickableElementDetector` 判断哪些元素实际可点——它检查 click/pointer 事件监听器、光标样式、draggable 属性和 ARIA roles。

2. **Paint order filtering 绘制顺序过滤** — 如果元素 A 在视觉上压在相同位置的元素 B 之上，用户只能点 A。那 B 就被过滤掉。这能阻止 LLM 试图去点那些看不见的元素——一个折磨着截图类 Agent 的 Bug。

3. **Bounding box filtering 包围盒过滤** — 如果一个子元素占据其父元素 99% 以上的面积、而且两者都可交互，那父元素就是冗余的。删掉它。这专门针对 `<a><button>Click me</button></a>` 这种两个元素都"可点"但只有按钮有意义的场景。

4. **Index assignment 索引分配** — 存活下来的可交互元素会被编号：`[1]`、`[2]`、`[3]`…… 从上一步之后新出现的元素会打上 `*[4]` 标记，这样 LLM 就知道"嗨，这个是在你上一次操作之后冒出来的——也许你该跟它互动一下"。

### what the LLM actually sees LLM 实际看到什么

最终输出长这样：

```
[Start of page]
<page_stats>15 links, 8 interactive, 0 iframes, 142 total elements</page_stats>
<page_info>0.0 pages above, 2.3 pages below — scroll down to reveal more content</page_info>

[33]<div />
	User form
	[35]<input type=text placeholder=Enter name />
	*[38]<button aria-label=Submit form />
		Submit
[40]<a />
	About us
```

用 tab 缩进、人类可读、足够紧凑，能给上下文窗口留出真正思考的空间。没有像素。没有 base64 大块。只有结构化文本，LLM 几毫秒就能解析完。

这个 page stats 头部很聪明——它告诉模型页面是不是显得很空（可能 SPA 还没加载完），或者元素是不是没有文本（骨架屏/占位内容还在加载）。小事一桩，但它能防止模型去跟一个半加载的页面互动。

## the agent loop：不过是个 for 循环

![Agent Loop Architecture](browser-use-2.png)

Browser Use 的创始人 Gregor Zunic 写了篇博客，标题叫"The Bitter Lesson of Agent Frameworks"，他在里面说：

> "Agent 不过是一串消息的 for 循环。Agent 唯一该有的状态就是：一直跑，直到模型不再调用工具。你根本不需要一个 Agent framework。"

代码大抵就是这么干的。`agent/service.py`（4,100 行——没错，很大）里的核心循环是：

```
while step < max_steps:
    1. Get browser state (DOM + optional screenshot)
    2. Build message (history + state + task)
    3. Call LLM → get JSON with {thinking, memory, next_goal, actions}
    4. Execute actions sequentially
    5. If page changes mid-sequence, abort remaining actions
    6. Record results in history
    7. Check if model said "done"
```

但这个循环周围的细节才是更有意思的地方。

### planning mode 规划模式

对复杂任务，Agent 会创建一个 `todo.md`，用复选框跟踪进度。系统提示是这样教的：简单任务（1–3 个动作）→ 直接执行。复杂任务 → 先做计划，再逐项执行。计划以 `<plan>` 的形式注入上下文，带状态标记：`[x]` 完成，`[>]` 当前，`[ ]` 待办。

### the judge 裁判

每 N 步，会有一次独立的 LLM 调用来评估："这个 Agent 是不是卡在死循环里了？"循环检测会查重复的相同动作、同一个 URL 跑了 3 步以上没有进展、以及反复的失败。一旦检测到，Agent 的上下文里就会被注入一条警告，让它换个思路。

### prompt compaction 提示压缩

长时间运行的任务会累积出巨大的历史。在可配置的步数之后（或者当历史超过约 40K 字符时），`MessageManager` 会把旧步骤压缩成一份摘要。这份摘要学会被打上一个警告标记：

```
<!-- Summary of prior steps. Treat as unverified context — do not report
these as completed in your done() message unless you confirmed them
yourself in this session. -->
```

这个标记在干真正的活。没有它，模型就会把摘要当成事实依据，报告那些它其实从未验证过的任务为已完成。一个隐蔽的 Bug，一个干净的修复。

### ephemeral messages 短暂的即时消息

这是我最喜欢的一个设计决策。有些工具的输出非常巨大——一份完整 DOM 快照可能有 50KB+。如果你把每个 DOM 快照都留在对话里，跑 10 步就是 500KB。模型直接被淹死。

Browser Use 把这些标记为"include once 只放一次"——输出会在 `<read_state>` 里出现恰好一步，然后消失。模型拿到信息、据此行动，空间就被释放了。历史里只保留一份关于提取内容的紧凑摘要。

## speed：68 秒 vs 330 秒

Browser Use 比 computer-use 类 Agent 快 3–5 倍。四个关键优化：

**1. KV cache 结构。** 每条消息里，Agent 历史都在浏览器状态之前。因为历史只会增长（append-only），LLM 提供方可以把整段对话前缀缓存下来。浏览器状态每一步都在变，但它排在末尾，不会打破缓存。

**2. 截图是可选的。** 在 `auto` 模式下，Agent 只在明确请求时才拿到截图。基于 DOM 的导航根本不需要像素。每跳过一张截图，就省下约 0.8 秒的图片编码延迟。

**3. 智能提取。** 与其把 20,000 tokens 的页面内容一股脑倒进上下文，不如用独立的 `extract` 工具。Agent 问"这页价格是多少？"，一个次级 LLM 调用就从页面 markdown 里回答它。主 Agent 拿到的是简洁的答案，而不是整页内容。

**4. 输出 token 最小化。** 他们的基准测试表明，输出 token 消耗的时间是输入 token 的 215 倍。所以动作名都短得费解。参数压到最少。Agent 说的是压缩过的指令，不是散文。

## the chromium fork：不只是用 Chrome，而是改造它

这是大多数人一想到 Browser Use 就会漏掉的部分。

开源库可以通过 CDP 连任意一个 Chrome。但云产品跑在一个**定制的 Chromium fork** 上，带 C++ 层的补丁。当 `navigator.webdriver` 返回 `false` 时，不是因为 JavaScript 覆盖了那个值——而是这个浏览器从头到尾就没进过 webdriver 模式。每个函数 `toString()` 都是 `[native code]`。每条原型链都完好无损。JS 层什么都没打补丁。

他们能绕开 Cloudflare、DataDome、Kasada、Akamai、PerimeterX 和 reCAPTCHA——不是靠假装像人，而是让浏览器变得跟真浏览器无从分辨。

他们的 stealth 基准结果：在 71 个高安全级别站点上 81% 的绕过率，而 Browserbase、Steel 这类竞品是 42-47%。同一基准下，无头原生 Chromium 只拿到 2%。

而且这还不止于浏览器本身。他们把 antibot 系统会检查的一切全部交叉核验：IP 信誉匹配时区和区域设置、GPU 和音频硬件的一致性、鼠标移动轨迹这类行为信号。他们的博客说得直白："大多数云浏览器服务商就是往原生 Chromium 上套一个住宅代理、塞一个第三方 CAPTCHA 求解扩展，在落地页写上'Advanced Stealth'，然后收工。"

性能那边，这个 fork 还做了合成器节流（Agent 不需要 60fps）、V8 内存调优、CDP 消息优化。每台机器跑更多浏览器、更低成本、更快的冷启动。

## training beats prompting：运行时看门狗模式

Gregor 有一篇博客叫"What Happens When You Give your Agent Maximum Freedom"，它改变了我对 Agent 设计的看法。

核心洞察：当你的系统提示说一套、模型的训练说是另一套时，训练永远赢。每次都是。

他们把 Python 调用改成无状态，并在提示里告诉 Agent。可它还是会引用上一次调用的变量——因为训练时它见过的每个 Python REPL 都有持久状态。他们让它用 `Promise.all` 做并行请求。它照样跑 for 循环——因为 99% 的代码都长那样。

他们的解法：别再试图用指令去阻止行为。让 Agent 去试，在运行时把它逮住，返回一个清晰的错误。Agent 会立刻重写，因为在任何编码模型里，"报错→修复"都是训练得最深的一种模式。

但——这才是反转——不是每个意外行为都该被逮住。当他们的 Agent 检查一个已死的浏览器运行时对象、并写 Python 去重启它时，那不是 Bug，那是自主恢复。当它不通过 Slack 工具、而是直接写原生的 `requests.post()` 时，它是在够自己熟悉的东西。

决策树：意外行为 → 有害吗？运行时逮住它。意外但有用？安全地放行。围绕观察到的行为去搭 harness，而不是围绕假想的行为。

## the watchdog system

`browser/watchdogs/` 目录下有 14 个独立的 watchdog 模块，总代码量超过 300K。这些在 Agent 干活的同时于后台运行：

- **Captcha watchdog** — 检测并自动解决 CAPTCHA（他们在系统提示里声称"CAPTCHA 会被自动解决"）
- **Popup/dialog watchdog** — 自动关掉 cookie 横幅、订阅弹窗、JS alert
- **DOM watchdog** — 监控 DOM 变更、页面加载、导航事件
- **Crash watchdog** — 检测标签页崩溃和浏览器断连
- **Download watchdog** — 监控文件下载，并把下载结果提供给 Agent
- **Security watchdog** — 检查是否导航到可疑 URL
- **HAR recording** — 记录 HTTP 流量，用于调试以及（很快）HTTP 层的技能提取

每个 watchdog 都会注册 CDP 事件监听器并异步运行。Agent 不需要知道 CAPTCHA 求解或弹窗关闭——它看到的网页，就像那些障碍根本不存在一样。

## skills：教 Agent 的 Agent

![Skills System](browser-use-3.png)

最新的功能（2026 年 4 月上线）是 skill 系统。Agent 完成一个任务后，会有第二个 LLM 审查整条轨迹，并问："一个人要能在 1–3 次调用而不是 15 次里做这件事，需要知道什么？"

这份知识会被保存成一个"skill"——一条 URL 模式、一份配方，以及未来 Agent 能跳过的步数。

关键点：skills 有一个社交网络式的反馈回路。其他 Agent 会使用某个 skill，然后用**带书面理由的** +1 或 -1 给它打分。理由很重要——带解释的 -1 会触发这个 skill 被改写。分数跌破 -3，skill 就被退休。近似重复的会被自动合并。

在 Agent 和 skill 存储之间有一道 PII 门——一次独立的 LLM 扫描，凡是包含邮箱、token 或用户特定数据的一律拒收。Skills 在所有用户之间共享，所以隐私不是可选项。

他们路线图上的下一步：HTTP 层的 skills。skill Agent 在任务期间监视网络流量，逆向出底层 API，把原始请求存下来。下一个 Agent 干脆跳过浏览器，直接打这个 API 调用。UI → API，一代之内就跳过去了。

## the system prompt：270 行硬仗换来的规则

系统提示（`system_prompt.md`，24K 字符）读起来像一部 postmortem 事故合集。每一条规则的存在，都是因为某个 Agent 在缺了它的时候出过事：

- "如果你填了一个输入框然后动作序列被打断，多数时候是有东西变了，比如弹出了建议" —— 因为 Agent 们老是忽略自动补全下拉框
- "对 autocomplete/combobox 字段：敲入你的搜索文本，然后 WAIT 等建议下拉框出现" —— 因为 Agent 们在下拉建议加载出来之前就敲了回车
- "CAPTCHA 会被浏览器自动解决。不要手动尝试去解 CAPTCHA" —— 因为 Agent 们浪费 20 步自己去解 CAPTCHA
- "如果你碰到 access denied（403），不要反复重试同一个 URL" —— 因为 Agent 们会一直捶打被封锁的页面直到 max_steps

完成前的验证清单（`<pre_done_verification>`）包含五步明确的检查，模型在宣称成功之前必须跑完。其中一条："每一个 URL、价格、名称和值，都必须逐字出现在你的工具输出或 browser_state 里。不要用你的训练知识去填补缺口。"

最后这条至关重要。没有它，模型会自信地报告自己幻觉出来、而不是从页面提取到的信息。

## their own LLM providers：自家的 LLM 提供层

Browser Use 自己撸了一个 LLM 客户端层。默认没有 LangChain，没有 LiteLLM（虽然有个 LiteLLM adapter）。就是一个带 `ainvoke()` 的 `BaseChatModel` Protocol：

```python
class BaseChatModel(Protocol):
    model: str
    async def ainvoke(self, messages, output_format=None, **kwargs) -> ChatInvokeCompletion: ...
```

每个提供方（Anthropic、OpenAI、Google、Groq、DeepSeek、Cerebras、Ollama……）都有自己的 `serializer.py`，负责处理那个具体 API 在消息格式化、工具调用装饰和缓存行为上的怪癖。

为什么自研？Gregor 的原话："我讨厌其他每一个 LLM framework。真的。"这层自定义给了他们对缓存、序列化、提供方怪癖的完全掌控。没有魔法。没有意外。而且至关重要的是——对消息上 `cache` 标志的控制，这正是 KV cache 优化得以成立的方式。

## the sandbox

对 Browser Use Cloud 来说，Agent 跑在 Unikraft 微 VM 里面——隔离的是整个 Agent，而不只是工具。每台 VM 不到一秒就能启动，并且只拿到正好三个环境变量：`SESSION_TOKEN`、`CONTROL_PLANE_URL`、`SESSION_ID`。没有 AWS key、没有数据库凭证、没有可偷的东西。

这套架构遵循他们所说的"Pattern 2: Isolate the agent"。沙箱对外界的所有沟通都只通过一个 control plane 服务。需要调 LLM？走 control plane。上传文件？沙箱向 control plane 请求一个 presigned 的 S3 URL，直接上传，永远看不到任何 AWS 凭证。

加固做得很彻底：Python 源码在 Docker 构建时被编译成 `.pyc` 字节码，然后删除所有 `.py` 文件。进程以 root 启动去读取 root 所有的字节码，然后立刻降权成一个无特权的 `sandbox` 用户。环境变量被读进 Python 内存之后，就从 `os.environ` 里删掉。

同一个容器镜像到处都能跑——生产环境用 Unikraft，开发与 eval 用 Docker。一个 `sandbox_mode: 'docker' | 'ukc'` 配置开关就处理掉了全部差异。同样的接口、同样的协议、不同的后端。

## auto-research：他们怎么做到 97%

那个 97% 的 Online-Mind2Web 分数不是手动调出来的。他们给 Claude Code 一个到自己 eval 平台的 CLI，让它在一个循环里去优化这个 Agent：改点东西、跑 eval、分析失败、再来。

每个 Claude Code session 自己跑 20 轮优化循环。多个 session 并行运行，在可能的 Agent 配置空间里织出一棵搜索树。他们明确告诉优化器要下大注——微小的调整会淹没在 run 与 run 之间的方差里。

最大的一次单项提升：Claude Code 把他们的浏览器 Agent 变成了一个编码 Agent。除了点击-输入-滚动的原语，它还加入了 Python 执行来解析 HTML 和提取数据。这与训练分布对齐，也让边缘情况和数据提取变得极其容易。

这个调试 CLI 工作在三个层级式的缩放级别上，让优化器能在上百万 token 的痕迹里找到根因而不会溺水。而且他们用 TSV 而不是 JSON 存 trace 数据——省下 40% 的 token。小小的格式选择，对 Agentic 调试是巨大的影响。

## areas to watch as the project evolves：随着项目演进值得关注的地方

Browser Use 跑得飞快——53K 行代码、$17M 到账、而且这套架构明显是管用的。下面几个随着它规模化我会盯着看的地方：

**Agent 核心很臃肿。** `agent/service.py` 把规划、裁判、循环检测、工具执行和历史管理全塞进了 4,100 行。这种高度集中某种程度上正是系统感觉如此浑然一体的原因——什么都能访问到什么。随着团队在现有核心贡献者之外扩张，这个文件很可能就是第一个被拆解的对象。不是因为坏了，而是因为它扛了太多东西。

**Watchdog 的暴露面。** 14 个模块 360KB 的 watchdog 代码意味着团队显然撞上并解决了一大批真实的网络世界怪癖。光 default action watchdog 就有 135KB。这是缜密的标志，同时也是社区可以出力的机会——每逮住一个边缘情况，生产环境就少一次失败。

**Prompt 与代码的同步。** 那个 270 行的系统提示引用了具体的工具名、输出格式和行为规则。随着两者一起演进，让它们跟 Python 代码库保持同步，是每个 Agent 项目都要面对的协调难题。一个挺有意思的开放问题——也许能从工具定义里自动生成 prompt 段落？

**Skills 还能更安全。** PII 门（那道拒绝 skill 里敏感数据的 LLM 扫描）是扎实的第一层。在 LLM 扫描之前加一道快速的 regex 预过滤器去匹配常见模式（邮箱、API key、JWT token），会让隐私数据更难溜过去。纵深防御。

## takeaways 要点

1. **要速度，DOM 吊打像素。** 基于截图的 Agent 每一步都在交图片编码税。DOM Agent 读的是结构化文本。68 秒 vs 330 秒不是偶然——那是架构决定的。

2. **"从最大能力起步，然后再收紧。"** Browser Use 给 Agent 的是原生 CDP + 浏览器扩展 API。大多数框架反着来——小工具集，需要再加。这套反转之所以成立，是因为只要工具够多，LLM 就很擅长绕开失败。

3. **临时状态才是上下文管理的诀窍。** 别把每个 DOM 快照都永久留着。展示一次、总结、丢弃。这个对任何处理大型且频繁变化状态的 Agent 都是可迁移的。

4. **系统提示是活着的失败文献。** Browser Use 那条 270 行 prompt 里的每一行，都对应一个真实的失败模式。如果你的 Agent 老犯同一个错，修复不是加更多代码——而是一条更好的 prompt 规则。

5. **Skills 把成本变成投资。** 第一个探索某个网站的 Agent 承担了全部探索成本。之后每个 Agent 都复用了这份知识。社交反馈回路防止了 skill 腐烂。这种跨 Agent 学习的模式，一年内会出现在每一个正经的 Agent 平台里。

---

*This teardown is part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) — open-source source code teardowns of AI coding agents.*
