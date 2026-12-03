---
layout: story
lang: en
date: 2026-12-03 06:27:41 -0500
issue: "2026-12-03"
story_id: "deepseek-open-sources-production-inference-code-for-huawei-ascend-5a57"
permalink: "/2026/12/03/deepseek-open-sources-production-inference-code-for-huawei-ascend-5a57/"
title: "DeepSeek open-sources production inference code for Huawei Ascend"
dek: "DeepSeek announced on December 2 that it has open-sourced its DeepInfer production-grade inference code for Huawei Ascend, covering operator optimization, communication and memory management, and task scheduling."
description: "DeepSeek announced on December 2 that it has open-sourced its DeepInfer production-grade inference code for Huawei Ascend, covering operator optimization, communication and memory management, and task scheduling."
section: "ai-news"
rank: 9
edition: 0
section_rank: 9
score: 7.0
status: "Released"
source_name: "GeekPark (极客公园)"
source_url: "http://www.geekpark.net/news/374816"
via: null
discussion_url: null
published_at: "2026-12-03T00:49:32+00:00"
tags: ["DeepSeek", "Huawei Ascend", "inference infrastructure", "open source", "AI chips"]
topics: ["deepseek", "huawei-ascend", "inference-infrastructure", "open-source", "ai-chips"]
order: "20261203-0-990"
image: "/assets/stories/2026-12-03/deepseek-open-sources-production-inference-code-for-huawei-ascend-5a57-share.jpg"
art: "/assets/stories/2026-12-03/deepseek-open-sources-production-inference-code-for-huawei-ascend-5a57.jpg"
thumb: "/assets/stories/2026-12-03/deepseek-open-sources-production-inference-code-for-huawei-ascend-5a57-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gf582ec64f6d56abeadd635057f0ea192c500c5364797619b1154a07a4b50646665066be5363690bfafff7853eb124fce8408a71d66bd0f49d71adfacc9383acb_1280.jpg", "author": "Fotorech", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/french-fries-potato-fast-food-chips-2640743/", "provider": "Pixabay", "width": 2924, "height": 1853}
---

{% raw %}
<div class="story-lead" markdown="1">

DeepSeek announced on December 2 that it has open-sourced its DeepInfer production-grade inference code for Huawei Ascend, covering operator optimization, communication and memory management, and task scheduling. The company says the stack already handles large-scale live traffic for DeepSeek V4.1 Flash and is intended to help other teams deploy on Chinese AI hardware faster.

On a specified Ascend configuration with average input of about 98,400 tokens, DeepSeek reports a median time to first token of 277 ms and per-stream output of about 138 tokens per second. The release is an inference framework, not a complete service: developers must add service orchestration, and the current version supports only a limited set of models and hardware.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** DeepSeek announced it has open-sourced DeepInfer's production-grade inference code for Huawei Ascend, covering operator optimization, communication and memory management, and task scheduling, and said the stack already carries DeepSeek V4.1 Flash traffic; GeekPark credits TechWeb, and Tencent News carried the same announcement.
- **Not yet confirmed:** the headline numbers — 277 ms median first-token latency and about 138 tokens/s per stream at roughly 98,400-token average input on a specified Ascend model — are DeepSeek's own production figures with no independent benchmark, and the "large-scale live traffic" claim rests on the company alone; sources differ on timing (GeekPark dates the release to December 2, Tencent News to December 1, and a Zhihu post dates the DeepInfer open-sourcing itself to October 16), while deployment specifics such as an 8-card prefill plus 64-card decode layout and CANN 9.3 requirements come from secondary write-ups, and the limits noted (a framework rather than a turnkey service, with narrow model and hardware support) are not spelled out by DeepSeek itself.

</div>

## Background

Serving a large model takes more than loading weights: each operator (the low-level math kernel) has to be tuned for the target chip, and inter-chip communication, memory management and task scheduling all shape latency and throughput. DeepSeek's release covers those layers for Huawei's Ascend accelerators, part of a wider push to run Chinese models on domestic compute; the report says DeepSeek wants to help other teams speed up deployment on domestic hardware. What is open-sourced is an inference framework rather than a finished service — teams still have to add components such as service orchestration themselves, and the current version supports only a limited set of models and hardware.

## Why it matters

Developers targeting Huawei Ascend now have a reference production inference stack to benchmark against, but they still need to add orchestration and verify that their model and hardware are supported before offering an end-user service.

## What to watch

Watch whether independent teams reproduce DeepSeek's 277 ms median first-token latency and ~138 tokens-per-second per-stream output on the specified Ascend configuration, and how quickly the supported model and hardware list expands.

## Further reading

- [DeepSeek开源华为昇腾推理代码：单卡输出138Tokens/s，首字时延277毫...](https://news.qq.com/rain/a/20261201A0EFP300)
- [DeepSeek 开源生产级昇腾推理代码：DeepInfer 是什么、怎么部署、哪些...](https://cloud.tencent.com/developer/article/2799131)
- [DeepInfer 开源：DeepSeek 内部推理框架全解析，支持华为昇腾与英伟达...](https://zhuanlan.zhihu.com/p/2096181123328100026)

{% endraw %}
