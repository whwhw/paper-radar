---
area: tech
created: '2026-12-02'
id: arxiv:2612.02442
score: 8.8
source: arXiv
starred: false
status: reference
summary: 模型越强，脚手架越该少管——让它自己决定一切反而更强、更省、更快。
tags:
- paper
- ai
title: 'Freehand: The Bitter Lesson Comes to Agent Harnesses'
url: https://arxiv.org/abs/2612.02442v1
---

# Freehand: The Bitter Lesson Comes to Agent Harnesses

- **原标题**: Freehand: The Bitter Lesson Comes to Agent Harnesses
- **作者**: Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, Qi Dai
- **来源**: arXiv
- **发表日期**: 2026-12-01
- **原文**: [https://arxiv.org/abs/2612.02442v1](https://arxiv.org/abs/2612.02442v1)
- **AI 评分**: 8.8 / 10  (直击 AI 工程核心议题——agent harness 设计哲学，与用户关注的 AI 工程和自动化工作流高度契合。'苦涩的教训'框架清晰、结论直观（强模型下最好的 harness 决策最少），对程序员做工具选型和抖音技术号选题都有直接启发。)

## 一句话结论
模型越强，脚手架越该少管——让它自己决定一切反而更强、更省、更快。

## 通俗解读
背景：现在主流的 AI 编程助手（如 Claude Code）都给模型预设了提示词、工具清单、超时时间、记忆规则，等于替它做决定。方法：作者做了个几乎不设限的框架 Freehand，只给模型三样东西——一个命令行外壳、自己的记忆、一个计量器，其余全让它自己定。发现：在 5 个领域、3 家前沿模型上，它在全部 11 种设置里都超过各家原厂框架，平均高 5.1 分、成本低 49%、速度还快 17% 到 62%；但换成较弱的模型，原厂框架又赢回来。意义：这就是 AI 圈的老规律（应了 Sutton 的"苦涩教训"）——人手工塞进去的知识迟早被通用方法超越，"最优框架是管得最少的那个"。

## 关键方法
只定三条底线：能执行命令的壳、模型自己管的记忆、一个成本/步数计量器；其余（怎么拆任务、用哪些工具、多久超时、留什么记忆）全交给模型自己判断，不预设流程。

## 对你的启发

- **程序员视角**: 做 Agent 工程时别再堆 prompt 模板和固定 workflow，先给出最小的执行环境（shell）和计量工具，让模型自由规划；但模型不够强时要保留约束，按模型档位做两套配置。
- **投资视角**: 说明前沿模型的能力红利可能比很多人想的更大——框架/中间层越通用越容易被吞掉，投资上要警惕"只是套壳"的 Agent 封装公司，更看重模型本身和可自主控制的执行层。
- **内容视角**: 钩子："我让 AI 完全自己干，删掉所有提示词，结果它反而又快又省钱"——用"少管反而更强"的反直觉实验做一期程序员视角的 AI 工具测评。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.02442v1)