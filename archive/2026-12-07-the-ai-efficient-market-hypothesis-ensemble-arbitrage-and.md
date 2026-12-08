---
area: tech
created: '2026-12-08'
id: arxiv:2612.11677
score: 8.4
source: arXiv
starred: false
status: reference
summary: AI模型市场没有免费午餐：简单组合现有模型无法显著超越最优单模型，且会导致模型同质化。
tags:
- paper
- ai
title: 'The AI Efficient Market Hypothesis: Ensemble Arbitrage and Model Monoculture'
url: https://arxiv.org/abs/2612.11677v1
---

# The AI Efficient Market Hypothesis: Ensemble Arbitrage and Model Monoculture

- **原标题**: The AI Efficient Market Hypothesis: Ensemble Arbitrage and Model Monoculture
- **作者**: Surbhi Goel, Meena Jagadeesan, Michael Kearns, Sophia Pi, Aaron Roth
- **来源**: arXiv
- **发表日期**: 2026-12-07
- **原文**: [https://arxiv.org/abs/2612.11677v1](https://arxiv.org/abs/2612.11677v1)
- **AI 评分**: 8.4 / 10  (将金融有效市场假说迁移到AI模型市场，直接连接用户关注的AI工程和投资思维，且模型打包/路由/验证是程序员可落地的工程模式。结论（模型单一化、错误相关性）对AI工具选型和内容选题很有启发，概念清晰无需复杂数学就能抓住核心。)

## 一句话结论
AI模型市场没有免费午餐：简单组合现有模型无法显著超越最优单模型，且会导致模型同质化。

## 通俗解读
背景：金融学中有效市场假说认为市场价格已反映所有信息，无套利机会。作者将类似思想引入AI模型市场，提出AI有效市场假说（AIEMH）。方法：分析三种常见集成方法（投票、路由、验证选择）在给定推理预算下是否能超越单模型性能前沿。发现：若市场有效（无套利），则模型必须表现出同质化——投票集成要求模型错误集中在少数查询并共享大量共同难题；路由集成排除了在常见类别上有显著优势的专家模型；验证选择则迫使模型在几乎相同查询上系统失败。意义：这解释了即使模型训练数据或架构不同，也可能出现相关失败，并在商业语言模型MMLU基准上验证。

## 关键方法
将金融中的无套利原则形式化：假设存在一个集成方法能在预算内超越单模型性能，则视为套利机会。通过数学推导，证明无套利条件强制模型同质化，并用商业模型季度快照数据验证理论预测的结构特征（错误集中、共享难题、有限专业化）。

## 对你的启发

- **程序员视角**: 在设计AI系统时，不要指望简单集成多个模型就能大幅提升效果；应关注模型错误的集中性，针对共享难题优化，而非盲目增加模型数量。
- **投资视角**: AI模型性能可能趋于同质化，投资时应关注具有独特数据或架构的模型，避免过度依赖集成带来的虚假提升；同时警惕模型系统性失败风险。
- **内容视角**: 抖音选题：『AI模型也有内卷？为什么组合多个AI反而更笨？』用金融市场的套利原理解释AI模型同质化现象，吸引技术爱好者。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.11677v1)