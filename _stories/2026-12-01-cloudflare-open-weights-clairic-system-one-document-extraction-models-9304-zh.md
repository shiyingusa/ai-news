---
layout: story
lang: zh
date: 2026-12-01 06:31:43 -0500
issue: "2026-12-01"
story_id: "cloudflare-open-weights-clairic-system-one-document-extraction-models-9304"
permalink: "/zh/2026/12/01/cloudflare-open-weights-clairic-system-one-document-extraction-models-9304/"
title: "Cloudflare 将 Clairic System One 文档抽取模型开放权重"
dek: "Cloudflare 已将 Clairic System One 系列文档抽取模型以开放权重（open-weight，即权重可下载、可自行部署，但不等于完全开源）形式发布…"
description: "Cloudflare 已将 Clairic System One 系列文档抽取模型以开放权重（open-weight，即权重可下载、可自行部署，但不等于完全开源）形式发布…"
section: "ai-news"
rank: 3
edition: 0
section_rank: 3
score: 7.0
status: "Released"
source_name: "blog.cloudflare.com"
source_url: "https://blog.cloudflare.com/open-clairic/"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50710269"
published_at: "2026-12-01T03:08:58+00:00"
tags: ["open-weight models", "document extraction", "OCR", "Cloudflare", "AI tooling"]
topics: ["open-weight-models", "document-extraction", "ocr", "cloudflare", "ai-tooling"]
order: "20261201-0-996"
image: "/assets/stories/2026-12-01/cloudflare-open-weights-clairic-system-one-document-extraction-models-9304-share.jpg"
art: "/assets/stories/2026-12-01/cloudflare-open-weights-clairic-system-one-document-extraction-models-9304.jpg"
thumb: "/assets/stories/2026-12-01/cloudflare-open-weights-clairic-system-one-document-extraction-models-9304-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gdeae061af6b96cd59731d66fbf3cc0d08bd761fdc87c159b4f3fb4adfbe8e928862c2bb6f14e75fe62fbfd5a38035f60857db50ed5be41360ee96429c61c71e4_1280.jpg", "author": "stevepb", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/printer-desk-office-fax-scanner-790396/", "provider": "Pixabay", "width": 5472, "height": 3648}
---

{% raw %}
<div class="story-lead" markdown="1">

Cloudflare 已将 Clairic System One 系列文档抽取模型以开放权重（open-weight，即权重可下载、可自行部署，但不等于完全开源）形式发布，开发者因此可以把这套用于 OCR 和结构化字段抽取的模型跑在自己的环境里，而不必只依赖托管接口。该系列面向收据、表单一类文档的字段抽取场景。

目前公开信息基本停留在「已开放权重」这一层：许可条款、参数规模、权重下载地址，以及 Cloudflare 博客中给出的准确率与价格基准，都还没有独立复现。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据 Cloudflare 官方博客，Clairic System One 文档抽取模型以开放权重形式发布。
- **尚未证实：** 模型的准确率、flash 与 full 等档位的定价、许可条款和权重获取方式，均来自 Cloudflare 自身的公告与基准，尚无第三方测试；评论者按公告换算出的「一张收据约 0.00049 美元」「比 Mistral OCR 4.1 每 1000 页 4 美元便宜约 8 倍」属于个人解读，未经核实。

</div>

## 背景

Clairic 是 Cloudflare 在开发者平台 Workers AI 上推出的首个 System One 提取模型，2026 年 10 月 19 日以预览形式上线，当时官方表示开放权重仍在计划中。它的用途是从文本或最多 4 张图片中抽取结构化字段，而不是生成自由文本。此次开放权重发布让 Clairic 结束预览，并同时加入 Clairic-flash。

## 为什么重要

对正在搭 OCR 与文档抽取流水线的团队，这意味着多了一个可自行部署的候选模型，可以绕开按页计费的托管调用；但换栈之前应先验证两件事：它对不定长对象列表（例如一张收据里的所有商品条目）是否支持，以及不同档位模型相对现有方案的实际单价。

## 后续看点

接下来值得看的是独立基准能否复现 Cloudflare 公布的准确率数字，以及 Clairic 是否会补上对不定长列表抽取的支持。

## 延伸阅读

- [Cloudflare Clairic API Pricing & Benchmarks | LMSpeed](https://lmspeed.net/model/clairic)
- [An updated Clairic and Clairic -flash are now open - weight , from the...](https://blog.cloudflare.com/open-clairic/)
- [Cloudflare : Clairic - API Pricing & Capabilities](https://opper.ai/cloudflare/clairic)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

有开发者（msp26）指出自己的抽取任务几乎都是不定数量的对象列表，而 Clairic 的收据示例看不出支持这种输出。nchmy 称早期预览版明显弱于其对标产品 Scaledown，重跑后两者已接近、错误都很少，但 flash 与 full 档位分别贵 2 倍和 5 倍；kingcauchy 则希望看到以 MoE Qwen 或更小的 Qwen 作骨干的版本，以便本地运行。

</div>

{% endraw %}
