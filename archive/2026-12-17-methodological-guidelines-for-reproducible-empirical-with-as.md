---
area: tech
created: '2026-12-17'
id: rss:1a07519afd950711
score: 7.1
source: Nature Machine Intelligence
starred: false
status: reference
summary: 拿大模型当受试者做实验，得按行为科学的标准来，不然结果没法重复。
tags:
- paper
- tech
title: Methodological guidelines for reproducible empirical research with large language
  models as research subjects
url: https://www.nature.com/articles/s42256-026-01355-0
---

# Methodological guidelines for reproducible empirical research with large language models as research subjects

- **原标题**: Methodological guidelines for reproducible empirical research with large language models as research subjects
- **作者**: Markus Pauly
- **来源**: Nature Machine Intelligence
- **发表日期**: 2026-12-17
- **原文**: [https://www.nature.com/articles/s42256-026-01355-0](https://www.nature.com/articles/s42256-026-01355-0)
- **AI 评分**: 7.1 / 10  (用 LLM 作为研究被试的实证方法学规范，属于 AI 工程与实验设计范畴，和用户关注 AI 工程及「自动化评测」工作流直接相关。方法论内容偏学术但概念清晰，可迁移为 AI 产品实验与评估的设计原则，并做成讲解科学评测的脚本素材。)

## 一句话结论
拿大模型当受试者做实验，得按行为科学的标准来，不然结果没法重复。

## 通俗解读
背景：现在很多研究把大模型当成'人'来做实验，比如测试它们的偏见或决策。方法：作者借鉴心理学和统计学的老规矩，给这类研究定了套方法论指南，要求像做人类实验一样报告细节。发现：这类研究常因提示词、参数等披露不清导致无法复现，指南能逼着研究者把实验条件写清楚。意义：让'AI受试者'研究从此有章可循，结论更可信。

## 关键方法
把大模型实验当人类行为实验来管：记录提示词、模型版本、温度参数、随机种子，像心理学报告被试信息一样报告这些'实验条件'。

## 对你的启发

- **程序员视角**: 做AI评测或RAG对比时，把提示词、模型版本、温度、种子全版本化存档，不然半年后你自己都复现不了。
- **投资视角**: 这提醒AI赛道看的是'可验证的工程能力'，能把实验条件管清楚的团队，产品迭代和合规都更靠谱。
- **内容视角**: 钩子：'你每次问ChatGPT的方式都不一样，所以测试结果全是玄学'——讲大模型实验为什么不能乱测。

## 原文 → 进一步阅读
- [原文链接](https://www.nature.com/articles/s42256-026-01355-0)