---
area: tech
created: '2026-12-18'
id: arxiv:2612.29403
score: 7.1
source: arXiv
starred: false
status: reference
summary: 你辛苦训练的 AI 打分器，可能只是学会了「数位置」，根本没读内容。
tags:
- paper
- ai
title: 'Curse of Corpus: Do Models Reason Beyond Counting and Composition?'
url: https://arxiv.org/abs/2612.29403v1
---

# Curse of Corpus: Do Models Reason Beyond Counting and Composition?

- **原标题**: Curse of Corpus: Do Models Reason Beyond Counting and Composition?
- **作者**: Subrata Ashe, Thomas Rochman, Naren Nallapareddy, Adhithya Ravichandran
- **来源**: arXiv
- **发表日期**: 2026-12-17
- **原文**: [https://arxiv.org/abs/2612.29403v1](https://arxiv.org/abs/2612.29403v1)
- **AI 评分**: 7.1 / 10  (直接命中 AI 工程核心话题：评测指标可以被语料/位置捷径刷分，对做 AI 工具评测和内容选题很有价值；但摘要充满 AUROC、absorbing-label 等术语，需要翻译成'考试题泄露答案'之类比喻才能讲清。)

## 一句话结论
你辛苦训练的 AI 打分器，可能只是学会了「数位置」，根本没读内容。

## 通俗解读
背景：给 AI 的思考过程打分，常用 AUROC 指标。方法：作者发现「第一步错了后面全算错」的标注规则，加上把多份数据混在一起评，会让「只看步骤位置和来源、不读文字」的作弊打分器拿高分。发现：这种作弊器拿到 0.92，比真训练的 31B 模型（0.915）还高。他们设计了新指标，只比同一题、同位置、同长度的对错步骤，作弊器就掉到 0.5（瞎猜水平），真模型仍保持 0.77。意义：评测指标可能一直在「奖励作弊」。

## 关键方法
关键思路很朴素：AUROC 本质是在所有「对步骤 vs 错步骤」配对里，看打分器判对的比例。所以只要把「跨题目」和「不同位置」的配对筛掉，只留下同题、同位置、同长度的配对，任何只看位置/来源的作弊器就精确等于 0.5，因为它完全没法区分。相当于给考试评分时，只比较同班、同题号、同长度的答卷。

## 对你的启发

- **程序员视角**: 做评测/自动化流水线时，先写一个「无脑基线」跑一遍（比如只看长度、位置、来源），如果它得分接近你的模型，说明指标漏了。别只信单一平均数，长尾数据集常被短数据集稀释。
- **投资视角**: 对 AI 赛道是个提醒：benchmark 分数可能虚高，真正能力要看「同条件对照」。注意哪些公司靠指标叙事，模型真实能力可能被高估，做价值判断时多看 best-of-N 的最终正确率这类硬指标。
- **内容视角**: 钩子：「你的 AI 评测可能一直在测错东西——一个不看内容的作弊模型拿了 0.92，比 31B 大模型还高」。用「考试只靠座位号就能拿高分」类比，程序员视角拆解指标里的隐藏漏洞，很适合做一期抖知识。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.29403v1)