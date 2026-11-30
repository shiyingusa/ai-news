---
layout: story
lang: zh
date: 2026-11-30 06:27:48 -0500
issue: "2026-11-30"
story_id: "preprint-claims-one-shot-vlm-backdoors-by-editing-weights-directly-abb9"
permalink: "/zh/2026/11/30/preprint-claims-one-shot-vlm-backdoors-by-editing-weights-directly-abb9/"
title: "TrojanMaxxing 论文称无需梯度下降即可一次性植入 VLM 后门"
dek: "一篇题为《TrojanMaxxing》的 arXiv 论文声称，可以用“权重空间编程”（weight-space programming）一次性给视觉语言模型（VLM，能同时处理图像和文本的模型）植入后门：不依赖梯度下降…"
description: "一篇题为《TrojanMaxxing》的 arXiv 论文声称，可以用“权重空间编程”（weight-space programming）一次性给视觉语言模型（VLM，能同时处理图像和文本的模型）植入后门：不依赖梯度下降…"
section: "ai-news"
rank: 1
edition: 0
section_rank: 1
score: 7.0
status: "Demonstrated"
source_name: "arXiv"
source_url: "https://arxiv.org/abs/2611.27425"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50689903"
published_at: "2026-11-29T17:12:02+00:00"
tags: ["AI security", "VLM backdoors", "weight-space programming", "adversarial ML", "model safety"]
topics: ["ai-security", "vlm-backdoors", "weight-space-programming", "adversarial-ml", "model-safety"]
order: "20261130-0-998"
image: "/assets/stories/2026-11-30/preprint-claims-one-shot-vlm-backdoors-by-editing-weights-directly-abb9-share.jpg"
art: "/assets/stories/2026-11-30/preprint-claims-one-shot-vlm-backdoors-by-editing-weights-directly-abb9.jpg"
thumb: "/assets/stories/2026-11-30/preprint-claims-one-shot-vlm-backdoors-by-editing-weights-directly-abb9-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gcc897db52e9727d3fdc5f3189cf0a246d581801158f99395e1e435a10fd509ffb48d0c18e2a1bf88a82d09fdb450967bf3f381957a16fc1b4418d403c6bed766_1280.jpg", "author": "cookieone", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/internet-information-service-system-8097838/", "provider": "Pixabay", "width": 6000, "height": 4000}
---

{% raw %}
<div class="story-lead" markdown="1">

一篇题为《TrojanMaxxing》的 arXiv 论文声称，可以用“权重空间编程”（weight-space programming）一次性给视觉语言模型（VLM，能同时处理图像和文本的模型）植入后门：不依赖梯度下降，也不需要在训练数据中投毒，而是直接改动另一模型的权重来达成指定目标。该说法在 Hacker News 上引发 73 条评论的争论，焦点之一是它是否算传统意义上的后门。

论文的测试模型、攻击成功率与具体威胁模型在现有信息中均未给出，因此这仍属论文自述的演示结果，尚未见独立复现。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** arXiv 预印本《TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming》提出一种名为 TrojanMaxxing 的方法，据其摘要与正文，该方法无需梯度下降、也无需再训练，借助“权重空间编程”（WSP，即让前沿大模型直接查看并改写另一模型的权重以达成某个高层目标）向视觉语言模型植入由图像触发的后门；WSP 此前由 Takeiki 等人的工作提出，已被用于提升数学推理、医学问答等基准表现（来源：arXiv 摘要页与 HTML 全文）。
- **尚未证实：** 论文自述的攻击成功率、对真实部署模型和更大模型的可迁移性，均无独立复现或第三方评测支持；该预印本未经同行评审，也未见代码或模型公开。此外，Hacker News 评论者 jameshart 等质疑这算不算传统意义上的“后门”，认为它更像是对本就不可信的模型输入处理能力的操纵——这一分歧尚未有定论。

</div>

## 背景

模型后门通常指在训练数据或权重中植入触发器，使模型只在遇到特定输入时输出攻击者预设的结果。而“权重空间编程”指的是不经过梯度下降、不重新训练或微调，直接改写模型权重来改变其行为：Hugging Face 上一个相关检查点就是这样描述的——无梯度下降、无训练、无微调，只是一次直接的权重编辑；另一个研究项目则把小型“权重空间微型机械”挂到冻结模型的权重上，在算术、GSM8K 等任务上把小模型的准确率提升了两位数。这篇论文正是把这种直接改权重的手段当作攻击面来使用。

## 为什么重要

如果该方法成立，供应链风险的位置会从训练数据和微调流程转移到权重文件本身：即使数据清洗与训练日志都干净，被直接改写的权重也可能带有攻击者指定的行为，因此有评论者主张把来源不明的开源权重当作不可信二进制处理并核验来源。评论者 jameshart 同时提醒，此类手法仍需攻击者能够影响模型输入，实际危害取决于模型被部署在什么环节。

## 延伸阅读

- [[2611.27425] TrojanMaxxing: One-shotting VLM Backdoors with ...](https://arxiv.org/abs/2611.27425)
- [TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...](https://arxiv.org/html/2611.27425v1)
- [TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...](https://www.emergentmind.com/papers/2611.27425)
- [ML-Intern-lab/Qwen3.5-0.8B- weight - space - programming · Hugging...](https://huggingface.co/ML-Intern-lab/Qwen3.5-0.8B-weight-space-programming)
- [Weight - Space Micromachines](https://papail.io/papers/wsm/)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

评论者对“后门”这一说法是否成立存在分歧：jameshart 认为该手法仍需攻击者左右输入，而商品化 VLM 对任意输入的反应本就不该被信任，因此它与传统后门不同；MattPalmer1086 和 tripdout 则更关注权重空间编程本身——一个前沿模型能不经梯度下降直接改动另一模型的权重，并质疑人类是否真的理解这些权重。

</div>

{% endraw %}
