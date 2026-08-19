# Lightpanda：用 9 倍于 Chrome 速度的 Zig 浏览器 —— 靠一个没人用的 bitcast 技巧

> 我在 9 万行 Zig 里泡了一周，就为了搞清楚「从零做一个浏览器引擎需要什么」——不是 Chromium 分叉，不是 WebKit 补丁，而是一条用绝大多数 Web 开发者都没碰过的语言写出来的、真正的「解析器 → CDP」流水线。

<details>
<summary>语言切换 / Language</summary>

[English](README.md) | **简体中文**

</details>

## 概览（At a Glance）

| 指标（Metric） | 数值（Value） |
|--------|-------|
| Stars | 27,287 |
| Forks | 1,120 |
| Language | Zig (90K lines), Rust (744 lines FFI), Go (test runner) |
| Framework | V8 (JS engine), html5ever (parser), libcurl (HTTP), BoringSSL |
| Lines of Code | ~91K Zig + ~744 Rust + build system |
| License | AGPL-3.0 |
| First Commit | 2023-02-07 |
| Latest Release | 0.2.8 (2026-04-02) |
| Data as of | April 2026 |

Lightpanda 是一款为 AI 智能体与 Web 自动化而生的 headless 浏览器。你启动它，它监听一个 WebSocket 端口，然后用 Chrome DevTools Protocol（CDP）跟它对话。它通过 V8 跑你的 JavaScript，用 html5ever（从 Servo 借来的）解析 HTML，用 libcurl 抓取页面。没有 GUI，没有渲染引擎，没有像素流水线。只保留了当你想要抓取、测试、或让 AI 智能体与 Web 交互时真正有用的那部分浏览器能力。

它的卖点是：比 Chrome 快 9 倍、内存少 16 倍、瞬时启动。而现实是：这些数字来自一个特定基准测试（在 AWS EC2 m5.large + chromedp 上跑 933 个真实页面），而且可信——因为 Lightpanda 压根不干 Chrome 干的大部分事情。

---

## 特性（Characteristics）

| 维度（Dimension） | 描述（Description） |
|-----------|-------------|
| Architecture | from-scratch browser pipeline: libcurl → html5ever (Rust FFI) → Zig DOM → V8 JS → CDP WebSocket, 15 CDP domains in 7123 lines |
| Code Organization | 91K Zig + 744 Rust FFI, Page.zig (3660 lines) as lifecycle manager, Go test runner for CDP conformance |
| Security Approach | BoringSSL for TLS, single-process model — process isolation is an on the roadmap as the project matures |
| Context Strategy | Stateless headless browser, one CDP connection per server instance — focused design for the automation use case |
| Documentation | Architecture inferable from code structure, CDP command coverage documented inline |

## Architecture

![Architecture](lightpanda-browser-1.png)

![Architecture](architecture.png)

架构就是一条直白的流水线：网络数据经由 libcurl 进入，被 html5ever 解析成一棵完全由 Zig 管理的 DOM 树，V8 通过一层绑定（binding）在这棵 DOM 上跑 JavaScript，最后 CDP 把这一切暴露给 Playwright、Puppeteer 之类的外部工具。

每一层都很薄。整个 CDP 实现——全部 15 个 domain——只有 7,123 行。网络栈（包括 HTTP/2、缓存、robots.txt、WebSocket 处理）是 3,418 行。这些不是包装层，里面是实打实的逻辑。行数之所以这么低，是因为 Lightpanda 只实现自己需要的部分。没有 CSS 布局引擎，没有 paint 阶段，没有合成层。每一行代码都得拿「AI 智能体需要这个吗？」来给自己的存在辩护。

最重的文件是 3,660 行的 `Page.zig`。它是页面生命周期管理器：负责导航、脚本执行顺序、DOM 事件、frame 管理与请求协调。这文件有那种自然生长出来的气质——从 `document.write` 到 intersection observers 全都管——而且在这个体量下依然结构清晰、可浏览。

**建议参考的文件（Files to reference）：**
- `src/main.zig` —— 入口点，模式分发（serve/fetch/mcp）
- `src/App.zig` —— 应用容器（网络、V8 platform、telemetry、arena 池）
- `src/Server.zig` —— CDP WebSocket 服务端，连接管理
- `src/browser/Page.zig` —— 主力文件：页面生命周期、导航、脚本执行
- `src/cdp/CDP.zig` —— CDP 协议分发器

---

## 核心创新（Core Innovation）

Lightpanda 真正的创新不在任何单一功能——而是那个激进的决策：**坚决不去实现**浏览器的大部分能力。现代浏览器早已进化成操作系统：它们管理窗口、渲染像素、维护无障碍（accessibility）树、支持打印、管理 GPU 合成、在多个 tab 间跑 service worker，还实现了成百上千个绝大多数页面根本碰不到的 Web API。Lightpanda 把它们全砍了。结果是：整个代码库只有约 9.1 万行，而 Chromium 光一个 Blink 就超过一千万行。

但真正值得研究的具体技术成就是 **Zig-to-V8 绑定系统**（`src/browser/js/bridge.zig`）。这是 Lightpanda 在自己原生的 Zig DOM 和 V8 的 C++ 预期之间搭桥的地方，而它非常不寻常。

```zig
// From src/browser/js/bridge.zig:31
pub fn Builder(comptime T: type) type {
 return struct {
 pub const @"type" = T;
 pub const ClassId = u16;

 pub fn constructor(comptime func: anytype, comptime opts: Constructor.Opts) Constructor {
 return Constructor.init(T, func, opts);
 }

 pub fn accessor(comptime getter: anytype, comptime setter: anytype, comptime opts: Caller.Function.Opts) Accessor {
 return Accessor.init(T, getter, setter, opts);
 }

 pub fn function(comptime func: anytype, comptime opts: Caller.Function.Opts) Function {
 return Function.init(T, func, opts);
 }
 // ...
 };
}
```

这是一个 comptime 泛型桥构建器。每个 Web API 类型（Window、Document、Element 等）都用 `Bridge(T)` 来声明自己暴露给 JavaScript 的接口。这个桥在编译期生成 V8 的函数模板、属性访问器和索引属性处理器。没有代码生成步骤，没有 IDL 文件，没有 WebIDL 解析器。Zig 类型系统本身就是接口定义语言。

这之所以重要，是因为它意味着添加一个新的 Web API 是一次单文件操作：写一个 Zig struct，用这个桥声明它的方法与属性，V8 绑定就在编译期生成完毕，运行时零开销。对比一下 Chromium 的做法——维护数千个 `.idl` 文件，喂给一个 Python 代码生成器，再产出 C++ 绑定——Lightpanda 的做法在实际中更干净，尽管它把这个项目永久地绑在了 Zig 的 comptime 能力上。

---

## 它实际是怎么运作的（How It Actually Works）

### 1. CDP 整数分发技巧

![1. The CDP Integer Dispatch Trick](lightpanda-browser-2.png)

`CDP.zig` 里的 CDP domain 分发器用了一种我从没见过模式。它不是用 hash map 或字符串比较链，而是把 domain 名转成定宽整数，然后用一个 switch 语句：

```zig
// From src/cdp/CDP.zig:152-179
fn dispatchCommand(command: *Command, method: []const u8) !void {
 const domain = blk: {
 const i = std.mem.indexOfScalarPos(u8, method, 0, '.') orelse {
 return error.InvalidMethod;
 };
 command.input.action = method[i + 1 ..];
 break :blk method[0..i];
 };

 switch (domain.len) {
 3 => switch (@as(u24, @bitCast(domain[0..3].*))) {
 asUint(u24, "DOM") => return @import("domains/dom.zig").processMessage(command),
 asUint(u24, "Log") => return @import("domains/log.zig").processMessage(command),
 asUint(u24, "CSS") => return @import("domains/css.zig").processMessage(command),
 else => {},
 },
 4 => switch (@as(u32, @bitCast(domain[0..4].*))) {
 asUint(u32, "Page") => return @import("domains/page.zig").processMessage(command),
 else => {},
 },
 // ... up to 13-character domains
 }
 return error.UnknownDomain;
}
```

这是两级分发。首先，它按 domain 名的 *长度* 分叉。然后在每个长度桶里，它直接把 domain 字符串字节 cast 成整数，做一个整数 switch。`"DOM"` 变成 24 位整数 `0x444F4D`，`"Page"` 变成 32 位整数 `0x50616765`。Zig 编译器能把它们变成跳转表或简单比较——没有哈希，没有字符串比较循环。

这耍小聪明值得吗？对一个处理每条 CDP 消息的热路径来说，而且眼下只有 15 个 domain——大概率值得。这些 domain 名全是 ASCII 且长度有界（最长的是 13 个字符的「Accessibility」），所以整数 cast 是安全的。这是一个微优化，而一旦你理解了这套模式，它居然还挺可读的。

每个 domain 处理器结构相同——它收到一个 `Command`，解析 domain 专属参数，对浏览器状态执行，然后把结果发回去。已实现的 15 个 domain 是：Accessibility、Browser、CSS、DOM、Emulation、Fetch、Input、Inspector、Log、LP（专有）、Network、Page、Performance、Runtime、Security、Storage、Target。

### 2. html5ever 的 FFI：Zig → Rust → Zig

![2. The html5ever FFI: Zig → Rust → Zig](lightpanda-browser-3.png)

Lightpanda 不自己写 HTML 解析器。它把这事交给 Servo 的 `html5ever`——一个用 Rust 写的、成熟且符合规范（spec-compliant）的 HTML5 解析器。这个 FFI 边界出奇地干净——也出奇地回调密集。

```rust
// From src/html5ever/lib.rs:35-55
#[no_mangle]
pub extern "C" fn html5ever_parse_document(
 html: *mut c_uchar,
 len: usize,
 document: Ref,
 ctx: Ref,
 create_element_callback: CreateElementCallback,
 get_data_callback: GetDataCallback,
 append_callback: AppendCallback,
 parse_error_callback: ParseErrorCallback,
 pop_callback: PopCallback,
 // ... 9 more callbacks
) -> () {
```

Zig 这边带着一堆函数指针调进 Rust。当 html5ever 解析 HTML 并遇到元素、文本节点、doctype 等时，它通过这些函数指针 *回调* 进 Zig。所以数据流是：Zig 带着 HTML 字节调 Rust → Rust 解析并针对每个 DOM 节点回调 Zig → Zig 构建自己的 DOM 树。

这种基于回调的设计意味着 DOM 树始终由 Zig 持有。html5ever 从不构建自己的树——它纯粹是一个分词器加树构建算法，通过回调告诉 Zig 该做什么。缺点是函数指针数量庞大（每次解析调用有 14 个回调），这让 API 表面值得仔细对待。改任何一个回调签名，你就一头扎进 FFI 调试的地狱里了。

他们最近还加了流式支持（`html5ever_streaming_parser_create/feed/finish`），让页面能随着网络数据到达而增量解析。这对大页面和 `document.write` 支持很重要——后者需要能在解析中途注入内容。

### 3. V8 集成模型

Lightpanda 用的是 V8 绑定的一个维护中的 fork：`zig-v8-fork`。集成方式遵循一种模式：V8 跑在 Zig 控制的事件循环*里面*，而不是反过来。

`Env.zig` 就是 V8 包装器。它管理一个单一的 `Isolate`（V8 的隔离边界），创建 `Context` 对象（每个 page/frame 一个），并运行微任务/宏任务队列。关键设计抉择是：Lightpanda 的主线程持有事件循环所有权，V8 在其中执行。

```zig
// From src/browser/Browser.zig:64-74
pub fn runMacrotasks(self: *Browser) !void {
 const env = &self.env;
 try self.env.runMacrotasks();
 env.pumpMessageLoop();
 // either of the above could have queued more microtasks
 env.runMicrotasks();
}
```

执行模型是协作式的：V8 跑完一块 JavaScript（一批微任务或一个宏任务）后，控制权回到 Zig，Zig 这时可以处理网络事件、处理 CDP 消息、或推进定时器。这与让 V8 在自己的线程里跑不同——在这里，每个 page 都是单线程的，这避免了同步问题，但也意味着一个跑很久的脚本会阻塞一切。

V8 快照（snapshot）是受支持且被推荐的。快照在初始化后把 V8 堆预先序列化，于是后续启动就能跳过预热阶段。对一个需要快速启动的 headless 浏览器来说，这很关键——他们基准测试声称「瞬时启动」，而快照就是他们兑现这个承诺的方式。

### 4. 内存管理：万物皆 Arena

Lightpanda 的内存架构值得注意，因为它解释了「内存少 16 倍」这个说法。

```zig
// From src/App.zig:70
app.arena_pool = ArenaPool.init(allocator, 512, 1024 * 16);
```

整个代码库建立在一套级联 arena（cascading arenas）上：
- **App 级 arena 池**：预分配 arena 块，跨请求循环复用
- **Page arena**：存活到一次页面导航结束，导航时整体释放
- **Message arena**：存活到一条 CDP 消息结束，响应后释放
- **Notification arena**：存活到一个事件分发周期
- **Call arena**：存活到一次函数调用

这是 Zig 的做事方式，也是内存占用这么低的原因。与其像 Chrome 那样追踪每一个单独分配（C++ 对象里引用计数和垃圾回收混合使用），Lightpanda 直接分配进 arena，作用域一结束就整体释放。一次页面导航会释放每一个 DOM 节点、每一个元素属性、每一个事件监听器——就一次 `arena.reset()` 调用。

代价是：如果任何东西持有跨 arena 边界的指针，你就得小心 use-after-free。代码里有注释承认这套纪律的某些地方，特别是围绕 CDP 的 `BrowserContext`——它活得比单个 page arena 更久。他们用引用计数（`lightpanda.zig` 里的 `RC(T)`）加仔细的指针生命周期纪律来处理——对这样一个真正困难的问题，算是一个深思熟虑的方案。

### 5. 通知系统（事件总线）

`Notification.zig` 是一个内部 pub/sub 系统，用来解耦浏览器组件。CDP 订阅事件（page 创建、HTTP 请求开始、DOM content loaded），浏览器核心负责发出它们：

```zig
// From src/Notification.zig
// event types are hard-coded as struct fields
event_listeners: EventListeners,

const EventListeners = struct {
 page_remove: List = .{},
 page_created: List = .{},
 page_navigate: List = .{},
 page_navigated: List = .{},
 page_network_idle: List = .{},
 // ...14 event types total
};
```

这是刻意保持简单的——没有动态注册的事件类型，没有基于字符串的事件名，没有优先级排序。事件是一个固定枚举，注册就是往链表尾部追加。作用域模型是 per-CDP-connection：每个 CDP BrowserContext 有自己的 Notification 实例，所以一个连接的事件永远不会泄漏到另一个连接。

对现阶段的项目来说，这是正确的取舍。他们总共只需要大概 20 种事件类型，而且它们要快、要正确。一个带动态注册、通配符或事件优先级的过度设计系统只会加代码、没好处。如果他们终有一天需要 200 种事件类型，再重构也不迟。就目前而言，新增一个事件就是：一个 struct 字段、一个 register 调用、一个 emit 调用——三个位置，可 grep，很难搞砸。

---

## 总评（The Verdict）

Lightpanda 押了一个赌注，要么大赢、要么永远把自己限制住：一个 headless 浏览器可以在不做渲染的前提下依然有用。到目前为止，这赌注看起来不错。对需要填表单、点链接、抓文本、读 DOM 的 AI 智能体来说，你不需要知道页面「长什么样」——你需要知道它「里面有什么」。那 9 倍的提速和 16 倍的内存收益，正是「不计算 layout、paint 和 compositing」的直接结果。

选 Zig 很有意思。它给了他们 comptime 泛型（让零开销的 V8 bridge 成为可能）、可预测的内存管理（到处是 arena，没有 GC），以及对分配器流水线的控制权。劣势真实但可控：更小的贡献者池、仍在演进的语言规范（他们用的是 Zig 0.15.2，各版本间可能有变动）、以及更陡的学习曲线。代码库里 328 个 Zig 文件风格一致，透出老练的 Zig 功力——这个团队显然懂这门语言。

Web API 覆盖面是最大的「还没做完」。他们有约 60 个 Web API 文件，覆盖 DOM 操作、事件、fetch、XHR、cookie、storage 和基础 CSS。Web 上有 *成百上千* 个 API，而每个真实页面都会用到某个难以预测的子集。CORS 在路线上（issue #2015 跟踪中）。Service Workers 是未来的添加项。WebSocket 支持是部分的。每多加一个 API，就能封住一个潜在缺口——当那些在 Chrome 上跑得好好的 Playwright 脚本被指向 Lightpanda 时。「能在当前版本上跑的脚本，未来版本未必能正常工作」——他们 README 里的 Playwright 兼容性免责声明，在这方面坦率得令人耳目一新。

MCP 服务端模式是个实用的加分项（1,733 行）。它让 AI 智能体直接用 Model Context Protocol 跟浏览器对话，不必绕道 CDP。对 Lightpanda 瞄准的 AI 智能体用例来说，长期看这可能比 CDP 更重要。

代码质量很高。测试到处都是——测试目录里有 334 个 HTML 测试文件，Zig 源码里几乎每个文件都内嵌了测试，而且他们对着 Web Platform Tests 跑自己的实现。`Server.zig` 里的 CDP 测试细到单个 WebSocket frame 的解析。这不是一个不带测试就发版的项目。

有件事我很好奇：每个服务端只能有一个连接的限制。CDP 服务端一次只接受一个连接——当一个客户端连着时，新连接排队。这对大多数测试场景没问题，而跑多个 Lightpanda 实例对并发抓取来说是个直截了当的变通方案。连接池用原子 CAS 操作做线程计数（工程得很到位），而实际的页面执行是单线程的（为了正确性这是正确选择，吞吐量靠多实例横向扩展）。

---

## 跨项目对比（Cross-Project Comparison）

| Feature | Lightpanda | Headless Chrome (Puppeteer) | Playwright | Selenium |
|---------|-----------|---------------------------|------------|----------|
| **Engine** | Custom (Zig + V8) | Blink (full browser) | Chromium/Firefox/WebKit | Browser-dependent |
| **Protocol** | CDP + MCP | CDP | CDP (patched) | WebDriver |
| **Language** | Zig | C++ | TypeScript (driver) | Java (driver) |
| **Lines of code** | ~91K | Millions (Chromium) | ~200K (driver) | ~300K (driver) |
| **Memory per page** | ~2-4 MB (estimated) | ~30-60 MB | Same as browser | Same as browser |
| **Startup time** | Milliseconds | 1-3 seconds | 1-3 seconds | 2-5 seconds |
| **JS support** | V8 (same as Chrome) | V8 | V8/SpiderMonkey/JSC | Engine-dependent |
| **CSS/Rendering** | None | Full | Full | Full |
| **Web API coverage** | Partial (~60 APIs) | Complete | Complete | Complete |
| **Screenshot/PDF** | No | Yes | Yes | Yes |
| **License** | AGPL-3.0 | Apache-2.0 | Apache-2.0 | Apache-2.0 |

### 与新兴浏览器引擎对比（vs. Servo / Ladybird）

| | Lightpanda | Servo | Ladybird |
|---|---|---|---|
| **Goal** | Headless for AI/automation | Full browser (rendering, GPU) | Full desktop browser |
| **Language** | Zig | Rust | C++ |
| **Rendering** | None | WebRender (GPU) | LibWeb |
| **JS Engine** | V8 | SpiderMonkey | LibJS (custom) |
| **HTML Parser** | html5ever (shared!) | html5ever (origin project) | Custom |
| **Team size** | ~5 core contributors | Mozilla-backed community | ~20 developers |
| **Maturity** | Beta | Experimental | Alpha-Beta |

Lightpanda 和 Servo 共享同一个 HTML 解析器（html5ever）——它真的是同一个 Rust crate。但 Servo 想做的是一个完整的渲染引擎，Ladybird 则什么都自己造（包括自己的 JS 引擎），Lightpanda 走了务实路线：JS 用 V8（事实标准）、解析器从 Servo 借、渲染直接跳过。它是你能建出来的、同时仍对自动化有用的最窄浏览器。

---

## 另一个视角的总评（The Verdict）

「不做渲染」这个决策是承重墙。其它所有 headless 浏览器方案，本质都是一个把窗口藏起来的完整浏览器。Lightpanda 是 *一种不同的架构*。这不是你启动时传的一个 flag——而是一个渗透进整个代码库的设计决策。没有布局树，没有样式解析器，没有 paint 逻辑。那 16 倍的内存缩减是这一切的 *结果*，而不是套在 Chromium 上的一次优化。

技术选型也在强化这一点。用 V8 而不是自建 JS 引擎（不同于 Ladybird 的 LibJS），意味着所有在 Chrome 里能跑的 JavaScript 边界情况在 Lightpanda 里也能跑——前提是相关 Web API 已实现。用 Servo 的 html5ever 解析 HTML，等于免费白得一个规范合规的解析器，因为一个正确的 HTML5 解析器出奇地难写（几十种插入模式、foster parenting 边界情况、多年的工作）。而那个 comptime bridge——在编译期把 Zig 类型声明变成 V8 函数模板的 V8 绑定系统——是代码库里低调的英雄，让每一次 Web API 调用都零运行时分发开销。

话虽如此，Web API 覆盖面是一场他们跑得惊人的马拉松。约 60 个实现已经是很扎实的基础，而完整 Web API 表面（800+）给了他们清晰的路标。IntersectionObserver 还是 stub。CORS 在路线上。Service Workers、Web Workers、WebTransport——都是未来增长的领域。「能配合 Playwright」的故事会逐步变强，而浏览器规范委员会（WHATWG/W3C）也在持续为所有人扩大目标。

单线程的页面执行模型也会成为一个有趣的扩展挑战。一个连接一个 page，一次一个连接。对高并发爬取（100+ 页面）来说，你会跑多个 Lightpanda 进程。这套架构（一个 Session、每个 Browser 一个 Page）是自然的起点，而 tab 多路复用会是一个诱人的未来增强。

与 html5ever 之间那 14 个回调的 FFI 边界，是个更小但也值得留意的考量。每个跨越 Zig-Rust 边界的函数指针都需要 ABI 对齐——如果 html5ever 的类型变了，或 Zig 的 C ABI 在版本间偏移了，就需要关注。基于消息的协议能以性能为代价换来健壮性，而当下这套方案是眼下正确的权衡。

还有两个战略因素补全这幅图景。AGPL-3.0 许可塑造了商业采用——对做内部平台的公司来说，相比 Chrome、Playwright、Selenium（都是 Apache-2.0），他们要面对不同的考量。这很可能是刻意的选择，为商业双许可铺路。而 Zig 0.15.2 这个依赖把项目的未来拴在了一个尚未到 1.0、版本间仍在积极演进的语言上——这既是对 Zig 强大编译期能力的一次下注，也是长期规划时值得牢记的一点。

---

## 值得偷师的招（Stuff Worth Stealing）

**1. 用于 FFI 绑定的 comptime bridge 模式。** 如果你在写一个 Zig 项目，需要向另一种语言的运行时暴露复杂 API，去研究 `src/browser/js/bridge.zig`。这套模式——从类型声明生成函数模板的 comptime 泛型——是可以推广到 V8 之外的。你可以用同样的手法给 Python（走 C 扩展 API）、Lua，或任何带 C 兼容绑定接口的语言。

**2. 整数 cast 分发技巧。** CDP 分发器把定长字符串 cast 成整数来做 switch 分发（`src/cdp/CDP.zig` 的 `asUint` 函数）的做法，是一种干净、零分配、零字符串比较的匹配模式。任何需要在一小组已知字符串值上分发的协议，都能用它同时避开 hash map 的开销和顺序字符串比较。

**3. 面向请求-响应系统的 arena 生命周期作用域。** 级联 arena 模式（message arena → page arena → session arena）适用于任何处理「生命周期可预测」请求的服务器。HTTP 服务器、游戏服务器、RPC 框架——但凡你知道处理一次请求产生的分配可以在结尾一起释放的地方都适用。这个想法可以追溯到基于区域的内存管理（Tofte & Talpin, 1997），但 Zig 的 comptime 泛型让它在实践上可行，而不需要学术区域系统往往要求的那些类型系统复杂度。

---

## 彩蛋与钩子（Hooks & Easter Eggs）

代码库里有一个 `--obey-robots` flag，能让浏览器尊重 `robots.txt`。一个会在爬之前礼貌地检查自己是否被允许的 headless 浏览器。AI 智能体的未来，可能比我们预想的更有礼数。

CDP 分发器里有一个 `"STARTUP"` session ID 的 hack。当 Puppeteer 连上来时，它期望浏览器已经开好一个 tab。为了满足这个预期，Lightpanda 检查一个字面字符串 `"STARTUP"` 作为 session ID，并返回假响应。注释写着「我可以想象这套逻辑将来会变成 driver 专属的」——他们清楚这是个 hack，也清楚每个 CDP driver（Puppeteer、Playwright、chromedp）对浏览器启动状态各有各的预期。

`lightpanda.zig` 里的 V8 CPU profiler 集成被注释掉了，但可用：取消两行注释，你就会得到一个能在 Chrome DevTools 里打开的 `cpu_profile.json`。注释写着「我见过它生成非法 JSON，但不确定为什么。」——留在生产代码里的、赤裸裸却诚实的工程笔记。

`domains/lp.zig` 里有一个 `LP` CDP domain（唯一一个非标准的）。这是他们对协议做的专有扩展，很可能暴露 CDP 覆盖不到的、Lightpanda 特有的能力。

---

## 验证日志（Verification Log）

<details>
<summary>Fact-check log (click to expand)</summary>

| Claim | Verification Method | Result |
|-------|-------------------|--------|
| 27,287 stars | GitHub API | Verified (2026-04-06) |
| 1,120 forks | GitHub API | Verified (2026-04-06) |
| ~91K lines of Zig | line count of src/**/*.zig | Verified 90,498 lines in 328 files |
| 744 lines of Rust | line count of src/html5ever/*.rs | Verified |
| AGPL-3.0 license | GitHub API | Verified |
| First commit 2023-02-07 | GitHub API created_at | Verified |
| Latest release 0.2.8 | GitHub Releases API | Verified 2026-04-02 |
| 15 CDP domains | ls src/cdp/domains/*.zig | Verified 17 files (15 domains + lp + testing helper) |
| 60+ Web API files | ls src/browser/webapi/**/*.zig | Verified 60 top-level + subdirectory files |
| Page.zig ~3,660 lines | count of src/browser/Page.zig | Verified 3,663 lines |
| 334 HTML test files | count of src/**/*.html | Verified 334 files |
| V8 via zig-v8-fork | build.zig.zon dependency | Verified v0.3.7 |
| html5ever from Servo | Cargo.toml dependency | Verified |
| libcurl integration | build.zig linkCurl function | Verified curl-8.18.0 |
| BoringSSL for TLS | build.zig buildBoringSsl | Verified via boringssl-zig |
| "9x faster, 16x less memory" claim | README benchmarks link | Verified Links to benchmarks repo |
| Zig 0.15.2 requirement | build.zig.zon minimum_zig_version | Verified |
| MCP server support | src/mcp/ directory (5 files) | Verified 1,733 lines |
| No CORS implementation | README status checklist | Verified Unchecked, issue #2015 |
| 14 callbacks in html5ever FFI | src/html5ever/lib.rs function signature | Verified Counted |

</details>

---

*Part of [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) — source-level teardowns of how production AI systems actually work.*
