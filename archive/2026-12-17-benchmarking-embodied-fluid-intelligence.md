---
area: tech
created: '2026-12-20'
id: arxiv:2612.29393
score: 8.7
source: arXiv
starred: false
status: reference
summary: AI 六个月从解谜 25% 飙到 98%，首次超过人类。
tags:
- paper
- ai
title: Benchmarking Embodied Fluid Intelligence
url: https://arxiv.org/abs/2612.29393v1
---

# Benchmarking Embodied Fluid Intelligence

- **原标题**: Benchmarking Embodied Fluid Intelligence
- **作者**: Boyang Deng, Carl Vondrick, Raja Giryes, Santhosh Kumar Ramakrishnan, Kevin Chen
- **来源**: arXiv
- **发表日期**: 2026-12-17
- **原文**: [https://arxiv.org/abs/2612.29393v1](https://arxiv.org/abs/2612.29393v1)
- **AI 评分**: 8.7 / 10  (论文评估的是前沿模型在沉浸式3D环境中的具身流体智能，直接落在 AI 核心领域且与自动化工作流高度相关。基准和 25.6%→98.1% 的跃迁叙述清晰易懂，既可用作抖音技术号的爆款素材，也能启发 AI Agent 泛化与可靠性工程判断。)

## 一句话结论
AI 六个月从解谜 25% 飙到 98%，首次超过人类。

## 通俗解读
研究者做了一个叫 Flint 的测试集，里面有 283 个三维物理谜题，AI 只能像人一样用第一人称视角看画面，没有作弊信息，得自己看懂环境想干什么，再动手操作机关。结果很惊人：2026 年 5 月发布的 Claude 模型只解出 25.6%，到 11 月发布的 Gemini 模型已经达到 98.1%，半年失败率降了 39 倍，而人类测试者平均是 92.9%。意义在于：AI 从“会聊天”跨到了“会看、会想、会动手”，具身智能的门槛正在被快速突破。

## 关键方法
关键设计是“不给答案”：模型只给第一人称视角的图像，不能读取环境的真实状态或目标说明书，必须从布局和外观里自己推断目标，再通过操作物理机关来完成任务。本质是把“理解环境”和“动手执行”绑在一起考，堵住了靠文本提示作弊的路径。

## 对你的启发

- **程序员视角**: 做 Agent 可以借鉴：别把任务目标直接写进 prompt，让模型自己从观测里推断意图，再输出动作，这种“感知-推断-执行”闭环更接近真实自动化工作流。
- **投资视角**: 具身智能和机器人落地的拐点可能比预期快得多，失败率半年降 39 倍意味着通用机器人赛道值得提前布局；叠加长寿和 AI 医疗的物理操作场景，长期持有逻辑更硬。
- **内容视角**: 钩子：“AI 半年从 25% 到 98%，把人类都超了——具身智能的拐点来了？”用第一人称解谜视频对比模型表现，直观又有冲击力。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.29393v1)