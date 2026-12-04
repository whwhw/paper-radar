---
area: tech
created: '2026-12-04'
id: rss:dfa954973af4469b
score: 8.4
source: Nature Machine Intelligence
starred: false
status: reference
summary: 数据越脏模型越差，但差得很有规律，可以提前算出来
tags:
- paper
- tech
title: A new scaling law for biological foundation models
url: https://www.nature.com/articles/s42256-026-01351-4
---

# A new scaling law for biological foundation models

- **原标题**: A new scaling law for biological foundation models
- **作者**: Lorin Crawford
- **来源**: Nature Machine Intelligence
- **发表日期**: 2026-12-04
- **原文**: [https://www.nature.com/articles/s42256-026-01351-4](https://www.nature.com/articles/s42256-026-01351-4)
- **AI 评分**: 8.4 / 10  (这是AI基础模型（生物方向）的缩放定律研究，属于核心AI和科学交叉领域，且核心发现‘噪声缩放定律’概念清晰，只需一句话就能讲明白。对程序员做AI工程（数据质量与模型性能关系）、内容创作者做‘数据噪声决定模型天花板’的科普选题都有直接启发。)

## 一句话结论
数据越脏模型越差，但差得很有规律，可以提前算出来

## 通俗解读
过去几年AI圈有个定律：模型越大、数据越多、算力越强，效果就越好（这就是scaling law，缩放定律）。但大家默认训练数据得是干净的。这篇论文发现：数据里的噪声（错误、杂音）也有自己的缩放定律——噪声越多，模型效果越差，而且这个下降关系是可预测的、有数学规律的。意义在于：以后不用盲目清洗数据，可以算清楚'多洗一点数据值不值'，把数据质量变成可以量化的工程参数。

## 关键方法
把训练数据人为加入不同比例的噪声，训练同一批模型，画出'噪声比例 vs 模型表现'的曲线。发现两者在对数坐标下近似线性，也就是噪声每翻一倍，性能下降一个固定量——就像音量旋钮，每转一格降固定分贝，而不是乱掉。

## 对你的启发

- **程序员视角**: 训练自己的小模型或微调数据时，可以先跑个'噪声敏感性测试'：故意加入1%、5%、10%的脏数据看性能曲线，用外推判断清洗投入的ROI，而不是无脑全量清洗。
- **投资视角**: 长期看，'高质量专有数据'的护城河会被这条定律量化加固——数据清洗和筛选工具、合成数据公司值得关注；反过来说，声称靠海量爬虫数据就能追平头部模型的故事要打折。
- **内容视角**: 抖音钩子：'AI圈都在传的缩放定律，被补上了最后一块拼图——数据越脏，模型越蠢，而且蠢得有公式，能算出来。' 用'噪音分贝旋钮'的类比做可视化，讲清楚为什么大厂肯花大钱洗数据。

## 原文 → 进一步阅读
- [原文链接](https://www.nature.com/articles/s42256-026-01351-4)