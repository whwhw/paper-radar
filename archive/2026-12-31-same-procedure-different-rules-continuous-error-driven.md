---
area: tech
created: '2027-01-02'
id: arxiv:2612.51092
score: 7.8
source: arXiv
starred: false
status: reference
summary: 给 AI 加一层“经验库”，不用重训模型就能在不同公司规则下持续改错。
tags:
- paper
- ai
title: 'Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across
  Contexts'
url: https://arxiv.org/abs/2612.51092v1
---

# Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across Contexts

- **原标题**: Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across Contexts
- **作者**: Haozheng Du, Emily Lu, Hangfeng He
- **来源**: arXiv
- **发表日期**: 2026-12-31
- **原文**: [https://arxiv.org/abs/2612.51092v1](https://arxiv.org/abs/2612.51092v1)
- **AI 评分**: 7.8 / 10  (这篇论文直接落在 AI 工程领域，提出了带作用域的错误修复图谱 (SERG) 和 OrgWorld 企业基准，适合做 AI Agent 工作流的内容讲解。概念较清晰但包含图谱结构和基准细节，需要一些解读；无权重更新的持续学习思路可迁移到工程项目中。)

## 一句话结论
给 AI 加一层“经验库”，不用重训模型就能在不同公司规则下持续改错。

## 通俗解读
背景：AI 代理要在多个组织里干活，既要用通用流程，又要遵守各家的特殊规定，改对 A 公司的错误可能害了 B 公司。方法：作者不重训模型，而是建两个图：一个记工作流程，一个记“什么错、怎么修、在什么上下文修过”，新任务先查这个经验图再决定能不能套用。发现：在企业模拟环境里，比普通提示和少样本提示强 4.2 到 15 个百分点，外来测试也更好。意义：这是一次“不更新权重也能越用越聪明”的持续学习尝试。

## 关键方法
把 AI 犯过的错和正确修法存成结构化的“问题-修法-上下文”图，下次先判断这次的情况和以前修过的像不像，像才套用，不符就不用；等于给模型外挂一本不断加页的经验笔记本，而不是改它脑子里的知识。

## 对你的启发

- **程序员视角**: 可以做成 agent 的错误经验库：按服务、环境、版本打标签存修复方案，检索时比对上下文再合并，别让一个环境的修复污染另一个环境。
- **投资视角**: 强化“记忆/经验层是 AI 应用刚需”这条线，关注做 agent memory、上下文和状态管理的公司，纯堆模型权重的护城河在变弱。
- **内容视角**: 钩子：“不改模型，只记笔记，AI 越用越聪明。”用两家公司规则冲突的小例子演示错一次、记一次、第二次对了。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.51092v1)