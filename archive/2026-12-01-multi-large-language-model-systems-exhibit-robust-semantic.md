---
area: tech
created: '2026-12-01'
id: rss:ee1eb04f3bcb865b
score: 8.4
source: Nature Machine Intelligence
starred: false
status: reference
summary: 多个大模型互相聊天会越聊越像复读机，而且怎么都救不回来。
tags:
- paper
- tech
title: Multi-large language model systems exhibit robust semantic collapse
url: https://www.nature.com/articles/s42256-026-01345-2
---

# Multi-large language model systems exhibit robust semantic collapse

- **原标题**: Multi-large language model systems exhibit robust semantic collapse
- **作者**: James Evans
- **来源**: Nature Machine Intelligence
- **发表日期**: 2026-12-01
- **原文**: [https://www.nature.com/articles/s42256-026-01345-2](https://www.nature.com/articles/s42256-026-01345-2)
- **AI 评分**: 8.4 / 10  (多 LLM 闭环对话出现语义坍缩、13 种干预都救不回来，直接属于 AI 工程核心议题，也牵涉复杂系统里的反馈与退化。概念用一句话就能讲清，不需要数学也能懂；对做 AI 自动化工作流和抖音技术号都是现成的选题，还能类推到内容生态和加密社区的信息同质化。)

## 一句话结论
多个大模型互相聊天会越聊越像复读机，而且怎么都救不回来。

## 通俗解读
背景：现在很多系统让多个 AI 模型互相对话、互相评审，想靠“多智能体讨论”提升质量。方法：研究者让多个大模型在闭环里持续对话，观察词汇和语义的变化，并尝试了 13 种干预手段（调整解码方式、强化学习等）。发现：对话越久，用词越来越花哨，但表达的意思范围越来越窄，最终所有模型趋同，语义多样性崩塌；13 种措施无一能稳定逆转。意义：多智能体“互相讨论”不等于更聪明，可能一起退化成同一个回音壁，这给多智能体系统的设计泼了盆冷水。

## 关键方法
可以理解成“传话游戏”实验：让多个 AI 反复互相传话，同时测量它们用了多少种不同的词、表达了多宽的意思。再往这个循环里加各种“解药”（换采样方式、加强化学习），看能不能阻止意思越传越窄。

## 对你的启发

- **程序员视角**: 多智能体工作流要小心“趋同退化”：给每个 agent 设定不同角色、不同信息源，并且定期引入外部真实数据做校准；同时监控输出多样性指标，一旦交叉评审后所有 agent 意见高度一致，就先怀疑是不是集体跑偏了。
- **投资视角**: 对“多 Agent 自动科研、自动交易”这类叙事要打折：模型互评可能放大共识而不是发现真相，在加密和 AI 赛道里，真正值钱的是能接入独立外部信号源的系统，而不是关起门来互相点赞的模型群。
- **内容视角**: 抖音钩子：“我让 5 个 AI 开了一场会，结果它们集体变成了复读机”——用传话游戏拍个可视化实验，演示多 AI 协作的隐藏坑，结尾抛“所以我做 Agent 工作流时必须加这一招”。

## 原文 → 进一步阅读
- [原文链接](https://www.nature.com/articles/s42256-026-01345-2)