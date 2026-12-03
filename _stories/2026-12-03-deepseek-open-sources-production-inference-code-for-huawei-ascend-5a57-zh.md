---
layout: story
lang: zh
date: 2026-12-03 06:28:33 -0500
issue: "2026-12-03"
story_id: "deepseek-open-sources-production-inference-code-for-huawei-ascend-5a57"
permalink: "/zh/2026/12/03/deepseek-open-sources-production-inference-code-for-huawei-ascend-5a57/"
title: "DeepSeek 开源升腾生产级推理代码，已承接 V4.1 Flash 线上流量"
dek: "12 月 2 日，DeepSeek 宣布开源 DeepInfer 在华为升腾平台上的生产级推理代码，覆盖算子优化、通信与内存管理、任务调度等环节，并称该方案已在生产环境承接 DeepSeek V4.1 Flash 的大规模用户流量。"
description: "12 月 2 日，DeepSeek 宣布开源 DeepInfer 在华为升腾平台上的生产级推理代码，覆盖算子优化、通信与内存管理、任务调度等环节，并称该方案已在生产环境承接 DeepSeek V4.1 Flash 的大规模用户流量。"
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

12 月 2 日，DeepSeek 宣布开源 DeepInfer 在华为升腾平台上的生产级推理代码，覆盖算子优化、通信与内存管理、任务调度等环节，并称该方案已在生产环境承接 DeepSeek V4.1 Flash 的大规模用户流量。DeepSeek 公布的线上数据显示，在指定升腾机型、平均输入约 9.84 万 Token 的条件下，首字响应时间中位数为 277 毫秒，单路输出速度约为每秒 138 个 Token；这些指标只对应其说明的具体运行条件。

需要注意的是，此次开放的是推理框架而非可直接上线的完整服务，开发者要对外提供在线服务仍需自行补齐服务编排等组件，当前版本支持的模型与硬件范围也有限。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 极客公园援引 TechWeb 报道，DeepSeek 开源了 DeepInfer 在华为升腾平台上的生产级推理代码，覆盖算子优化、通信与内存管理、任务调度；公司称该方案已在生产环境承接 DeepSeek V4.1 Flash 的大规模用户流量。腾讯云开发者社区的文章补充了部署细节：支持 DeepSeek-V4.1-Flash，采用 8 卡 Prefill 加 64 卡 Decode 的方案，需要 CANN 9.3 与 aarch64 主机。
- **尚未证实：** 277 毫秒首字响应中位数与约 138 Token/秒单路输出，均为 DeepSeek 自报且限定在「指定升腾机型、平均输入约 9.84 万 Token」条件下，暂无第三方复测。腾讯云开发者社区的文章还称，KV cache、EPD 拆分、DP 负载均衡三个组件并未一并开源，这与「生产级」的完整可用度有关。宣布日期存在分歧：极客公园写 12 月 2 日，凤凰网科技报道为 12 月 1 日。另有 10 月 20 日的技术文章称，DeepInfer 框架本身已于 2026 年 10 月 16 日以 Apache 2.0 许可开源，因此本次更可能是升腾生产代码的新增开源，而非框架首次发布。

</div>

## 背景

升腾是华为自研的 AI 芯片（NPU）系列，其软件生态长期被认为不如英伟达 CUDA 成熟，要让大模型推理在实际业务中稳定运行，需在算子、通信、内存管理和任务调度各层做适配。所谓「生产级推理代码」，指的是这些工程环节的可用实现，并非开箱即用的在线服务：按极客公园转述 TechWeb 的报道，开发者若要向终端用户提供在线服务，仍需自行补齐服务编排等组件，且当前版本支持的模型与硬件范围有限。DeepSeek 披露的首字响应中位数 277 毫秒、单路输出约每秒 138 个 Token，均对应其指定的升腾机型和约 9.84 万 Token 的平均输入条件。

## 为什么重要

对想把模型跑在国产算力上的团队来说，这次开源提供的是可参考的算子、通信和调度实现，而非一个开箱即用的服务；采用前要先评估目标模型与升腾机型是否在支持范围内，并把服务编排、监控等上层组件计入自己的工程成本。

## 后续看点

可以关注 DeepSeek 是否公布扩大支持的模型与升腾机型清单，以及外部团队基于这套代码给出的独立复现数据。

## 延伸阅读

- [DeepSeek开源华为昇腾推理代码：单卡输出138Tokens/s，首字时延277毫...](https://news.qq.com/rain/a/20261201A0EFP300)
- [DeepSeek 开源生产级昇腾推理代码：DeepInfer 是什么、怎么部署、哪些...](https://cloud.tencent.com/developer/article/2799131)
- [DeepInfer 开源：DeepSeek 内部推理框架全解析，支持华为昇腾与英伟达...](https://zhuanlan.zhihu.com/p/2096181123328100026)

{% endraw %}
