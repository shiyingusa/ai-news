---
layout: story
lang: zh
date: 2026-12-03 18:23:29 -0500
issue: "2026-12-03"
story_id: "openeurollm-releases-prelude-9b-with-training-data-and-code-under-2701"
permalink: "/zh/2026/12/03/openeurollm-releases-prelude-9b-with-training-data-and-code-under-2701/"
title: "OpenEuroLLM 发布 Prelude 9B：训练数据、代码与检查点全部开源"
dek: "OpenEuroLLM 发布了 Prelude 9B，一个参数规模 90 亿的欧洲大语言模型；它以 Apache 2.0 许可开放的不只是权重…"
description: "OpenEuroLLM 发布了 Prelude 9B，一个参数规模 90 亿的欧洲大语言模型；它以 Apache 2.0 许可开放的不只是权重…"
section: "ai-news"
rank: 203
edition: 2
section_rank: 3
score: 7.0
status: "Released"
source_name: "openeurollm.eu"
source_url: "https://openeurollm.eu/blog/prelude-announcement"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50749376"
published_at: "2026-12-03T17:32:51+00:00"
tags: ["open-source LLM", "model release", "European AI", "training transparency", "Apache 2.0"]
topics: ["open-source-llm", "model-release", "european-ai", "training-transparency", "apache-2-0"]
order: "20261203-2-996"
image: "/assets/stories/2026-12-03/openeurollm-releases-prelude-9b-with-training-data-and-code-under-2701-share.jpg"
art: "/assets/stories/2026-12-03/openeurollm-releases-prelude-9b-with-training-data-and-code-under-2701.jpg"
thumb: "/assets/stories/2026-12-03/openeurollm-releases-prelude-9b-with-training-data-and-code-under-2701-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g244c78b5f9f0965d7aa70a8828aaba26b1c621eff5883792c9eb251252d45f708752cc88ca1b606863576a61e02425f5fd562f1d59043b09cdab8846f239e64a_1280.jpg", "author": "Tho-Ge", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/server-technology-computer-7014547/", "provider": "Pixabay", "width": 6000, "height": 4000}
---

{% raw %}
<div class="story-lead" markdown="1">

OpenEuroLLM 发布了 Prelude 9B，一个参数规模 90 亿的欧洲大语言模型；它以 Apache 2.0 许可开放的不只是权重，还包括基础模型、预训练退火阶段前后及中间的检查点、训练数据、训练配置与代码、W&B 训练日志和评测结果。指令微调（instruct）版本尚未发布，公告中标注为待定。

这意味着开发者可以复现训练过程并审计数据来源，而不仅是下载一个推理模型。社区评论提到，规模更大的 32B 模型训练已在公开进度页面上可追踪。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据 OpenEuroLLM 的发布说明，Prelude 9B 以 Apache 2.0 许可发布，包含基础模型、退火前后与中间检查点、训练数据与配置、训练代码、W&B 训练日志及评测结果。
- **尚未证实：** 模型的基准表现尚无独立第三方评测，评论者亦称尚未上手测试；指令微调版本仍在制作中；32B 模型目前只有公开的训练进度页面，没有公布发布时间或规格。

</div>

## 背景

OpenEuroLLM 的 Prelude 9B 定位为实验性的 9B 多语言稠密基础模型（base model），并非已完成的指令微调成品；按该项目的模型页面，它连同中间检查点与训练资源一并公开，权重放在 Hugging Face 的 openeurollm/prelude 与 prelude-base 仓库。项目另设有一个进度追踪页面，用于展示 OpenEuroLLM 各条训练任务的实时状态，因此后续模型（社区评论提到下一步是 32B）的训练过程据称可被外部持续观察。

## 为什么重要

对需要审计或复现训练过程的开发者与研究者，这套发布提供了数据、代码和训练日志，而不只是权重，Apache 2.0 许可也允许修改与商用。但当前可用的只有基础模型，要用于对话产品仍需自行微调，需等待指令版本的检查点。

## 后续看点

可关注 OpenEuroLLM 在 Hugging Face 上的训练进度页面，看 32B 模型训练如何推进；同时留意指令微调检查点何时并入发布。

## 延伸阅读

- [Prelude 9B | OpenEuroLLM](https://www.openeurollm.eu/prelude)
- [openeurollm/prelude · Hugging Face](https://huggingface.co/openeurollm/prelude)
- [openeurollm/prelude-base · Hugging Face](https://huggingface.co/openeurollm/prelude-base)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

Hacker News 评论普遍肯定这是“真正的开源”：训练与数据准备代码以 Apache 许可开放，训练过程可公开观察。一位评论者表示还没时间实测模型；另一位则质疑这类项目的实际影响往往有限，并怀疑其动机包含获取欧盟资金。

</div>

{% endraw %}
