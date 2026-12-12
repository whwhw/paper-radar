---
area: tech
created: '2026-12-12'
id: arxiv:2612.17347
score: 8.1
source: arXiv
starred: false
status: reference
summary: 多图搜索时，AI代理表现大幅下降，暴露了视觉推理的短板。
tags:
- paper
- ai
title: 'MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search'
url: https://arxiv.org/abs/2612.17347v1
---

# MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search

- **原标题**: MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search
- **作者**: Kartik Narayan, Tian Cao, Zhen Yang, Peng Zhou, Vishal M. Patel
- **来源**: arXiv
- **发表日期**: 2026-12-10
- **原文**: [https://arxiv.org/abs/2612.17347v1](https://arxiv.org/abs/2612.17347v1)
- **AI 评分**: 8.1 / 10  (这篇论文属于 AI 核心领域，聚焦多模态智能体的检索与推理能力，与用户关注的 AI 工程和自动化工作流高度相关；概念清晰，用多图证据聚合和视觉消歧等直观方式说明现有 benchmark 的缺陷，非学术读者也能理解；对程序员可启发多模态 RAG 与 agent 工具调用设计，对内容创作者也能做成'多图推理为什么难'的科普脚本。)

## 一句话结论
多图搜索时，AI代理表现大幅下降，暴露了视觉推理的短板。

## 通俗解读
背景：现有多模态AI用搜索工具回答视觉问题，但多依赖单张图片。方法：作者构建MI-MMSearch基准，含339个问题，分单图、双图、三图场景，需联合推理图像和文本证据。发现：随着图片数量增加，最先进的多模态搜索代理性能显著下降，在跨图关联、规划和工具使用上失败。意义：未来AI研究代理需更深度整合视觉证据，不能只靠文本捷径。

## 关键方法
构建多图QA基准：设计需要跨图证据聚合、视觉消歧和分布式视觉上下文推理的问题，防止模型走单图或纯文本捷径。

## 对你的启发

- **程序员视角**: 在设计多模态AI应用时，要测试多图输入场景，避免模型因图片增多而性能骤降，可提前优化跨图检索和推理逻辑。
- **投资视角**: 多模态AI仍是薄弱环节，投资时应关注能解决多图推理难题的技术团队，这可能是下一个突破口。
- **内容视角**: 抖音钩子：'AI看图多了就变傻？新基准揭示多图搜索的致命缺陷，你的AI助手真的靠谱吗？'

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.17347v1)