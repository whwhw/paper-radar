---
area: tech
created: '2026-12-22'
id: arxiv:2612.34255
score: 7.8
source: arXiv
starred: false
status: reference
summary: 会写代码的 AI，比会画图的 AI 更擅长精准做图，但风格不如 AI 画师。
tags:
- paper
- ai
title: 'VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem
  Solvers'
url: https://arxiv.org/abs/2612.34255v1
---

# VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers

- **原标题**: VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers
- **作者**: Lai Wei, Yatai Li, Junhao Zhou, Xing Wang, Jin Wang
- **来源**: arXiv
- **发表日期**: 2026-12-21
- **原文**: [https://arxiv.org/abs/2612.34255v1](https://arxiv.org/abs/2612.34255v1)
- **AI 评分**: 7.8 / 10  (主题是 AI 编程智能体以代码方式生成视觉内容，直接落在用户核心 AI 工程领域，且与全栈程序员视角高度贴合。摘要概念不算生涩，但涉及扩散模型、像素级预测和多项评估指标，对非学术读者需要一定背景知识；'用代码替代黑箱生成模型'的思路对抖音技术号选题和自动化工作流都有迁移价值。)

## 一句话结论
会写代码的 AI，比会画图的 AI 更擅长精准做图，但风格不如 AI 画师。

## 通俗解读
以往 AI 画图靠“扩散”这类黑盒模型，出错难查。这篇论文让多模态大模型用代码（SVG/Pillow）一步步画图，过程可追溯。团队建了 VS-Code Bench 测了 1373 个任务（图像/视频生成编辑、像素预测），对比代码智能体和专用视觉模型：代码智能体在结构化任务上更优，7 项像素任务赢 5 项，GPT-6.3 Astra 还超过专家；但外观和动态真实感仍不如扩散模型。意义：代码成了视觉任务的统一、可控接口。

## 关键方法
不用像素级黑盒生成，而是用代码把画面拆成绘图命令（如画圆、描边、填色），AI 像程序员写脚本一样搭画面；代码写错能直接改，改完重跑。就好比做 PPT 时，你打开母版改主题色，而不是只贴一张成品图。

## 对你的启发

- **程序员视角**: 工程里需要“可追溯、可复现的视觉产出”时（图表、示意图、视频模板），先把任务写成代码工作流，让 AI 生成可执行代码再渲染，出错能逐行排查，比反复调图像生成提示词稳定。
- **投资视角**: 说明扩散模型并非通吃，代码式生成可能在可控性要求高的场景（设计、工业、AR）抢市场；但“精度对真实感”的取舍仍利好有高质量数据和大参数量的玩家，别急着押注一方。
- **内容视角**: 钩子：“AI 画图老是改不对？让它改代码就行！”视频里现场对比“扩散出图翻车、代码重画一秒修好”，再展示可追溯的代码，程序员人设很加分。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.34255v1)