---
area: tech
created: '2026-12-25'
id: arxiv:2612.41435
score: 7.8
source: arXiv
starred: false
status: reference
summary: 多智能体系统靠一棵'主张树'接力做研究，破解了40年未解难题。
tags:
- paper
- ai
title: 'Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure'
url: https://arxiv.org/abs/2612.41435v1
---

# Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure

- **原标题**: Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure
- **作者**: Guanlin Mo, Kangke Cheng, Hu Ding
- **来源**: arXiv
- **发表日期**: 2026-12-24
- **原文**: [https://arxiv.org/abs/2612.41435v1](https://arxiv.org/abs/2612.41435v1)
- **AI 评分**: 7.8 / 10  (该论文属于 AI/科技核心领域，展示多智能体系统在长期研究中的自主闭环，并附有解决四十年开放问题的案例，领域相关性强且对工程自动化有启发。但摘要包含 Delaunay 三角剖分、区间算术等较深数学细节，对普通读者不够友好，整体概念仍可理解。)

## 一句话结论
多智能体系统靠一棵'主张树'接力做研究，破解了40年未解难题。

## 通俗解读
背景：大语言模型智能体已能证明研究级定理，但单个智能体长会话会'变糊涂'，工作随会话结束而丢失。方法：Ramulus把每条研究线存成普通程序维护的'主张树'，一个智能体干完，下一个接手接着干，跨会话、跨轮次持续积累。发现：它证明了平面Delaunay三角剖分的最坏伸展因子精确为1.5934986...，悬了约40年的问题被彻底关闭，且给出两种独立证明，数值步骤用区间算术验证。意义：AI智能体从'一次性解题'升级为'长期接力研究'，还能从一段话题描述自主提出问题并评估其价值与可行性。

## 关键方法
核心不是更强模型，而是把记忆外置：用普通数据结构（主张树）当'研究账本'，每步结论都落盘，智能体只负责在树上读写。这像接力赛而非一个人跑全程——每次交接都是干净的上下文，避免长对话里的判断衰减。

## 对你的启发

- **程序员视角**: 多智能体系统别指望'上下文窗口硬扛'，把状态写成外部可持久化的树/图结构，让每次调用都是无状态 worker，这套'主张树+接力'模式可直接搬到自动化工作流和代码 Agent 上。
- **投资视角**: 这强化了'AI 从工具走向自主科研/工程劳动者'的叙事：若能长期无人值守推进开放问题，AI 公司的护城河会从模型转向'记忆与调度基础设施'，值得关注做 agent 编排与持久化记忆的赛道。
- **内容视角**: 钩子：'AI 把一道悬了40年的数学难题证完了，靠的不是更聪明，而是一本接力账本'——顺带拆解为什么'一个 Agent 干到底'注定翻车，以及多 Agent 的正确协作姿势。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.41435v1)