---
area: tech
created: '2026-12-29'
id: arxiv:2612.44150
score: 8.4
source: arXiv
starred: false
status: reference
summary: AI代理的“选择性遗忘”几乎失效：6个长期记忆系统全不达标，目标忘记率仅2%–15%。
tags:
- paper
- ai
title: Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective
  Forgetting
url: https://arxiv.org/abs/2612.44150v1
---

# Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting

- **原标题**: Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting
- **作者**: Wenjing Tan, Xiaowen Huang, Jitao Sang
- **来源**: arXiv
- **发表日期**: 2026-12-28
- **原文**: [https://arxiv.org/abs/2612.44150v1](https://arxiv.org/abs/2612.44150v1)
- **AI 评分**: 8.4 / 10  (该论文聚焦 AI 智能体的长期记忆与选择性遗忘，属于核心 AI 领域，且对 AI 工程实践有直接参考价值。概念清晰但涉及一些评测细节，非学术读者也能理解核心结论；遗忘失败的现象对内容创作者和投资者都有启发。)

## 一句话结论
AI代理的“选择性遗忘”几乎失效：6个长期记忆系统全不达标，目标忘记率仅2%–15%。

## 通俗解读
个性化AI代理靠长期记忆积累用户知识，但“选择性遗忘”（按用户意图、时效、价值删除信息并阻断其影响）同样关键。现有评测只看“能不能想起来”，忽略“忘了还漏不漏、行为还受不受影响”。作者构建MEMFORGET基准，覆盖时间更新、撤销偏好、隐私擦除、价值判别、局部定向遗忘五类场景，同时测检索和行为输出，并经规则+LLM+人工三重质检。结果：6个记忆代理和5个全上下文大模型无一满足全部约束；外部记忆架构有时还不如同底座全上下文；撤销的偏好仍影响决策；直接与间接隐私擦除准确率差达52个百分点；目标遗忘率仅2%–15%。意义：可靠遗忘需记忆管理、检索、生成三环节协同，调检索预算只能权衡召回与泄漏，保不了安全。

## 关键方法
把“该忘的东西”拆成五类考题（过时、撤销偏好、隐私、价值、定向），每类既查Agent内部记忆库有没有删干净（直接），也查它回答时会不会间接说出来或行为上仍被影响（间接），最后用规则校验+大模型初筛+人工复核保证题目质量。

## 对你的启发

- **程序员视角**: 给RAG或Agent记忆系统做评测时，别只测召回率，要加“遗忘测试集”：删掉一条用户偏好后，检查检索结果和最终回答是否仍泄露它——这是很多内部知识库/客服Agent的真实合规风险。
- **投资视角**: 说明当前Agent产品在“数据删除/隐私合规”上是硬伤，欧盟AI法案和隐私法规落地时，记忆层治理能力可能成为护城河，利好做记忆管理中间件的团队。
- **内容视角**: 钩子："我让AI忘记我的密码，结果它答错了——但它居然还知道我密码是几位数"——用实验演示撤销偏好后AI行为仍被污染，讲清“AI记忆不是删除就没事了”。

## 原文 → 进一步阅读
- [原文链接](https://arxiv.org/abs/2612.44150v1)