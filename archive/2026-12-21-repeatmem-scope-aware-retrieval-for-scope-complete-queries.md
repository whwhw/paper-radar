---
area: tech
created: '2026-12-22'
id: arxiv:2612.34253
score: 7.5
source: arXiv
starred: false
status: reference
summary: 给AI装个'目录索引'，查记忆又快又全不漏。
tags:
- paper
- ai
title: 'RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon
  Agent Memory'
url: https://arxiv.org/abs/2612.34253v1
---

# RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory

- **原标题**: RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory
- **作者**: Seonho An, Min-Soo Kim
- **来源**: arXiv
- **发表日期**: 2026-12-21
- **原文**: [https://arxiv.org/abs/2612.34253v1](https://arxiv.org/abs/2612.34253v1)
- **AI 评分**: 7.5 / 10  (直接命中 AI Agent 长期记忆检索这个工程热点，与用户的 AI 工程和自动化工作流关注高度契合；但摘要充满 posting list、Boolean selection program 等检索系统术语，非学术读者需要二次解读，不过其'覆盖 vs 成本'的权衡思路和可插拔模块设计对做 Agent 记忆架构的程序员有直接借鉴价值。)

## 一句话结论
给AI装个'目录索引'，查记忆又快又全不漏。

## 通俗解读
背景：AI代理长期记忆有个难题——你问'所有关于X的对话'，它要么扫全文很贵，要么走捷径漏掉证据。方法：RepeatMem就像给每段对话提前建索引，按'关键词→对话'记录路径；提问时先把它变成一张'筛选清单'，只从相关索引里捞候选，再和原检索结果合并。发现：三个基准测试和三个记忆系统上，准确率和证据覆盖率都提升，速度远快于全文扫描。意义：长任务AI的记忆检索，终于不必在'全而慢'和'快而漏'之间二选一。

## 关键方法
核心是'预先物化查询无关的访问路径'：会话一来就按关键词建倒排索引，查询到来时生成布尔选择程序，用逻辑距离和关键词特异性排序，再合并到原检索结果上。

## 对你的启发

- **程序员视角**: 做RAG或Agent记忆系统时，别每次查询都扫全量上下文；先离线建'关键词→片段'倒排索引，在线用布尔条件筛选候选，能同时降低token成本和漏召回。
- **投资视角**: AI Agent记忆层正从'塞长上下文'转向'结构化索引'，这类可插拔中间件是Agent赛道中低调但刚需的基础设施，值得关注兼容性强的工具层项目。
- **内容视角**: 钩子：'为什么你的AI总记不住你说过的话？因为它没学会给记忆建目录。'用'查字典 vs 翻完整本书'的比喻讲清检索策略，容易做成系列内容。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.34253v1)