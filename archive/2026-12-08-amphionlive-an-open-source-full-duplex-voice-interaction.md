---
area: tech
created: '2026-12-09'
id: arxiv:2612.13684
score: 8.5
source: arXiv
starred: false
status: reference
summary: 开源语音助手能边听、边说、边干活，还能打断和纠正，响应只需80毫秒。
tags:
- paper
- ai
title: 'AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent'
url: https://arxiv.org/abs/2612.13684v1
---

# AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent

- **原标题**: AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent
- **作者**: Jiaqi Li, Yutong Bian, Yanglin Zhang, Zihao Wang, Wancheng Niu
- **来源**: arXiv
- **发表日期**: 2026-12-08
- **原文**: [https://arxiv.org/abs/2612.13684v1](https://arxiv.org/abs/2612.13684v1)
- **AI 评分**: 8.5 / 10  (这是实时全双工语音Agent的开源项目，直接属于AI工程和Agent工作流核心领域，且与Claude Code、Codex CLI等工具集成，契合程序员用户关注方向；摘要工程术语较多但整体概念清晰，不过仍需要一定背景才能完全理解；语音+工具调用+可打断的交互范式对AI工具讲解内容创作和自动化工作流搭建都有很强迁移启发。)

## 一句话结论
开源语音助手能边听、边说、边干活，还能打断和纠正，响应只需80毫秒。

## 通俗解读
现有语音助手要么只能轮着说，要么反应慢半拍。AmphionLive把系统拆成两个角色：一个“快嘴”前端每80毫秒判断该谁说、该不该打断，一个“慢想”后端大模型异步处理任务和调用工具。团队还造了5.58万小时的双声道对话数据来训练。结果是用户能随时插话、纠错，同时听到任务进度，9B模型在工具调用上领先同类开源模型，还能直接接入Claude Code等编程工具。

## 关键方法
把语音交互拆成快慢两条路：前端轻量模型高频决策“现在谁说话”，后端大模型异步干活，中间用队列通信，像餐馆里服务员（前端）随时招呼客人，后厨（后端）慢慢做菜但能随时汇报进度。

## 对你的启发

- **程序员视角**: 做语音Agent时可以参考“快前端+慢后端”架构：用轻量模型做实时决策（如打断、轮次），复杂任务扔给异步LLM，避免端到端延迟；还能直接集成到Claude Code等CLI工具里。
- **投资视角**: 语音交互是AI落地的重要入口，开源全双工方案降低门槛，利好AI应用层和边缘推理芯片；但需观察其实际部署效果和生态整合速度，短期对巨头护城河影响有限。
- **内容视角**: 抖音钩子：“我让AI边听我说话边写代码，还能随时打断纠正——开源项目AmphionLive实测”，演示中途插话改需求，突出自然交互和工具调用。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.13684v1)