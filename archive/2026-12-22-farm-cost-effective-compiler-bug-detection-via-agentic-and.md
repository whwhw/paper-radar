---
area: tech
created: '2026-12-23'
id: arxiv:2612.37731
score: 8.1
source: arXiv
starred: false
status: reference
summary: 把贵模型和便宜CPU拆开调度，能省一半钱还找到更多真Bug。
tags:
- paper
- ai
title: 'FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU
  Co-Allocation'
url: https://arxiv.org/abs/2612.37731v1
---

# FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation

- **原标题**: FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation
- **作者**: Zhiyang Chen, Fan Long, Zhendong Su
- **来源**: arXiv
- **发表日期**: 2026-12-22
- **原文**: [https://arxiv.org/abs/2612.37731v1](https://arxiv.org/abs/2612.37731v1)
- **AI 评分**: 8.1 / 10  (这篇论文讲的是用 LLM Agent 自动去找编译器里的 bug，属于 AI 工程/Agent 编排方向（CPU 与 LLM 分工、Thompson Sampling 调度、成本优化），对做 AI 自动化的程序员有很强的实践参考，也与用户正在做的 AI 工具类内容直接相关；它还提到 Solidity 编译器，能顺带呼应 Web3 话题。不过摘要里工程术语较密（Thompson Sampling 算法、无效行为导致有效性骤降），需要中等程度的解读才能向普通读者讲清楚；而'Agent 解耦 + 反馈稀疏时的调度'这套思路，对自动化工作流设计和内容选题都有可迁移的启发。)

## 一句话结论
把贵模型和便宜CPU拆开调度，能省一半钱还找到更多真Bug。

## 通俗解读
背景：用AI测试编译器，让程序在-O0和-O3下输出不同就算发现Bug。方法：作者发现让大模型写测试、CPU跑测试如果简单拆分，看似产能涨了3.6倍，但Bug有效率从68%掉到22%。FARM把两层调度分开，用 Thompson Sampling 决定先做哪个实验，用“有效才继续”的门控，加事件触发和去重。发现：单次成本省42%-47%，每个有效Bug成本2.84美元，对比13.16美元。意义：AI代理不是全自动交给大模型就行，贵模型负责动脑，CPU负责验证，分工清楚才划算。

## 关键方法
把任务分成“写新测试的贵模型”和“跑测试的CPU”两层：多臂老虎机帮决定优先尝试哪个项目，只有通过有效性检查才继续投入，时机到了才回调大模型，并做轻量在线去重。

## 对你的启发

- **程序员视角**: 做AI Agent流水线别让模型包办执行，把“生成”和“验证”拆成两个层级，用队列+门控+缓存来调度，能省钱又提准确率。
- **投资视角**: 对AI基础设施的判断：Agent规模化瓶颈不在token，而在廉价验证与调度。利好带沙箱和执行能力的云与原语，对纯模型层估值要更谨慎。
- **内容视角**: 钩子：“AI写代码越来越便宜，为什么找Bug反而更贵？三个调度技巧让成本降到1/5。”用68%→22%有效率下跌，讲清贵模型和CPU怎么分工。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.37731v1)