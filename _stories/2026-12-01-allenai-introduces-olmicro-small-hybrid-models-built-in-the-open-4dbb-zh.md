---
layout: story
lang: zh
date: 2026-12-01 06:31:43 -0500
issue: "2026-12-01"
story_id: "allenai-introduces-olmicro-small-hybrid-models-built-in-the-open-4dbb"
permalink: "/zh/2026/12/01/allenai-introduces-olmicro-small-hybrid-models-built-in-the-open-4dbb/"
title: "AllenAI 发布 Olmicro：公开构建的小型高效混合模型"
dek: "AllenAI 在 Hugging Face 博客发文，公布名为 Olmicro 的模型系列，将其定位为体积小、效率高、并且“公开构建”（built in the open，指训练过程与中间产物对外公开）的混合模型。"
description: "AllenAI 在 Hugging Face 博客发文，公布名为 Olmicro 的模型系列，将其定位为体积小、效率高、并且“公开构建”（built in the open，指训练过程与中间产物对外公开）的混合模型。"
section: "ai-news"
rank: 9
edition: 0
section_rank: 9
score: 7.0
status: "Announced"
source_name: "Hugging Face Blog"
source_url: "https://huggingface.co/blog/allenai/olmicro"
via: null
discussion_url: null
published_at: "2026-11-30T16:17:39+00:00"
tags: ["open-source AI", "small language models", "hybrid models", "AllenAI", "model release"]
topics: ["open-source-ai", "small-language-models", "hybrid-models", "allenai", "model-release"]
order: "20261201-0-990"
image: "/assets/stories/2026-12-01/allenai-introduces-olmicro-small-hybrid-models-built-in-the-open-4dbb-share.jpg"
art: "/assets/stories/2026-12-01/allenai-introduces-olmicro-small-hybrid-models-built-in-the-open-4dbb.jpg"
thumb: "/assets/stories/2026-12-01/allenai-introduces-olmicro-small-hybrid-models-built-in-the-open-4dbb-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g5c22161f03bceb90cff88139736bdf1736bb40ed2adbb2b189669fca5266480d410c43aa58eb79bbc3ac15d9a7e3f5dccd4ed286deec23a292c916cb9b7f40e0_1280.jpg", "author": "bsdrouin", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/network-server-system-2402637/", "provider": "Pixabay", "width": 1920, "height": 1080}
---

{% raw %}
<div class="story-lead" markdown="1">

AllenAI 在 Hugging Face 博客发文，公布名为 Olmicro 的模型系列，将其定位为体积小、效率高、并且“公开构建”（built in the open，指训练过程与中间产物对外公开）的混合模型。截至这篇公告，可获得的公开信息未给出参数规模、基准测试成绩、许可证条款或权重获取方式，因此 Olmicro 的实际能力和可用范围目前无法判断。

这里的“混合模型”通常指在同一架构中组合注意力机制与其他序列模块（如状态空间模型），但公告摘要未说明 Olmicro 具体采用哪种混合方式。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** AllenAI 通过 Hugging Face 博客发布题为《Introducing Olmicro: Small, efficient hybrid models built in the open》的文章，宣布推出 Olmicro 系列，并将其描述为小型、高效、公开构建的混合模型。
- **尚未证实：** 模型的参数规模、基准成绩、“公开构建”具体公开到什么程度（数据、代码还是训练日志）、许可证条款以及权重是否已可下载，这篇公告均未说明；目前也没有可核查的第三方评测结果。

</div>

## 背景

Ai2（艾伦人工智能研究所）是微软联合创始人保罗·艾伦于 2014 年创立的非营利研究机构，自称以高影响力研究和工程推进人工智能关键问题，其模型与数据集通常通过 Hugging Face 公开发布。名称中的“hybrid”（混合架构）在当前小模型语境中一般指把常规注意力层与更省算力的线性或状态空间层搭配使用，以在有限参数下降低推理成本；Olmicro 具体采用哪类混合结构，需要查看 Ai2 的博客正文才能确认。

## 延伸阅读

- [AllenAI](https://allenai.org/)
- [About us | Ai2 - AllenAI](https://allenai.org/about)

{% endraw %}
