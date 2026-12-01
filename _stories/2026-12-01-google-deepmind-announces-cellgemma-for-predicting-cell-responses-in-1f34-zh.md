---
layout: story
lang: zh
date: 2026-12-01 18:27:31 -0500
issue: "2026-12-01"
story_id: "google-deepmind-announces-cellgemma-for-predicting-cell-responses-in-1f34"
permalink: "/zh/2026/12/01/google-deepmind-announces-cellgemma-for-predicting-cell-responses-in-1f34/"
title: "Google DeepMind 发布 CellGemma，预测细胞反应以加速癌症研究"
dek: "Google DeepMind 在官方博客中介绍了 CellGemma，这是一个专门预测细胞反应、面向癌症研究的 AI 模型，目标用户是需要在开展实验前先筛选假设的生物医学研究人员。"
description: "Google DeepMind 在官方博客中介绍了 CellGemma，这是一个专门预测细胞反应、面向癌症研究的 AI 模型，目标用户是需要在开展实验前先筛选假设的生物医学研究人员。"
section: "ai-news"
rank: 203
edition: 2
section_rank: 3
score: 7.0
status: "Announced"
source_name: "Google"
source_url: "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50717614"
published_at: "2026-12-01T17:06:27+00:00"
tags: ["biomedical AI", "cancer research", "Google DeepMind", "CellGemma", "AI for science"]
topics: ["biomedical-ai", "cancer-research", "google-deepmind", "cellgemma", "ai-for-science"]
order: "20261201-2-996"
image: "/assets/stories/2026-12-01/google-deepmind-announces-cellgemma-for-predicting-cell-responses-in-1f34-share.jpg"
art: "/assets/stories/2026-12-01/google-deepmind-announces-cellgemma-for-predicting-cell-responses-in-1f34.jpg"
thumb: "/assets/stories/2026-12-01/google-deepmind-announces-cellgemma-for-predicting-cell-responses-in-1f34-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g3f73209a9363ccb9d767103e07b6d19ab408e4ad793cda3487f580994d27e49532b054df9c1ed3357bc0f98e8a0456ca77cc8a601d322b8297be79dd3dfb6aed_1280.jpg", "author": "Kost9n4", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/analysis-biochemistry-biologist-2030265/", "provider": "Pixabay", "width": 5443, "height": 3629}
---

{% raw %}
<div class="story-lead" markdown="1">

Google DeepMind 在官方博客中介绍了 CellGemma，这是一个专门预测细胞反应、面向癌症研究的 AI 模型，目标用户是需要在开展实验前先筛选假设的生物医学研究人员。这属于厂商发布公告：博客本身没有给出可供独立核验的评测结果，模型的参数规模、许可证条款与训练方法细节需要查阅随附的模型资料。

公告也未说明该模型相对常规基因表达数据分析的增量究竟在哪里。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** Google DeepMind 的公告称，CellGemma 是其新一代开放基础模型，用于预测人类细胞对候选疗法的反应，帮助研究者在虚拟环境中筛选数千种药物和基因靶点。
- **尚未证实：** 现有来源未提供独立的基准测试或复现结果；实验室中找出能让耐药癌细胞对 CAR T 疗法更敏感的药物这一结论，目前仅来自公司公告及单篇报道；具体许可条款、权重获取方式和通用可用时间也未说明。

</div>

## 背景

细胞应答预测要解决的是：当某个基因被敲低、激活或被药物作用后，细胞内的基因表达会如何变化。这类问题通常依靠大规模扰动筛选实验（例如 Perturb-seq，把 CRISPR 扰动与单细胞测序结合）来测量，成本高、通量有限。生物医学 AI 模型试图从已有的表达数据中学习这种“扰动—反应”映射，从而在湿实验之前缩小候选靶点范围，这也是癌症研究中最耗费时间的环节之一。

## 为什么重要

对癌症研究者而言，实际影响取决于它能否在真实筛选任务上胜过简单基线：有评论者指出，被对比的基线只是“预测平均反应”，若属实，说明该领域既有模型连这一水平都未达到，而 CellGemma 的增益仍需独立复现才能判断。团队在采用前应先核对许可证条款与模型规模是否匹配自有算力。

## 后续看点

值得留意的是 DeepMind 是否公开更完整的基准结果，而不只是与“预测平均反应”的均值基线对比；以及是否放出可下载的模型权重，供外部团队复现评测。

## 本事件的相关报道

- 2026-12-01 · Google DeepMind: [CellGemma: Predicting cell responses to help accelerate cancer research](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)
- 2026-12-01 · Google: [CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)

## 延伸阅读

- [CellGemma: Predicting cell responses to help accelerate ...](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)
- [Google DeepMind Releases CellGemma for Virtual Cancer Drug ...](https://www.unite.ai/google-deepmind-releases-cellgemma-for-virtual-cancer-drug-screens/)
- [Google's CellGemma uses 564 million cell states to screen ...](https://interestingengineering.com/ai-robotics/google-cellgemma-cancer-drug-discovery)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

最实质的质疑集中在评测设计：一位评论者指出，CellGemma 超越的基线不过是“预测平均反应”，并认为这一点本身才该是重点；另一位评论者则追问，在基因被 token 化、并指向 GPNMB 靶点的情况下，它与常规基于基因表达数据的代谢通路检索有何本质区别。也有评论持乐观态度，称这是 AI 在寻找新疗法上实现“工业化规模”研究的开端，同时有人注意到该模型体量很小，并在讨论从蛋白质到分子、生化层面是否必须逐层建模。

</div>

{% endraw %}
