# Bai Jiahe

我是 AI Agent工程方向的学生。近期的项目包括 PR 审查和源码学习，接下来会做一个辅助参赛选手与赛题开发人员进行脑机接口竞赛赛题开发的 Agent。

## 代表项目

### Cordis × Agnes · 双系统代码审查

本地模型先为 PR 改动做文件分诊，云端模型审查送检文件，最后核对每条审查意见引用的代码片段。

在 Martian Frozen Test 的 33 个 PR 上，最终方案的 Strict F1 从单系统基线的 34.5% 提升到 45.5%。

[源码与架构](https://github.com/chameleonn4/cordis-code-reviewer) · [实验取舍](https://github.com/chameleonn4/cordis-code-reviewer/blob/main/reports/ablation-history.md)

### lab-study · 读懂 AI 写的代码

装进 Claude Code、Codex 和 DeepSeek Harness 的学习插件。先用依赖图和 PageRank 圈出值得学的核心代码，再用费曼学习法出题，检验是否真的学懂。

掌握情况跨会话记录，代码改动后会提醒复核；也可以切换成面试官风格，练习讲自己的项目。

[项目源码](https://github.com/chameleonn4/lab-study) · [安装方法](https://github.com/chameleonn4/lab-study#安装)

## 其他工具

- [dsh-codex-history](https://github.com/chameleonn4/dsh-codex-history) · 在 DeepSeek Harness 里接着本地 Codex 会话工作，已被 DSH 插件市场收录。
- [bcilab-ppt-skill](https://github.com/chameleonn4/bcilab-ppt-skill) · 从参考材料制作可编辑的演示文稿，并导出 PPTX。
