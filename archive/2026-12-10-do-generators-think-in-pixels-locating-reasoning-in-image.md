---
area: tech
created: '2026-12-11'
id: arxiv:2612.17285
score: 8.4
source: arXiv
starred: false
status: reference
summary: 图像/视频生成器主要靠文字推理，而非像素推理，失败多因不会画而非不会想。
tags:
- paper
- ai
title: Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators
url: https://arxiv.org/abs/2612.17285v1
---

# Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators

- **原标题**: Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators
- **作者**: Qianqi Yan, Jinru Han, Kaizhi Zheng, Yuhang Gan, Xin Eric Wang
- **来源**: arXiv
- **发表日期**: 2026-12-10
- **原文**: [https://arxiv.org/abs/2612.17285v1](https://arxiv.org/abs/2612.17285v1)
- **AI 评分**: 8.4 / 10  (该论文直接切入 AI 图像/视频生成器的推理机制，属于核心 AI 领域，且对程序员理解生成模型的能力边界、对内容创作者讲解“AI 是否真会思考”都有强启发。摘要用“像素 vs 文字”的对比和诊断实验说明问题，虽涉及基准但概念清晰，非学术读者也能抓住核心结论。)

## 一句话结论
图像/视频生成器主要靠文字推理，而非像素推理，失败多因不会画而非不会想。

## 通俗解读
图像/视频生成器常被当作视觉推理器：给图出题，它们生成答案。但成功时，我们不清楚推理是在像素还是文字中发生；失败时，也不确定是缺答案还是缺绘图能力。研究者用 PixelProbe 测试套件（1800 题）区分这些情况。结果发现：只有一款模型能解数学题，且靠文字推理并重写指令；其他模型几乎全失败，却能画出给定答案。思考轨迹有时含正确答案，但图像里没有。迷宫题多靠捷径（沿外走廊），给定解也画不出 ARC 网格。结论：生成器用文字推理，失败主要在把答案从文字搬到图像。

## 关键方法
将同一问题以三种视图呈现：解题并画答案、画给定答案、用文字回答；对比模型表现，定位推理发生在哪一步。

## 对你的启发

- **程序员视角**: 在设计多模态应用时，应拆解推理与生成步骤，明确模型擅长文字推理而非直接像素推理，可先文字推理再转图像。
- **投资视角**: 当前生成模型在视觉推理上存在明显短板，投资于能弥补'文字到图像'转换瓶颈的技术或团队可能有潜力。
- **内容视角**: 抖音钩子：'AI 画图很牛，但它真的会推理吗？实测发现它只会用文字思考！'

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.17285v1)