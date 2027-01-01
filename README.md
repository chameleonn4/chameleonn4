# Bai Jiahe

北京邮电大学学生，做 AI Agent 工程：代码审查 Agent、学习插件、Agent Skill，也写跨平台的系统软件。

现在在做脑机接口竞赛 Agent，帮选手备赛，也帮出题方开发赛题。

## 代表项目

### [Cordis Code Reviewer](https://github.com/chameleonn4/cordis-code-reviewer) · 多语言 PR 自动审查 Agent

`TypeScript` `Python` `Cordis` `FastAPI` `决策模型 + 大模型`

给它一个 PR，它会找出功能逻辑、安全、并发与资源、接口契约这四类缺陷。分诊、审查、校验、聚合、评测都是独立的 Cordis 插件，可以单独替换。

- **决策模型 + 大模型**：决策模型先判断每个文件值不值得审，一次前向就给出概率，不用逐字生成；大模型只深入审查留下的文件。在早期全仓库上下文版本的对照实验里，加入决策模型后平均每个 PR 的 Token 从 43,987 降到 22,959，耗时从 51.4 秒降到 24.9 秒，F1 没有下降。
- **每条意见都要有证据**：审查意见必须引用原代码，程序逐字核对，引用对不上的直接丢弃。
- **用实验决定架构**：在 5 种语言、33 个真实 PR 的测试集上跑了 16 组端到端实验。测试时训练、二次终审模型和外部数据微调都做出来测过，效果不划算，最后全部砍掉。
- **能扛限流的调度**：并发数按 AIMD 自动升降，遇到 429 会降速并错峰重试。配有 89 项单元测试。

[架构说明](https://github.com/chameleonn4/cordis-code-reviewer/blob/main/docs/architecture.md) · [实验记录与取舍](https://github.com/chameleonn4/cordis-code-reviewer/blob/main/reports/ablation-history.md)

### [DeskLink](https://github.com/chameleonn4/DeskLink) · 2K 120Hz 跨平台远程控制

`Rust` `Flutter` `WebRTC` `DXGI` `NVENC`

用 Windows 笔记本、iPad 或 iPhone 控制自己的 Windows 台式机，免费开源，音视频在自己的设备之间点对点传输。

- 被控端用 Rust 编写，从屏幕采集、硬件编码到 WebRTC 传输，按 2560×1440 @ 120fps 设计。
- 客户端用一套 Flutter 代码覆盖 Windows、iPadOS 和 iOS，支持声音、剪贴板、文件传输和弱网画质调节。
- 有图形安装包和增量更新，已发布 22 个版本。

[下载最新版](https://github.com/chameleonn4/DeskLink/releases/latest)

### [lab-study](https://github.com/IIN-EC-Lab-of-BUPT/lab-study) · 读懂 AI 写的代码

`Python` `MCP` `PageRank`

装进 Claude Code、Codex、Antigravity 和 DeepSeek Harness 的学习插件。代码可以让 AI 写，但自己得讲得清楚。

- 用依赖图和 PageRank 圈出值得深挖的核心代码，再按“是什么、怎么做、为什么”三档出题。
- 跨会话记录每个概念的掌握程度，代码改了会提醒复核。
- 可以切换成面试官风格，对着自己的项目连环追问。

[安装方法](https://github.com/IIN-EC-Lab-of-BUPT/lab-study#安装)

## 更多工具

- [chameleon-ppt-skill](https://github.com/chameleonn4/chameleon-ppt-skill) · 把我做 PPT 的标准和流程写成 Agent Skill：一页一件事，用图说话，说人话。附带 PPTX 检查脚本。
- [dsh-codex-history](https://github.com/chameleonn4/dsh-codex-history) · 在 DeepSeek Harness 里接着本地 Codex 会话工作。零运行时依赖，已被 DSH 插件市场收录。
- [lab-weekly-report-skill](https://github.com/chameleonn4/lab-weekly-report-skill) · 从 Agent 聊天记录里核实一周的工作，生成单文件 HTML 周报。
- [langgraph-project-assistant](https://github.com/chameleonn4/langgraph-project-assistant) · 基于 LangGraph 的代码库问答与学习工作台，带引用审计、混合检索和长期记忆。
