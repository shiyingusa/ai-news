---
layout: story
lang: zh
date: 2026-12-03 18:23:29 -0500
issue: "2026-12-03"
story_id: "google-releases-medgemma-2-an-open-health-ai-model-in-26b-and-e4b-30b1"
permalink: "/zh/2026/12/03/google-releases-medgemma-2-an-open-health-ai-model-in-26b-and-e4b-30b1/"
title: "Google 发布 MedGemma 2 开源医疗模型，含 26B MoE 与 E4B 两种规格"
dek: "Google 发布 MedGemma 2，一款面向医疗健康开发者的开放模型，基于 Gemma 4 构建，原生支持医疗工具调用（tool calling）与信息接地（grounding，即让模型输出关联到具体病历等来源依据）。"
description: "Google 发布 MedGemma 2，一款面向医疗健康开发者的开放模型，基于 Gemma 4 构建，原生支持医疗工具调用（tool calling）与信息接地（grounding，即让模型输出关联到具体病历等来源依据）。"
section: "ai-news"
rank: 202
edition: 2
section_rank: 2
score: 8.0
status: "Released"
source_name: "Google"
source_url: "https://blog.google/innovation-and-ai/technology/health/medgemma-2/"
via: "Techmeme"
discussion_url: null
published_at: "2026-12-03T18:45:01+00:00"
tags: ["MedGemma 2", "Google", "open models", "health AI", "Gemma 4"]
topics: ["medgemma-2", "google", "open-models", "health-ai", "gemma-4"]
order: "20261203-2-997"
image: "/assets/stories/2026-12-03/google-releases-medgemma-2-an-open-health-ai-model-in-26b-and-e4b-30b1-share.jpg"
art: "/assets/stories/2026-12-03/google-releases-medgemma-2-an-open-health-ai-model-in-26b-and-e4b-30b1.jpg"
thumb: "/assets/stories/2026-12-03/google-releases-medgemma-2-an-open-health-ai-model-in-26b-and-e4b-30b1-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gcbf9a31a8706cb9eefc23a01180d73e02558812de4b16da5598344b255fddb8e45858a0fdc823f5a14e1b566c9fa609e83d178964042c81e36951746b423e6d0_1280.jpg", "author": "Alexandra_Koch", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/computer-artificial-intelligence-ai-7718768/", "provider": "Pixabay", "width": 4547, "height": 2782}
---

{% raw %}
<div class="story-lead" markdown="1">

Google 发布 MedGemma 2，一款面向医疗健康开发者的开放模型，基于 Gemma 4 构建，原生支持医疗工具调用（tool calling）与信息接地（grounding，即让模型输出关联到具体病历等来源依据）。模型提供两种规格：26B 的 MoE（混合专家）版本每次查询激活约 40 亿参数，以及轻量的 E4B 版本。

据 The Decoder 报道，E4B 可完全离线在手机上运行，26B 版本也可在本地计算机上跑。Google 表示开发者可用它构建临床工具，让医生查询患者病史等；The Decoder 同时指出，两者在基准测试上均不及 Claude Opus 5、GPT-5.6 Sol 等较早的前沿模型，但优势在于可本地部署。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** Google 官方博客宣布发布 MedGemma 2，基于 Gemma 4，具备原生医疗工具调用与接地能力，提供 26B MoE 和 E4B 两种规格，面向开发者构建临床查询类工具。
- **尚未证实：** The Decoder 称两款模型在基准测试上落后于 Claude Opus 5 和 GPT-5.6 Sol，但未给出具体基准名称与分数；模型权重下载地址、许可证条款、是否收费及向公众开放的时间表，现有报道均未说明；E4B 在手机上完全离线运行的效果也尚无独立测试。

</div>

## 背景

MoE（混合专家）是一种稀疏架构：模型整体规模较大，但每次查询只激活其中一部分参数。据 The Decoder 报道，MedGemma 2 的 26B 版本每次查询激活 40 亿参数，较小的 E4B 版本则可完全离线运行在手机上。医疗场景中的 grounding（依据溯源）指模型输出要能对应到病历等原始资料，tool calling（工具调用）指模型可直接调用外部接口取数或计算，而不只是凭参数生成文本。Gemma 4 此前已被第三方用作开放模型底座：AI Daily Radar 11 月 24 日的日报曾报道，AWS 以 Gemma 4 为基础发布 Apache 2.0 许可的 Strands Decider v2 系列；MedGemma 2 则是 Google 自己在同一底座上推出的医疗专用版本。

## 为什么重要

对需要在院内或设备端处理病历数据的开发者来说，E4B 可离线在手机上运行意味着推理不必把患者数据上传云端，26B MoE 版本则能以较低的单次激活参数在本地机器上提供更强能力。但报道明确指出其基准表现不及前沿通用模型，因此将其用于真实临床问答前仍需在本地数据上做验证，并先确认 Gemma 4 工具链与许可证是否匹配现有部署。

## 本事件的相关报道

- 2026-12-03 · Google Research: [Introducing MedGemma 2: Our most capable open model for health AI developers](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)
- 2026-12-03 · Google: [Google releases MedGemma 2, an open model for health AI developers, built on Gemma 4 with native medical tool calling and grounding, in 26B MoE and E4B sizes (Google)](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)
- 2026-12-03 · The Decoder: [Google releases MedGemma 2 as an open healthcare AI that runs offline on phones and local computers](https://the-decoder.com/google-releases-medgemma-2-as-an-open-healthcare-ai-that-runs-offline-on-phones-and-local-computers/)

## 延伸阅读

- [2026-11-24 — AWS launches five open Strands Decider v2 models, The New Stack reports](https://www.techmeme.com/261123/p55#a261123p55)

{% endraw %}
