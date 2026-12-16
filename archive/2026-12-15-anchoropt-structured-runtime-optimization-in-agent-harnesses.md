---
area: tech
created: '2026-12-16'
id: arxiv:2612.25069
score: 7.2
source: arXiv
starred: false
status: reference
summary: 别只调提示词，改智能体运行时规则也能提分，且与全局优化叠加。
tags:
- paper
- ai
title: 'AnchorOpt: Structured Runtime Optimization in Agent Harnesses'
url: https://arxiv.org/abs/2612.25069v1
---

# AnchorOpt: Structured Runtime Optimization in Agent Harnesses

- **原标题**: AnchorOpt: Structured Runtime Optimization in Agent Harnesses
- **作者**: Wei Sun, Tenzin Gyaltsen, Ruofeng Liu, Linh Tran
- **来源**: arXiv
- **发表日期**: 2026-12-15
- **原文**: [https://arxiv.org/abs/2612.25069v1](https://arxiv.org/abs/2612.25069v1)
- **AI 评分**: 7.2 / 10  (直接命中 AI 工程与自动化工作流核心，runtime 决策分解思路对搭建 agent 系统有实际迁移价值。但术语密集（residual failures、signal representation、incumbent），缺少日常类比，非学术读者需要中文重写才能看懂。)

## 一句话结论
别只调提示词，改智能体运行时规则也能提分，且与全局优化叠加。

## 通俗解读
背景：AI 智能体（agent）在调用工具、改状态、出错恢复时靠一套运行控制规则，这些决策互相牵制，一起调很难。方法：AnchorOpt 把大问题拆成局部小决策——先从失败里倒推关键决策点，再在可用信号下搜索局部策略，搜索卡住就补充信号表示，最后逐个装上线并重新评估下游价值。发现：在 BFCL Agent Memory 和 AppWorld 上，多种宿主模型都有提升，还能和 GEPA 全局提示词优化叠加。意义：运行时控制层可独立优化，效果与提示词优化互补，且省钱、能迁移。

## 关键方法
三步：1）失败归因定位——从最终失败反推是哪个环节（调用工具/改状态/恢复）出了问题，只有当时代可观测的信号才作为输入；2）局部策略搜索——先用现有信号搜，搜不到就加新信号；3）顺序验收——新策略装上去后看下游任务价值，不达标就重挖残差、重试。

## 对你的启发

- **程序员视角**: 把你 agent 的工具调用、重试、状态写入做成可插拔的“控制器”，失败日志当训练数据，局部迭代而不是重写整个循环——这也是 AI 工程里很值得写的状态管理范式。
- **投资视角**: 说明智能体能力提升不只靠大模型和提示词，还有工程层“运行时优化”这一增量空间，利好做 agent 框架/工具链的公司，算力叙事之外的软件层价值被低估。
- **内容视角**: 钩子：“别卷提示词了——AI 智能体提分的下一个战场是‘运行时控制器’”，用‘从报错日志反推该改哪条规则’的案例做一期程序员视角的实操讲解。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.25069v1)