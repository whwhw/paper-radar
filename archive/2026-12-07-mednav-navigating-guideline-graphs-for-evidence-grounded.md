---
area: tech
created: '2026-12-08'
id: arxiv:2612.11687
score: 8.1
source: arXiv
starred: false
status: reference
summary: 让大模型在规则图上导航，手术编码更准更合规，无需微调。
tags:
- paper
- ai
title: 'MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure
  Coding'
url: https://arxiv.org/abs/2612.11687v1
---

# MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding

- **原标题**: MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding
- **作者**: Amir Aghdam, Shawn Bonk, Mahdi Alizadeh
- **来源**: arXiv
- **发表日期**: 2026-12-07
- **原文**: [https://arxiv.org/abs/2612.11687v1](https://arxiv.org/abs/2612.11687v1)
- **AI 评分**: 8.1 / 10  (这篇论文属于AI+医疗领域，核心是用可执行知识图谱约束LLM推理，对用户关注的AI工程和自动化工作流有直接启发。摘要概念清晰，虽涉及医疗编码规则，但LLM agent+图谱导航的架构思路对程序员可迁移性强。)

## 一句话结论
让大模型在规则图上导航，手术编码更准更合规，无需微调。

## 通俗解读
手术记录要变成医保编码，必须依据记录事实并遵守每年变化的计费规则。MedNav 把编码指南编译成可执行的知识图谱，大模型只能通过工具导航该图，记录事实时引用记录原文；确定性执行器选择编码、执行所有规则，遇到未解决的关键事实就向外科医生提问。在 1965 份真实手术记录上，用四个开源模型测试，比检索增强的 micro-F1 提高 3.9 到 25.0 点，达到 74.6，且无规则违规；在理想问答下，最多 71% 的记录输出包含所有已计费编码。意义是提供了一种可审查、无需微调、跨模型通用的可靠编码方案。

## 关键方法
把编码指南变成可执行图：节点是事实和规则，边是逻辑关系。大模型只负责“走图”和“引用原文”，不直接做决定；确定性执行器负责最终编码和规则检查，遇到不确定事实就自动向医生提问。

## 对你的启发

- **程序员视角**: 在需要严格合规的工程中，可以用“LLM 导航 + 确定性执行器”模式：让模型只负责检索和解释，最终决策由规则引擎做，并用追问补全缺失信息。
- **投资视角**: 医疗 AI 落地关键是合规与可审计，MedNav 展示了一种不微调、可换模型的工程路径，利好开源模型在垂直领域的应用，但需关注部署效果和监管接受度。
- **内容视角**: 抖音钩子：“AI 做手术编码，比人准还合规？揭秘大模型如何‘查字典’不犯错。” 可演示规则图+追问的交互，强调可审查性。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.11687v1)