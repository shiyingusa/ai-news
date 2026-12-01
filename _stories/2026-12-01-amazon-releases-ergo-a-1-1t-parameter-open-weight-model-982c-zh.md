---
layout: story
lang: zh
date: 2026-12-01 18:27:31 -0500
issue: "2026-12-01"
story_id: "amazon-releases-ergo-a-1-1t-parameter-open-weight-model-982c"
permalink: "/zh/2026/12/01/amazon-releases-ergo-a-1-1t-parameter-open-weight-model-982c/"
title: "亚马逊发布首个开放权重模型 Ergo：1.1 万亿参数，每百万 token 1/3 美元"
dek: "亚马逊发布了 Ergo，这是其首个自研开放权重模型：总参数 1.1 万亿的混合专家（MoE）架构，权重已在 Hugging Face 公开，同时在 Amazon Bedrock 上提供服务…"
description: "亚马逊发布了 Ergo，这是其首个自研开放权重模型：总参数 1.1 万亿的混合专家（MoE）架构，权重已在 Hugging Face 公开，同时在 Amazon Bedrock 上提供服务…"
section: "ai-news"
rank: 201
edition: 2
section_rank: 1
score: 8.0
status: "Released"
source_name: "aboutamazon.com"
source_url: "https://www.aboutamazon.com/amazon-ergo"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50718402"
published_at: "2026-12-01T17:52:30+00:00"
tags: ["open-weights", "Amazon", "model release", "licensing", "inference cost"]
topics: ["open-weights", "amazon", "model-release", "licensing", "inference-cost"]
order: "20261201-2-998"
image: "/assets/stories/2026-12-01/amazon-releases-ergo-a-1-1t-parameter-open-weight-model-982c-share.jpg"
art: "/assets/stories/2026-12-01/amazon-releases-ergo-a-1-1t-parameter-open-weight-model-982c.jpg"
thumb: "/assets/stories/2026-12-01/amazon-releases-ergo-a-1-1t-parameter-open-weight-model-982c-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g7770ee393f68792948fef62d05a5636008e86fa5aceb9f3197b4600e4c4cd23ad3f257442e9d98382a24d28d762106af3c4747f94983d01597f5166362ee150b_1280.jpg", "author": "Akela999", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/data-center-engine-room-2476790/", "provider": "Pixabay", "width": 4096, "height": 2160}
---

{% raw %}
<div class="story-lead" markdown="1">

亚马逊发布了 Ergo，这是其首个自研开放权重模型：总参数 1.1 万亿的混合专家（MoE）架构，权重已在 Hugging Face 公开，同时在 Amazon Bedrock 上提供服务，定价为每百万输入 token 1 美元、缓存输入 0.03 美元、输出 3 美元。亚马逊称 Ergo 在 Bedrock 上由 Trainium3 芯片支撑，输出速度超过每秒 400 个 token，是同类模型的两倍以上；在 DeepSWE 和 FrontierSWE v2 编码基准上分别得分 74.2% 和 31.5%，自称在美国开放权重模型中排名第一或第二，但略逊于中国头部开源模型。

许可并非完全开放：年收入超过 2000 万美元的 AI 服务商需与亚马逊另行签约，条款还禁止用其权重绕过模型的安全对齐。上述速度与基准均为亚马逊自己的说法，尚无第三方复测。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 亚马逊官方 Bedrock 模型卡显示，Ergo-1.0 是总参数 1.1 万亿、每个 token 激活 550 亿参数的混合专家（MoE）模型，在 Bedrock 上输出速度超过每秒 400 token，定价为每百万输入 token 1 美元、每百万输出 token 3 美元；The Decoder 报道，其许可证要求年收入超过 2000 万美元的 AI 服务商另行与亚马逊签约。
- **尚未证实：** DeepSWE 74.2%、FrontierSWE v2 31.5% 等基准分数、“美国开源模型第一”以及“比同类模型快一倍以上”的说法均来自亚马逊自述，尚无第三方独立复测；每百万缓存输入 token 0.03 美元的价格和零数据保留条款只见于社区评论的转述，本次核查的资料未提供完整许可与定价文本。

</div>

## 背景

开放权重模型指训练完成后的模型权重可以公开下载、由任何人在自己的服务器上部署，但训练数据和训练代码未必公开，因此它与完全开源的模型并不等同。Ergo 是 AWS 首个自研并公开权重的模型：此前亚马逊主要通过 Bedrock（AWS 的模型托管服务）向企业提供其他厂商的模型，而官方把 Ergo 定位为对标 Kimi K3.1 Pro 等中国头部开放模型的美国选项，卖点之一是企业不必把提示词和数据交给闭源模型厂商。

## 为什么重要

对希望避免把提示词和数据交给专有模型厂商的企业，Ergo 的卖点是 Bedrock 上的零数据保留与零操作员访问（依托 AWS Nitro 系统）；但打算二次开发或再分发的团队要留意两条硬约束——收入超过 2000 万美元需另签协议，许可证明文禁止绕过亚马逊设定的安全措施，这会直接影响合规审查和去审查类微调。

## 后续看点

值得等第三方对 DeepSWE、FrontierSWE v2 分数的独立复测，以及在真实负载下每秒 400 token 的吞吐是否成立。社区还在关注 Ergo 何时接入 OpenCode 等第三方编程工具与推理平台。

## 本事件的相关报道

- 2026-12-01 · Wired AI: [Amazon Says Its Open-Weight Ergo AI Model Is the ‘Most Capable’ to Date](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/)
- 2026-12-01 · TechCrunch AI: [Amazon releases its first open-weight model, Ergo, to protect enterprise ‘exhaust’](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
- 2026-12-01 · aboutamazon.com: [Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo)
- 2026-12-01 · The Decoder: [Amazon pitches open-weight model Ergo against China's top AI, but restricts resellers above $20 million](https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/)

## 延伸阅读

- [Amazon Ergo-1.0 - Amazon Bedrock - docs.aws.amazon.com](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [Amazon pitches open-weight model Ergo against China's top AI ...](https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

有评论者认为这算不上开放权重许可，因为许可证禁止修改权重来关闭模型的拒答机制；另一人则指出其架构相当“普通”（8192 隐藏维度、262k 词表、标准 MoE 与常规注意力），性能大概来自预训练与后训练强化学习。也有人对比价格，称 DeepSeek v4.1 输入 0.14、输出 0.28 美元/百万 token 更便宜，但速度约为其四分之一、能力也更弱。

</div>

{% endraw %}
