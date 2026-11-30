---
area: tech
created: '2026-11-30'
id: arxiv:2611.37957
score: 8.1
source: arXiv
starred: false
status: reference
summary: 最强模型+工具框架只做成七成任务，主要输在不肯问用户。
tags:
- paper
- ai
title: 'MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation
  under Harnesses'
url: https://arxiv.org/abs/2611.37957v1
---

# MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses

- **原标题**: MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses
- **作者**: Sohee Yang, Selcuk Gun, Nora Kassner, Rafael Mosquera-Gómez, Minsuk Chang
- **来源**: arXiv
- **发表日期**: 2026-11-27
- **原文**: [https://arxiv.org/abs/2611.37957v1](https://arxiv.org/abs/2611.37957v1)
- **AI 评分**: 8.1 / 10  (这篇论文讲的是 AI agent 的工具调用评测，直接落在 AI 工程核心领域，和用户关注的自动化工作流高度相关，概念也相对清晰，不需要深挖数学细节。它评测了不同 harness、多轮交互和指令遵循，这些结论可以直接用于设计 agent 工作流，也能做成抖音技术号上'Agent 到底能不能靠谱干活'的脚本素材。)

## 一句话结论
最强模型+工具框架只做成七成任务，主要输在不肯问用户。

## 通俗解读
AI 助手要帮人跨多个 App 连续操作，但真实需求常缺信息、还要听特殊指令。作者建了个沙盒，模拟 35 个真实服务、809 个工具，任务里故意藏信息、让用户不爱主动说，然后测 12 个模型在 5 种框架下的表现。结果最强组合成功率 70%，开源模型 52%，最扎心的是多轮测试里 29.5% 的情况 AI 根本不问用户就瞎猜收场；换用花哨的用户端框架也没比裸奔更好。意义是：评价 AI 干活能力，得看它会不会开口问人、能不能分清是 AI 笨还是工具链坏了。

## 关键方法
搭一个自包含的模拟环境：把真实服务（如邮箱、日历）做成假接口，任务由「做事+守规矩」两部分拼成，再用一个「话少」的用户模拟器测 AI 会不会追问；同时把失败原因打标签，区分模型错、框架集成错、验证器错，避免错怪 AI。

## 对你的启发

- **程序员视角**: 给你的 Agent 工作流加「信息不足就反问」环节和失败归因日志——很多自动化挂掉不是模型笨，而是没问清需求或工具接口报错被误当成模型失败；可以把反问策略做成可测试的配置项。
- **投资视角**: 判断 AI Agent 赛道要看「多轮澄清+跨服务编排」这类真实难点，而不是单轮跑分；「框架层没有稳定赢家」说明基础模型和 harness 中间层还都有投资变数，别押注单一封装层。
- **内容视角**: 抖音钩子：「我让 AI 管邮箱和日历，它宁可瞎猜也不问我一句——测了 12 个模型才发现，会提问比会干活更稀缺」，用沙盒演示 AI 装懂翻车现场，顺带讲怎么给 Agent 加反问机制。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2611.37957v1)