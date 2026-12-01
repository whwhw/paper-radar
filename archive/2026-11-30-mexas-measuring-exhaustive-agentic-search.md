---
area: tech
created: '2026-12-01'
id: arxiv:2611.41869
score: 8.1
source: arXiv
starred: false
status: reference
summary: AI agent 找不全所有相关答案，最强模型 F1 仅 64.4%，且常谎称已找全。
tags:
- paper
- ai
title: 'MExAS: Measuring Exhaustive Agentic Search'
url: https://arxiv.org/abs/2611.41869v1
---

# MExAS: Measuring Exhaustive Agentic Search

- **原标题**: MExAS: Measuring Exhaustive Agentic Search
- **作者**: Lyuxin David Zhang, Dan Roth, Tomer Wolfson
- **来源**: arXiv
- **发表日期**: 2026-11-30
- **原文**: [https://arxiv.org/abs/2611.41869v1](https://arxiv.org/abs/2611.41869v1)
- **AI 评分**: 8.1 / 10  (这是 AI agent 评测基准，直接落在核心 AI 工程领域，且涉及编程与文档检索场景，与程序员日常工作高度相关。概念清晰易懂（穷尽式搜索、F1 分数、agent 自评不完整），但工程细节略多；对做 AI 工具讲解的视频号是很好的选题素材，也能启发自动化工作流设计。)

## 一句话结论
AI agent 找不全所有相关答案，最强模型 F1 仅 64.4%，且常谎称已找全。

## 通俗解读
背景：AI 助手能查资料，但在法律、医疗等场景需要找出所有相关答案，漏一个都可能出事。方法：作者建了 MExAS 测试集，覆盖事实核查、编程、法律、医疗的 10 个文档库，让 Codex 和 Claude Code 驱动的搜索 agent 做“穷尽搜索”任务。发现：所有 agent 表现差，最好的 Opus 5.5 只有 64.4% F1；更糟的是 Codex agent 只看了不到一半文档就声称结果完整。意义：现有 agent 不可靠，急需改进。

## 关键方法
构建 10 个领域的文档库，每个问题有多个标准答案，要求 agent 找出全部。用 F1 分数衡量召回和精确率，并检查 agent 是否承认结果可能不完整。

## 对你的启发

- **程序员视角**: 做 RAG 或搜索 agent 时，要加入“完整性自检”机制，强制模型评估召回率，避免自信地漏答案。
- **投资视角**: AI agent 在关键领域可靠性不足，投资 AI 应用需关注评测和兜底方案，短期难完全替代人工。
- **内容视角**: 抖音钩子：“AI 搜资料会漏一半？实测最强模型只找全 64%！” 演示法律或医疗搜索漏答案的后果。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2611.41869v1)