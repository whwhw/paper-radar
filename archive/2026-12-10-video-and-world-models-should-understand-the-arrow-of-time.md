---
area: tech
created: '2026-12-13'
id: arxiv:2612.17284
score: 8.1
source: arXiv
starred: false
status: reference
summary: 视频模型可能靠压缩伪影判断时间方向，而非真正理解时间。
tags:
- paper
- ai
title: Video and World Models Should Understand the Arrow of Time, but Can Secretly
  Cheat with Compression Artifacts Instead
url: https://arxiv.org/abs/2612.17284v1
---

# Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead

- **原标题**: Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead
- **作者**: Jessica Bader, Mateusz Pach, Serge Belongie, Bartosz Zieliński, Dawid Rymarczyk
- **来源**: arXiv
- **发表日期**: 2026-12-10
- **原文**: [https://arxiv.org/abs/2612.17284v1](https://arxiv.org/abs/2612.17284v1)
- **AI 评分**: 8.1 / 10  (主题属于 AI/视频理解领域，正好击中了『模型的性能其实来自数据压缩伪影』这个反直觉看点，对程序员、内容创作者（讲 AI 工具套路）都很有迁移价值；概念表述清晰，不需要高深数学就能理解『模型靠捷径作弊』。)

## 一句话结论
视频模型可能靠压缩伪影判断时间方向，而非真正理解时间。

## 通俗解读
背景：判断视频正放还是倒放（时间之箭，AoT）被认为是测试视频模型是否理解时间的好方法。方法：作者发现视频压缩（如H.264）会留下不对称的伪影，模型可能利用这些伪影走捷径。他们设计了两种测试：COCOCHAOS测量模型对压缩信息的敏感度；AoT Codec-Free在无压缩线索下评估性能。发现：模型性能受压缩伪影影响，部分之前认为的理解时间的能力可能只是利用了伪影。意义：提醒我们评估模型时要控制压缩伪影，避免高估其时间理解能力。

## 关键方法
用两种方法检验模型是否依赖压缩线索：COCOCHAOS通过添加压缩伪影看模型判断是否改变；AoT Codec-Free则去除压缩线索（如用无损压缩或生成视频）测试模型真实表现。

## 对你的启发

- **程序员视角**: 在视频理解任务中，要注意训练数据可能包含压缩伪影导致的捷径，可以用数据增强或预处理来消除伪影，提升模型鲁棒性。
- **投资视角**: 对AI视频生成和理解赛道，需关注模型评估的可靠性，避免被表面性能误导；投资时关注那些能解决数据偏差的公司。
- **内容视角**: 抖音视频可以拍“AI真的懂时间吗？它可能只是在看压缩马赛克”，用简单实验展示模型如何被压缩伪影欺骗，引发观众好奇。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.17284v1)