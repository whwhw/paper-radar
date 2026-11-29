---
area: tech
created: '2026-11-29'
id: arxiv:2611.34864
score: 7.5
source: arXiv
starred: false
status: reference
summary: 用大模型推理演示中每段该加速多少，训练出的机器人动作更快更准。
tags:
- paper
- ai
title: 'RePace: Reasoning about Demonstration Speedup for Faster Vision-Language-Action
  Policies'
url: https://arxiv.org/abs/2611.34864v1
---

# RePace: Reasoning about Demonstration Speedup for Faster Vision-Language-Action Policies

- **原标题**: RePace: Reasoning about Demonstration Speedup for Faster Vision-Language-Action Policies
- **作者**: Insup Lee, Hojin Jeon, Sunguk Shin, Seoungbin Bae, Taekwan Kim
- **来源**: arXiv
- **发表日期**: 2026-11-25
- **原文**: [https://arxiv.org/abs/2611.34864v1](https://arxiv.org/abs/2611.34864v1)
- **AI 评分**: 7.5 / 10  (这篇论文属于 AI 和机器人学的交叉领域，与用户的核心 AI 关注点高度相关；概念清晰，但涉及视觉-语言-动作策略和机器人操作细节，对非学术读者来说需要一定背景知识；VLA 加速和推理方法对做 AI 工程的程序员有可迁移的启发，也可能成为内容创作素材。)

## 一句话结论
用大模型推理演示中每段该加速多少，训练出的机器人动作更快更准。

## 通俗解读
机器人学习人类演示时，会继承人类慢吞吞的动作速度。以前的方法是给演示分段，每段固定一个加速倍数，但同一段内不同动作需要的精度不同。RePace 让预训练语言模型根据任务指令和视觉上下文，推理每个候选加速倍数对训练数据的影响，为整个演示选择最佳加速方案。在 LIBERO 和 RoboCasa-Kitchen 测试中，RePace 整体执行效率超过基线；在 Franka 机械臂的三项任务中，成功率不降甚至更高，且成功试次完成更快。意义是：不用在部署时加额外速度模块，离线加速演示就能得到更快的机器人策略。

## 关键方法
把演示切成小窗口，对每个窗口试算不同加速倍数，看序列缩短多少、训练用的观察-动作对怎么变；预训练语言模型结合任务指令和视觉上下文，推理这些试算效果，为整个演示选一个加速方案。

## 对你的启发

- **程序员视角**: 做自动化工作流时，可以给日志回放或训练数据做类似“智能加速”：不是全局统一倍速，而是用 LLM 根据上下文判断哪些片段可压缩、哪些需保留精度。
- **投资视角**: 机器人策略加速是具身智能落地关键，RePace 用现成语言模型做推理决策，说明 AI 代理在机器人训练管线中价值上升，可关注 VLA 和机器人基础模型赛道。
- **内容视角**: 抖音钩子：“机器人学人类动作太慢？让 GPT 当教练，给每个动作加速打分，训练出的机械臂又快又稳。” 配机械臂加速前后对比视频。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2611.34864v1)