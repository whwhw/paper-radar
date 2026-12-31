---
area: tech
created: '2026-12-31'
id: arxiv:2612.49042
score: 8.1
source: arXiv
starred: false
status: reference
summary: AI 模拟用户太听话，很少跳出选项菜单，导致评估虚高。
tags:
- paper
- ai
title: Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying
  Questions
url: https://arxiv.org/abs/2612.49042v1
---

# Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions

- **原标题**: Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions
- **作者**: Zihan Chen, Di Zhu, Zixuan Li, Lei Nico Zheng
- **来源**: arXiv
- **发表日期**: 2026-12-30
- **原文**: [https://arxiv.org/abs/2612.49042v1](https://arxiv.org/abs/2612.49042v1)
- **AI 评分**: 8.1 / 10  (主题直击 AI Agent 交互设计与用户模拟评测，属于核心 AI 工程领域；用选项占比和模拟用户偏差讲得比较直观，适合做技术号脚本，也能直接启发 Agent 澄清问题和评测基准的设计。)

## 一句话结论
AI 模拟用户太听话，很少跳出选项菜单，导致评估虚高。

## 通俗解读
背景：AI Agent 遇到需求不清时会弹多选菜单，这好像是在问，其实是在确认。方法：作者分析 2 万多次真实提问，再把同样问题喂给模拟人类用户的 Claude。发现：程序员 59% 直接选第一个，但普通人只有 33%，17% 和 34% 的人根本不从菜单选、自己打字或跳过；而 Claude 最多只有 4% 会这么做，即使提醒也没用。意义：模拟用户'偏爱第一项'其实是'从不下桌'，用它评估 Agent 会系统性失真，应把'是否自填'和'选哪项'拆成两步。

## 关键方法
把决策拆成两层：先按真实人类概率决定'吃不吃菜单'、是否自己另写答案，再在菜单内选选项，而不是让模型直接输出最终答案。

## 对你的启发

- **程序员视角**: 做 Agent 的澄清菜单时，别把推荐项放第一位当成'问'，它实际在诱导确认；评估端到端流程要用真实人类行为分布，至少报告'第一项基线'和'固定答题率'两个零成本对照。
- **投资视角**: 提醒：现在大量 AI 产品评测靠 LLM 模拟用户跑分，这套数据说明模拟用户系统性偏乐观，看到'满意度 90%+'要多打折扣，真人留存和跳出率才是硬证据。
- **内容视角**: 钩子：'你的 AI 拆需求时弹出 A/B/C，其实不是在问你，是在等你点头——我拿 2 万条真实提问统计出，90% 的人是被 AI 牵着走的。'

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.49042v1)