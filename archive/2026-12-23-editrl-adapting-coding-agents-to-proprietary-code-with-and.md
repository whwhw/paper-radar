---
area: tech
created: '2026-12-24'
id: arxiv:2612.39703
score: 8.4
source: arXiv
starred: false
status: reference
summary: 给 AI 加“类型检查+实测”双保险，改私有代码成功率从 71.7% 升到 85.4%。
tags:
- paper
- ai
title: 'EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and
  Execution Feedback'
url: https://arxiv.org/abs/2612.39703v1
---

# EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback

- **原标题**: EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback
- **作者**: Vijayaraghavan Murali, Shubham Ugare, Pengcheng Yin, Satish Chandra
- **来源**: arXiv
- **发表日期**: 2026-12-23
- **原文**: [https://arxiv.org/abs/2612.39703v1](https://arxiv.org/abs/2612.39703v1)
- **AI 评分**: 8.4 / 10  (直接命中 AI 工程与代码智能体重强化学习的核心方向，对程序员做 AI 工具内容有很高素材价值。静态类型检查+动态测试互补奖励的思路清晰且有工程可迁移性，但涉及 RL、pass@1 等术语，需要一定 AI 基础。)

## 一句话结论
给 AI 加“类型检查+实测”双保险，改私有代码成功率从 71.7% 升到 85.4%。

## 通俗解读
背景：让 AI 改公司私有代码很麻烦——没现成测试，模型还会在没跑到的代码分支里瞎调不存在的 API。方法：作者从真实开发者的改代码记录里挖出一批任务，给每个任务自动造一个测试（改前必须挂、改后必须过），再让 AI 反复尝试，只有同时过“类型检查”和“这个测试”才给奖励。发现：通过率从 71.7% 提到 85.4%，改得越多提升越大（大改动 +17.4 分），还更省 token。意义：两个检查互补——类型检查管没执行到的路径，测试管行为对错，单用任何一个都会奖励错误改法。

## 关键方法
奖励信号 = 静态类型检查 AND 动态合成测试。测试不是人写的，而是自动从真实会话里挖任务、自动合成并验证“改前失败、改后通过”。理念类似“用编译器和单元测试共同当裁判”，缺一不可。

## 对你的启发

- **程序员视角**: 可以直接照搬这种“双奖励”思路做代码 agent 的自动校验：类型检查兜住没覆盖到的分支、测试兜住语义，二者都过才算数——写 CI 或自研 agent 评测时价值很大。
- **投资视角**: 强化“执行反馈+真实验证”是 coding agent 能力跃迁的主路径，私有代码适配是万亿级企业市场入口，利好有真实代码库和 CI 数据护城河的公司，纯模型层玩家容易被绕开。
- **内容视角**: 钩子：“AI 改代码为什么总爱瞎调 API？”——用一个对比 demo：只给测试奖励 vs 只给类型检查 vs 两个都给，展示 71.7%→85.4% 的提升，顺带讲清楚“双重裁判”为什么缺一不可。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.39703v1)