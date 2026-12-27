---
area: tech
created: '2026-12-27'
id: arxiv:2612.41368
score: 7.5
source: arXiv
starred: false
status: reference
summary: 让 AI 自己迭代优化“使用说明书”并蒸馏进模型，长任务能力显著提升。
tags:
- paper
- ai
title: 'RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents'
url: https://arxiv.org/abs/2612.41368v1
---

# RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

- **原标题**: RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents
- **作者**: Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao
- **来源**: arXiv
- **发表日期**: 2026-12-24
- **原文**: [https://arxiv.org/abs/2612.41368v1](https://arxiv.org/abs/2612.41368v1)
- **AI 评分**: 7.5 / 10  (直接命中 AI 工程与自动化工作流核心（agent harness、MCP、自改进框架），对程序员做 AI 工具讲解和工程落地都很有价值；但摘要术语密集（RSI、task-harness scaling、SFT length 等），需要大量解读才能讲给非学术听众。)

## 一句话结论
让 AI 自己迭代优化“使用说明书”并蒸馏进模型，长任务能力显著提升。

## 通俗解读
背景：AI 代理干活好不好，很大程度取决于外层的“脚手架”——提示词、规划、工具、记忆、上下文管理。方法：作者做了一个递归自我改进框架，先固定核心主循环，只让五个模块按任务自动生成→分析→迭代；再把 1000+ 开源 MCP 服务拼成 1 万+ 可验证任务，让脚手架组合爆炸式变多；最后把跑通的高效轨迹蒸馏进一个小模型。发现：即插即用地套在 ReAct 上，三个基准分别涨 4.8~6.3 个百分点，训练覆盖率从 52% 提到 79%，步数还降了 1.67 倍。意义：脚手架不是一次性手写，而是可以“进化+规模化+内化”，变成模型能力的一部分。

## 关键方法
三步：Evolve——固定主循环不动，只对提示、规划、工具、记忆、压缩五个开关模块做有限轮次的“生成-分析-改进”，像调试代码一样局部调参；Scale——用大量公开 MCP 工具自动拼出任务和脚手架组合，形成可验证的训练场；Internalize——挑出又快又成功的轨迹做监督微调，把“好的脚手架用法”烧进模型权重。

## 对你的启发

- **程序员视角**: 可把 Agent 框架的提示/工具/记忆配置抽成 5 个可插拔模块，配一个自动 A/B 评测循环，让系统在真实任务上自己挑配置，比手写 prompt 稳。
- **投资视角**: 说明 Agent 竞争正从“模型能力”转向“脚手架+蒸馏管线”，谁掌握高质量工具任务语料和自进化闭环，谁就能在应用层建立护城河；利好能聚合工具生态的平台。
- **内容视角**: 钩子：“AI 不是变聪明了，是它的‘使用说明书’被 AI 自己迭代了 5 轮，成功率从 52% 飙到 79%”——程序员视角拆解脚手架五模块，演示同一模型换个 harness 成绩差 15 分。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.41368v1)