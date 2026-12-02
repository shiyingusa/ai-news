---
layout: story
lang: zh
date: 2026-12-02 06:33:23 -0500
issue: "2026-12-02"
story_id: "mistral-releases-mistral-multimodal-embed-its-first-open-multimodal-747a"
permalink: "/zh/2026/12/02/mistral-releases-mistral-multimodal-embed-its-first-open-multimodal-747a/"
title: "Mistral 发布首个开源多模态嵌入模型 Mistral Multimodal Embed"
dek: "Mistral AI 发布 Mistral Multimodal Embed（内部代号 Clipstral），这是该公司首个开源多模态嵌入模型，可把图像、视频和文本映射到同一个向量空间，用于检索与向量搜索。"
description: "Mistral AI 发布 Mistral Multimodal Embed（内部代号 Clipstral），这是该公司首个开源多模态嵌入模型，可把图像、视频和文本映射到同一个向量空间，用于检索与向量搜索。"
section: "ai-news"
rank: 7
edition: 0
section_rank: 7
score: 7.0
status: "Released"
source_name: "The Decoder"
source_url: "https://the-decoder.com/mistral-releases-its-first-open-multimodal-embedding-model-and-it-rivals-systems-six-times-its-size/"
via: null
discussion_url: null
published_at: "2026-12-01T21:12:55+00:00"
tags: ["Mistral AI", "multimodal embeddings", "open-source AI", "vector search", "model release"]
topics: ["mistral-ai", "multimodal-embeddings", "open-source-ai", "vector-search", "model-release"]
order: "20261202-0-992"
image: "/assets/stories/2026-12-02/mistral-releases-mistral-multimodal-embed-its-first-open-multimodal-747a-share.jpg"
art: "/assets/stories/2026-12-02/mistral-releases-mistral-multimodal-embed-its-first-open-multimodal-747a.jpg"
thumb: "/assets/stories/2026-12-02/mistral-releases-mistral-multimodal-embed-its-first-open-multimodal-747a-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g7c386a35d031a69d7e432b0899675d8cce27e5f71275a3e7a11ef18d5b05a3c53452a084d276eab720caea96b1a0313d69ac0b4e85bdd37ca8ce89980d2c1c1e_1280.jpg", "author": "ColossusCloud", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/server-cloud-development-business-1235959/", "provider": "Pixabay", "width": 1980, "height": 1320}
---

{% raw %}
<div class="story-lead" markdown="1">

Mistral AI 发布 Mistral Multimodal Embed（内部代号 Clipstral），这是该公司首个开源多模态嵌入模型，可把图像、视频和文本映射到同一个向量空间，用于检索与向量搜索。据 The Decoder 报道，Mistral 声称该模型能与体积约为其六倍的系统竞争，但报道未披露参数量、向量维度、许可证条款或任何基准测试分数，也没有第三方独立评测。

因此“六倍于己”的比较目前只是厂商说法，尚无公开数据佐证。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** Mistral 官方公告称，该模型以开放权重（open-weight）形式发布，内部代号 Clipstral，可把图像、视频和多语言文本编码进同一个共享嵌入空间；The Decoder 称这是 Mistral 首个开放的多模态嵌入模型。
- **尚未证实：** “性能可媲美体积为其六倍的系统”这一说法目前仅出自 Mistral 自身的宣传，报道未列出参数量、基准测试数值或任何独立评测；模型的许可证条款、发布时间表与调用价格在现有信息中也未说明。

</div>

## 背景

嵌入模型（embedding model）把文本、图片等内容转换成数值向量，向量之间的距离代表语义相似度，因此常用于语义搜索、推荐和检索增强生成。多模态嵌入的关键在于让图像、视频和文本落入同一个向量空间，这样用一句文字就能直接检索画面。Mistral 的 Clipstral 采用双编码器结构，把三种模态映射到共享的 1,024 维空间，参数量为 1.24B，并以开放权重形式发布。

## 为什么重要

对做多模态检索的团队来说，这多了一个开源的嵌入选项：图像、视频和文本可以共用一套向量索引，不必为每种模态各接一个模型。但在许可证条款、向量维度和独立基准结果公布之前，开发者不宜直接把它替换进现有生产管线，因为嵌入模型的维度或归一化方式一旦改变，已有索引就需要整体重建。

## 后续看点

值得关注的是官方模型卡是否补齐参数规模、向量维度与许可证信息，以及该模型在 MTEB 等多模态检索基准上是否出现第三方独立评测结果。

## 延伸阅读

- [Mistral Multimodal Embed, aka Clipstral | Mistral](https://mistral.ai/news/mistral-multimodal-embed/)
- [mistralai/Mistral-Multimodal-Embed-1B · Hugging Face](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)
- [Clipstral | Mistral documentation](https://docs.mistral.ai/models/mistral-multimodal-embed)
- [Mistral Multimodal Embed , aka Clipstral | Mistral](https://mistral.ai/news/mistral-multimodal-embed/)

{% endraw %}
