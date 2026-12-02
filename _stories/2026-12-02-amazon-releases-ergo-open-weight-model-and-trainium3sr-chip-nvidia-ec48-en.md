---
layout: story
lang: en
date: 2026-12-02 06:31:42 -0500
issue: "2026-12-02"
story_id: "amazon-releases-ergo-open-weight-model-and-trainium3sr-chip-nvidia-ec48"
permalink: "/2026/12/02/amazon-releases-ergo-open-weight-model-and-trainium3sr-chip-nvidia-ec48/"
title: "Amazon releases Ergo open-weight model and Trainium3SR chip; NVIDIA-SpaceX orbital computing plan"
dek: "Amazon released Ergo, an open-weight AI model for agentic coding and professional office work, with weights free to download, modify and commercialize via Hugging Face."
description: "Amazon released Ergo, an open-weight AI model for agentic coding and professional office work, with weights free to download, modify and commercialize via Hugging Face."
section: "ai-news"
rank: 11
edition: 0
section_rank: 11
score: 7.0
status: "Released"
source_name: "GeekPark (极客公园)"
source_url: "http://www.geekpark.net/news/374758"
via: null
discussion_url: null
published_at: "2026-12-02T00:26:51+00:00"
tags: ["NVIDIA", "Amazon", "open-weight models", "AI infrastructure", "space computing"]
topics: ["nvidia", "amazon", "open-weight-models", "ai-infrastructure", "space-computing"]
order: "20261202-0-988"
image: "/assets/stories/2026-12-02/amazon-releases-ergo-open-weight-model-and-trainium3sr-chip-nvidia-ec48-share.jpg"
art: "/assets/stories/2026-12-02/amazon-releases-ergo-open-weight-model-and-trainium3sr-chip-nvidia-ec48.jpg"
thumb: "/assets/stories/2026-12-02/amazon-releases-ergo-open-weight-model-and-trainium3sr-chip-nvidia-ec48-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g7abfed50ca1078fe4aa5f3d90a268e6d1a3c58547ff3bc22690e61fff4316e5a8a2497f3dfa9374fbb6c85784de8e1e8a34aeab3637100a213812cb2db32bb18_1280.jpg", "author": "blickpixel", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/switch-it-server-server-cabinet-838385/", "provider": "Pixabay", "width": 2400, "height": 1735}
---

{% raw %}
<div class="story-lead" markdown="1">

Amazon released Ergo, an open-weight AI model for agentic coding and professional office work, with weights free to download, modify and commercialize via Hugging Face. Amazon says it runs on its Trainium3 processor at more than 400 tokens per second, and up to 2,200 tokens per second with the new Trainium3SR inference chip; on Bedrock it costs $1 per million input tokens and $3 per million output tokens.

NVIDIA and SpaceX announced a plan to build Kyber Galaxy, an orbital computing platform based on Vera Rubin NVL72 with Rubin GPUs and 36 Vera CPUs linked by NVLink, to launch in 2027 and run on solar power inside SpaceX satellites.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** NVIDIA's own newsroom says it unveiled Kyber Galaxy, a space-qualified Vera Rubin NVL72 developed with SpaceX that delivers the same compute density as the terrestrial system in roughly one-third the space (tool-1-1, tool-1-3). Amazon's own announcement says the open-weights Ergo model runs at over 400 output tokens per second on Bedrock served on Trainium 3, priced at $1 per million input tokens and $3 per million output tokens (tool-2-3).
- **Not yet confirmed:** The 2027 launch date, the 36 Vera CPU count, and the 2,200 tokens-per-second figure for the "Trainium3SR" configuration appear only in the digest's citations of IT之家 and 财联社, with no first-party document or independent test behind them; Ergo's speed and coding-benchmark standing rest on AWS's own numbers, with no outside benchmark yet.

</div>

## Background

AI Daily Radar's November 29 digest reported that the FCC had approved SpaceX's "Starmind" orbital data-center constellation — up to 1 million compute modules, with the first data-center satellite due by 2033 — while noting that no compute hardware was in orbit yet. Two days earlier, AI Daily Radar's December 1 digest reported that Nvidia had used its Washington GTC event to announce space-grade data-center computers, without specifying models, power or ship dates. Kyber Galaxy is the first concrete joint system named under those two threads, with a 2027 launch target.

## Why it matters

For developers, Ergo's free weights allow self-hosting, fine-tuning and commercial use without an API-only vendor lock-in, while Bedrock offers a managed option at $1 per million input tokens and $3 per million output tokens; the trade-off is that Amazon's 400/2,200 tokens-per-second figures are vendor claims on its own Trainium3 stack and still need independent testing.

## What to watch

Independent benchmarks of Ergo's quality and throughput on Trainium3 are the next checkable test, followed by NVIDIA and SpaceX's 2027 launch target for Kyber Galaxy.

## Further reading

- [Nvidia NewsroomNVIDIA Launches Vera Rubin NVL72 Space ...](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)
- [Nvidia Debuts Computing Platform for Space, Working With SpaceX](https://www.satellitetoday.com/technology/2026/12/01/nvidia-debuts-computing-platform-for-space-working-with-spacex/)
- [Introducing Amazon Ergo : A fast, cost-effective open - weights model](https://www.aboutamazon.com/amazon-ergo)
- [2026-11-29 — FCC 批准 SpaceX 百万颗卫星轨道数据中心计划](https://www.tomshardware.com/tech-industry/space/fcc-approves-elon-musks-1-million-satellite-starmind-orbital-data-center-plan-first-747-sized-compute-unit-due-by-2033-despite-kessler-syndrome-fears)
- [2026-12-01 — 英伟达在华盛顿 GTC 发布太空级 AI 服务器，并与富士康达成休斯敦代工协议](https://www.techmeme.com/261201/p9#a261201p9)

{% endraw %}
