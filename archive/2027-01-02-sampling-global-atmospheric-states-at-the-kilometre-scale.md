---
area: tech
created: '2027-01-02'
id: rss:9966aa1252735c93
score: 7.1
source: Nature Machine Intelligence
starred: false
status: reference
summary: 用扩散模型把全球大气模拟到公里级，不靠传统方程也能算气候。
tags:
- paper
- tech
title: Sampling global atmospheric states at the kilometre scale with denoising diffusion
url: https://www.nature.com/articles/s42256-026-01343-4
---

# Sampling global atmospheric states at the kilometre scale with denoising diffusion

- **原标题**: Sampling global atmospheric states at the kilometre scale with denoising diffusion
- **作者**: Michael S. Pritchard
- **来源**: Nature Machine Intelligence
- **发表日期**: 2027-01-02
- **原文**: [https://www.nature.com/articles/s42256-026-01343-4](https://www.nature.com/articles/s42256-026-01343-4)
- **AI 评分**: 7.1 / 10  (该论文属于 AI 与科学计算/气候模拟的交叉，与用户核心领域的 AI 和科技高度相关；摘要较简洁，但抽象度高，缺少具体案例，非学术读者需要一定背景才能理解；扩散模型用于高分辨率全球气候采样，对关注 AI 工程、自动化流程和前沿趋势的用户有迁移启发，但工程细节偏深。)

## 一句话结论
用扩散模型把全球大气模拟到公里级，不靠传统方程也能算气候。

## 通俗解读
传统气候模拟像用算盘一步步推演大气运动，分辨率越高越烧算力，还常缺数据。这篇工作把AI生图那套“扩散模型”（先把画面打乱再一步步还原）换成了全球大气状态：先训练模型从噪声还原真实天气图，训练数据是残缺、格式不统一的观测资料。结果它能生成公里级的全球大气样本，逼真到可以当模拟用。意义是：气候预测从“必须解方程”多了一条“学数据分布”的路，且更便宜、能吃脏数据。

## 关键方法
类比：先把一张天气图彻底打成雪花噪点，再训练AI一步步“擦”回清晰天气图；教会它之后，从纯噪声出发就能凭空画出逼真天气。核心是把物理模拟换成学习数据分布，数据不齐全也能学。

## 对你的启发

- **程序员视角**: 可借鉴“不完整数据+扩散生成”的思路做工程：数据脏、缺字段、多源的场景别急着清洗，先用生成模型补全或做数据增广，再跑下游任务。
- **投资视角**: 信号是AI正在啃物理模拟这类“算力壁垒”赛道，科学计算、气候风险建模的AI替代逻辑增强，利好长周期算力与能源叙事。
- **内容视角**: 钩子：“AI开始自己造天气了——以后天气预报不靠超级计算机，靠‘反向擦雪花’？”用‘把台风图打糊再擦回来’的动画讲扩散模型，蹭气候+AI双热点。

## 原文 → 进一步阅读
- [原文链接](https://www.nature.com/articles/s42256-026-01343-4)