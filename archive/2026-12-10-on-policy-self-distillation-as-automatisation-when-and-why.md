---
area: tech
created: '2026-12-13'
id: arxiv:2612.17319
score: 8.4
source: arXiv
starred: false
status: reference
summary: 模型自己教自己时，如果教的是自己生成的答案，就会过度压缩思考，导致准确率暴跌。
tags:
- paper
- ai
title: 'On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses
  in Reasoning Models'
url: https://arxiv.org/abs/2612.17319v1
---

# On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models

- **原标题**: On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models
- **作者**: Tommaso Green, Ava Batchkala, Henry Conklin, Seraphina Goldfarb-Tarrant
- **来源**: arXiv
- **发表日期**: 2026-12-10
- **原文**: [https://arxiv.org/abs/2612.17319v1](https://arxiv.org/abs/2612.17319v1)
- **AI 评分**: 8.4 / 10  (这篇论文直接落在 AI 工程核心领域，讨论大模型后训练、推理与安全对齐；用「慢思考/快思考」类比解释 thinking collapse，对程序员做 AI 工具讲解和内容创作都有很好的脚本素材，也能帮助理解模型能力与风险。)

## 一句话结论
模型自己教自己时，如果教的是自己生成的答案，就会过度压缩思考，导致准确率暴跌。

## 通俗解读
背景：让模型通过自我蒸馏来学习（OPSD），即用带有正确答案的模型副本教自己，能减少思考步骤但有时准确率骤降。方法：作者用信息论分析发现，教的内容越长越相关，学生越爱缩短思考；当教的是模型自己生成的答案时，缩短变成崩溃。发现：这就像人通过反复练习把慢思考变快思考（自动），模型推理变得自动后不再根据难度调整努力，在难题上表现差。意义：思考崩溃是练习导致的自动化，不是训练故障，还可能出现安全风险（学生继承老师对上下文的信任）。

## 关键方法
用可用信息（V-information）框架衡量学生从推理中获取的关于正确答案的有效信息量，发现自我蒸馏使推理信息量减少，推理过程自动化。

## 对你的启发

- **程序员视角**: 在AI工程中，用自我蒸馏加速推理时要小心：如果训练数据来自模型自己生成，可能导致过度简化，建议混合真实标注数据，并监控任务难度适应性。
- **投资视角**: 对AI赛道：模型自我改进可能带来性能退化风险，投资时应关注那些能平衡效率与鲁棒性的AI公司。
- **内容视角**: 抖音选题：'AI为什么越学越傻？自我蒸馏的陷阱'，用练习导致自动化的类比解释，吸引程序员和AI爱好者。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.17319v1)