# AI Agent 框架对比

<a href="COMPARISON.md">English</a>

我们对比了 15 个 AI Agent 项目，从架构、安全性、上下文策略等多个维度入手——基于源码里真实存在的东西，而非落地页面上宣传的内容。需要更多维度的详细、可筛选对比，请使用交互式工具。

**[交互式对比工具](https://neuzhou.github.io/awesome-ai-anatomy/comparison.html)** —— 可筛选、搜索，并排对比各项目。

| Project | Stars | Language | Key Finding |
|---------|-------|----------|-------------|
| [Dify](dify/) | 136K | Python + TS | graphon 引擎、7+ 容器、30+ 向量数据库、插件守护进程 |
| [Claude Code](claude-code/) | 109K | TypeScript | 4 层上下文级联、隐藏宠物系统（18 个物种） |
| [OpenHands](openhands/) | 71K | Python + TS | 10 个冷凝器、3 层安全、487 行卡死检测器 |
| [Cline](cline/) | 60K | TypeScript | 3,756 行核心、43 个 provider、YOLO 模式、hooks 系统 |
| [DeerFlow](deer-flow/) | 58K | Python + TS | 14 层中间件、基于哈希的循环检测 |
| [MiroFish](mirofish/) | 50K | Python + Vue | LLM 社交模拟充当"集体智能"，核心是 OASIS |
| [Goose](goose/) | 37K | Rust + TS | 以 MCP 为先的总线、5 检查器流水线、30+ 个 LLM |
| [Pi Mono](pi-mono/) | 32K | TypeScript | 游戏引擎式架构、以 Claude Code 身份隐身 |
| [MemPalace](mempalace/) | 30K | Python | 4 层记忆栈、ChromaDB 宫殿隐喻、召回提升 34% |
| [Lightpanda](lightpanda-browser/) | 27K | Zig + Rust | 为 AI Agent 从零打造浏览器，比 Chrome 快 9 倍、内存少 16 倍 |
| [Codex CLI](codex-cli/) | 27K | Rust | 队列对(Queue-pair)架构、Guardian AI 审批、3 系统沙箱 |
| [Hermes Agent](hermes-agent/) | 26K | Python | 自我改进的技能、FTS5 搜索、冻结的记忆快照 |
| [oh-my-claudecode](oh-my-claudecode/) | 24K | TypeScript | 通过文件 IPC 组成的 19-Agent 团队、Haiku 到 Opus 的模型路由 |
| [oh-my-codex](oh-my-codex/) | 19.5K | TypeScript | 30 个 agent、git worktree 隔离、自动研究循环 |
| [Guardrails AI](guardrails-ai/) | 6.6K | Python | Validator Hub、reask 自纠错循环、8 种 OnFailAction 变体 |

---

*隶属于 [awesome-ai-anatomy](https://github.com/NeuZhou/awesome-ai-anatomy) —— 从源码层面剖析生产环境 AI 系统实际运作方式的仓库。*
