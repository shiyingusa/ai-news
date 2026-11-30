---
layout: story
lang: zh
date: 2026-11-30 06:27:48 -0500
issue: "2026-11-30"
story_id: "bel-0-tests-fully-homomorphic-encryption-for-private-ai-chat-slowly-3ca8"
permalink: "/zh/2026/11/30/bel-0-tests-fully-homomorphic-encryption-for-private-ai-chat-slowly-3ca8/"
title: "Bel-0：全同态加密 LLM 研究预览，私密但极慢"
dek: "Wired 报道了一个名为 Bel-0 的研究预览，称其为首个采用所谓全同态加密（FHE）的大语言模型，面向需要私密处理的聊天场景：内容在加密状态下被模型处理，服务器无需先看到明文。"
description: "Wired 报道了一个名为 Bel-0 的研究预览，称其为首个采用所谓全同态加密（FHE）的大语言模型，面向需要私密处理的聊天场景：内容在加密状态下被模型处理，服务器无需先看到明文。"
section: "ai-news"
rank: 2
edition: 0
section_rank: 2
score: 7.0
status: "Demonstrated"
source_name: "Wired AI"
source_url: "https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/"
via: null
discussion_url: null
published_at: "2026-11-30T08:00:00+00:00"
tags: ["AI privacy", "fully homomorphic encryption", "LLM", "encrypted AI", "research preview"]
topics: ["ai-privacy", "fully-homomorphic-encryption", "llm", "encrypted-ai", "research-preview"]
order: "20261130-0-997"
image: "/assets/stories/2026-11-30/bel-0-tests-fully-homomorphic-encryption-for-private-ai-chat-slowly-3ca8-share.jpg"
art: "/assets/stories/2026-11-30/bel-0-tests-fully-homomorphic-encryption-for-private-ai-chat-slowly-3ca8.jpg"
thumb: "/assets/stories/2026-11-30/bel-0-tests-fully-homomorphic-encryption-for-private-ai-chat-slowly-3ca8-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g9b3dfd339f96fdf2b3e39c40db2cd7039bd2705ad4420d6dcbb5bd6425ae2211ea3136fa917d1c2d1b5ddf3845d49082c32a9258c0f8de69fba36f8670a68e97_1280.jpg", "author": "geralt", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/security-binary-binary-code-castle-2688911/", "provider": "Pixabay", "width": 6000, "height": 3372}
---

{% raw %}
<div class="story-lead" markdown="1">

Wired 报道了一个名为 Bel-0 的研究预览，称其为首个采用所谓全同态加密（FHE）的大语言模型，面向需要私密处理的聊天场景：内容在加密状态下被模型处理，服务器无需先看到明文。但报道同时指出，Bel-0 目前“极其缓慢”且能力有限，因此它更像一次技术方向验证，而不是可直接投入日常使用的私密聊天产品。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据 WIRED 报道，Bel-0 是采用全同态加密（FHE）进行私密 AI 对话的大语言模型研究预览；该报道称其速度极慢、能力有限。
- **尚未证实：** Bel-0 是否确为“首个”此类模型、其端到端加密能否提供所称的隐私保证，以及实际可用时间与范围，均无独立测试或第三方验证。

</div>

## 背景

全同态加密（Fully Homomorphic Encryption，FHE）指计算机可以直接在密文上做运算、全程不解密数据，理论上让服务器处理用户提示词却“看不见”内容。此前这类方案多停留在密码学实验和简单计算上，很难承载大模型推理；Bel-0 把 Meta 的 Llama 3.1 8B Instruct 放进这一框架：提示词在用户端加密、服务器在密文上计算、答案只有用户能解密。Belfort Labs 自述该预览版首字延迟约 4.8 秒，速度约为同规模未加密模型的七十分之一，运营成本高出六百倍以上。

## 为什么重要

对必须把敏感数据交给云端模型的用户，FHE 的意义在于把信任假设从“相信服务商不会查看或滥用数据”变成“服务商在加密数据上计算”；但 Bel-0 的极慢速度意味着短期只能用于低吞吐、隐私优先级最高的试验，日常聊天和高并发业务仍不现实。

## 后续看点

后续值得关注的是独立团队能否复现 Bel-0 的加密推理，并公布可比的延迟、吞吐和成本数据；这些指标将决定它能否从研究预览走向可用产品。

## 延伸阅读

- [Belfort's Bel-0 runs an LLM on data it cannot read - topfive.ai](https://topfive.ai/2026/11/30/belfort-bel-0-encrypted-llm-fhe-preview/)
- [Belfort Labs Releases Bel-0, an LLM Running Entirely on ...](https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/)
- [Belfort Labs launches Bel-0, a fully homomorphic encrypted ...](https://letsdatascience.com/news/belfort-labs-launches-bel-0-a-fully-homomorphic-encrypted-ch-1c586f61)

{% endraw %}
