---
layout: story
lang: zh
date: 2026-12-02 06:33:23 -0500
issue: "2026-12-02"
story_id: "anthropic-says-its-ai-did-not-break-rsa-2048-but-flags-a-post-quantum-5e53"
permalink: "/zh/2026/12/02/anthropic-says-its-ai-did-not-break-rsa-2048-but-flags-a-post-quantum-5e53/"
title: "Anthropic 研究称 2048 位 RSA 仍安全，后量子加密存缺口，《The Verge》报道"
dek: "The Verge 报道，在传言称 Anthropic 内部 AI 模型已破解 2048 位 RSA 后，Anthropic 发布新研究称，这一支撑互联网平台和金融基础设施的加密标准目前仍然安全。"
description: "The Verge 报道，在传言称 Anthropic 内部 AI 模型已破解 2048 位 RSA 后，Anthropic 发布新研究称，这一支撑互联网平台和金融基础设施的加密标准目前仍然安全。"
section: "ai-news"
rank: 9
edition: 0
section_rank: 9
score: 7.0
status: "Released"
source_name: "The Verge"
source_url: "https://www.theverge.com/ai-artificial-intelligence/1048360/anthropic-seemed-poised-to-end-privacy-then-its-research-dropped"
via: null
discussion_url: null
published_at: "2026-12-01T21:07:43+00:00"
tags: ["Anthropic", "AI security", "cryptography", "post-quantum", "RSA"]
topics: ["anthropic", "ai-security", "cryptography", "post-quantum", "rsa"]
order: "20261202-0-990"
image: "/assets/stories/2026-12-02/anthropic-says-its-ai-did-not-break-rsa-2048-but-flags-a-post-quantum-5e53-share.jpg"
art: "/assets/stories/2026-12-02/anthropic-says-its-ai-did-not-break-rsa-2048-but-flags-a-post-quantum-5e53.jpg"
thumb: "/assets/stories/2026-12-02/anthropic-says-its-ai-did-not-break-rsa-2048-but-flags-a-post-quantum-5e53-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g0e0d2544eb19f37616abd375ebf7c6808e15f700b530c941692fb9fef19aa720a38ebc34410d101f8c9180574f2d9c2feb3cb13000a7679c2b0049985f0a7fc6_1280.jpg", "author": "Pexels", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/code-coding-computer-data-1839406/", "provider": "Pixabay", "width": 3543, "height": 2365}
---

{% raw %}
<div class="story-lead" markdown="1">

The Verge 报道，在传言称 Anthropic 内部 AI 模型已破解 2048 位 RSA 后，Anthropic 发布新研究称，这一支撑互联网平台和金融基础设施的加密标准目前仍然安全。研究还称，其内部 AI 模型发现后量子密码体系存在一个缺口，而科学家此前认为该体系相当稳固。

报道没有给出缺口涉及的具体方案、影响范围或独立验证，因此目前只能确认 Anthropic 的公开说法，不能视为对 RSA 被破解或后量子方案失效的实证。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据 The Verge 报道，Anthropic 称其内部 AI 模型并未破解 2048 位 RSA，该加密标准目前仍然安全；真正被发现的是后量子密码学中的一个缺口。密码学家 Nadim Kobeissi 也表示，他看到的 Anthropic 密码学结果与 RSA 无关。
- **尚未证实：** 该后量子缺口的严重程度、是否可实际利用、具体涉及哪种方案（有报道称与 ML-KEM 有关）以及论文完整细节，目前仅来自 Anthropic 的说法或未经独立验证的报道，The Verge 的摘录也未给出论文全文或独立测试结果；此前“Anthropic 模型已破解 RSA-2048”的说法只是传闻，Musk 称他只是“听说”，未提供证据。

</div>

## 背景

RSA-2048 是一种依赖大整数分解难题的公钥加密标准，广泛用于网站、金融基础设施和加密货币；一旦被攻破，现有互联网通信的机密性将受到严重威胁。此前《The Verge》报道过一份在 AI 圈引发恐慌的神秘网络安全论文，外界一度猜测 Anthropic 的内部模型已破解该标准，Anthropic 的新研究正是对此作出澄清。后量子密码学指为抵御未来量子计算机攻击而设计的加密方案；Anthropic 表示，其模型在这一领域发现了一个此前被认为足够稳固的方案存在缺口。

## 为什么重要

对依赖 2048 位 RSA 的互联网平台和金融基础设施而言，Anthropic 的结论意味着这轮传言暂不构成立即更换该标准的依据；而后量子迁移团队仍缺少缺口细节，无法判断哪些候选方案需要重新评估。

## 后续看点

关注 Anthropic 是否公布研究全文、缺口所涉后量子方案的名称，以及是否有独立密码学团队复现或复核该发现。

## 延伸阅读

- [Musk Confirms He Heard the AI RSA - 2048 Rumor](https://hacked.com/news/musk-ai-rsa-2048-encryption-rumor/)
- [Anthropic 's encryption reveal puts quantum -safe security to test](https://interestingengineering.com/ai-robotics/anthropic-quantum-encryption-discovery)

{% endraw %}
