# 为 Awesome AI Anatomy 做贡献

[English](CONTRIBUTING.md)

感谢你想来贡献！下面是方式说明。

## 🐛 修正错误

在 teardown 中发现了事实性错误？提交一个 PR，包含：
- 具体有误的表述
- 正确信息的证据
- 源代码或文档的链接

## 🔍 完善现有 Teardown

- 补充缺失的架构细节
- 改进图表
- 添加基准数据
- 翻译成其他语言

## 💡 建议要拆解的项目

开一个 issue，打上 `project-suggestion` 标签：
- 项目名称和仓库 URL
- 它在架构上有什么值得关注的亮点
- 大致代码行数
- 你希望得到解答的问题

## ✍️ 撰写新的 Teardown

想做一次完整的 teardown？太棒了。方式如下：

1. Fork 仓库
2. 使用 [TEMPLATE.md](.github/TEMPLATE.md) 创建 `project-name/README.md`
3. 包含：
   - 带有已核实数据的「一览（At a Glance）」表格
   - 带有一张或多张 Mermaid 图的架构概览
   - 带有代码引用（code references）的核心创新分析
   - 「结论（The Verdict）」（正负面混合，而不是分开列表）
   - 跨项目对比表
   - 验证日志（所有数字都已核对事实）
4. 对照 TEMPLATE.md 中的质量检查清单逐项过一遍
5. 提交 PR

## 🌍 翻译

帮忙翻译现有的 teardown。在项目文件夹中创建 `README.{lang}.md`。

## 质量标准

- 所有主张都必须能从源代码中验证
- 所有数字（star 数、代码行数、日期）都必须核对事实
- 代码引用必须包含文件路径和行号
- 观点必须明确标注为观点
- 架构图必须使用 Mermaid（可在 GitHub 渲染）
- 不要用 AI 生成的填充文字——要写得像真正的工程师

## 行为准则

请尊重你所分析的项目。Teardown 是批判性分析，不是攻击。要用证据指出问题，而不是冷嘲热讽。
