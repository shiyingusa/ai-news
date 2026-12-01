---
layout: story
lang: zh
date: 2026-12-01 06:31:43 -0500
issue: "2026-12-01"
story_id: "homomorphic-encryption-demo-runs-llama-3-1-8b-at-1-7-tokens-sec-7b01"
permalink: "/zh/2026/12/01/homomorphic-encryption-demo-runs-llama-3-1-8b-at-1-7-tokens-sec-7b01/"
title: "同态加密运行 Llama 3.1 8B，推理速度 1.7 tokens/s"
dek: "一个项目演示了在完全同态加密（FHE，允许直接对密文做计算）下运行 Llama 3.1 8B 推理，速度约为每秒 1.7 个 token。"
description: "一个项目演示了在完全同态加密（FHE，允许直接对密文做计算）下运行 Llama 3.1 8B 推理，速度约为每秒 1.7 个 token。"
section: "ai-news"
rank: 4
edition: 0
section_rank: 4
score: 7.0
status: "Demonstrated"
source_name: "bel.belfortlabs.com"
source_url: "https://bel.belfortlabs.com/"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50707490"
published_at: "2026-11-30T22:27:19+00:00"
tags: ["homomorphic encryption", "privacy-preserving AI", "Llama 3.1", "LLM inference", "confidential computing"]
topics: ["homomorphic-encryption", "privacy-preserving-ai", "llama-3-1", "llm-inference", "confidential-computing"]
order: "20261201-0-995"
image: "/assets/stories/2026-12-01/homomorphic-encryption-demo-runs-llama-3-1-8b-at-1-7-tokens-sec-7b01-share.jpg"
art: "/assets/stories/2026-12-01/homomorphic-encryption-demo-runs-llama-3-1-8b-at-1-7-tokens-sec-7b01.jpg"
thumb: "/assets/stories/2026-12-01/homomorphic-encryption-demo-runs-llama-3-1-8b-at-1-7-tokens-sec-7b01-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g93b350c06cd8aaa5f832491e12c3232f0148eab755adaeacbbb4feeb62d80702d4648436e9b4e27ef86304d9f0b1dec2f6bc3da5ed4a244aabe746bbeef07e81_1280.jpg", "author": "VISHNU_KV", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/cyber-security-global-network-2296269/", "provider": "Pixabay", "width": 2044, "height": 1150}
---

{% raw %}
<div class="story-lead" markdown="1">

一个项目演示了在完全同态加密（FHE，允许直接对密文做计算）下运行 Llama 3.1 8B 推理，速度约为每秒 1.7 个 token。其目标是在不把明文提示交给服务方的情况下完成生成，但公开信息没有给出所用硬件、精度损失和上下文长度等条件；讨论还指出，服务方仍能获知每条消息的长度。

1.7 tokens/s 明显低于常规推理，评论者更倾向于把它看作隐私优先场景的可行性验证，而非通用部署方案。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 项目官网将 Bel-0 描述为一个“在加密数据上进行计算的聊天助手”研究预览版（research preview），本次展示的是在密文状态下运行 Llama 3.1 8B 推理；Llama 3.1 8B 是 Meta 发布的模型（据项目官网与 Hugging Face 模型页）。
- **尚未证实：** 每秒 1.7 个 token 的速度目前仅来自项目方自己的演示页面，尚无第三方独立复测；也没有公开说明延迟、加密覆盖了哪些计算环节、是否为端到端全程不解密，以及服务是否向公众开放、是否收费。社区评论还指出，服务方仍能获知每条消息的长度，而这一点在项目方的材料中没有得到回应。

</div>

## 背景

同态加密（homomorphic encryption）是一类允许直接在密文上做运算的加密方案：服务提供方全程看不到明文，用户解密后得到的计算结果与在明文上计算一致，代价是运算开销远高于普通计算。Llama 3.1 8B 是 Meta 发布的 80 亿参数开放权重模型，因体积适中常被当作本地部署和隐私场景的基线模型。把这个规模的模型完整推理搬进同态加密流程，主要障碍正是这种开销。

## 为什么重要

对希望提示词和输出对服务器完全不可见的用户来说，这个演示证明 FHE（全同态加密，即在密文上直接做任意计算）已经能跑通 8B 参数模型，但 1.7 token/s 的速度意味着一段几百 token 的回答要等数分钟，短期内只适合离线或低频的敏感查询，而非交互式产品。评论还指出，服务方仍能获知每条消息的长度，因此这不是端到端的元数据保护；如果要求更强的可验证性，开发者需要在 FHE 与倚赖硬件可信执行环境（TEE）加远程认证的机密计算之间权衡——后者更快，但要信任芯片厂商的认证链。现阶段应把它当作可复现的技术演示，而不是可以上线的隐私层。

## 延伸阅读

- [meta- llama (Meta Llama )](https://huggingface.co/meta-llama)
- [Homomorphic Encryption . - GeeksforGeeks](https://www.geeksforgeeks.org/ethical-hacking/homomorphic-encryption/)
- [Bel · Encrypted chat](https://bel.belfortlabs.com/)
- [Llama 3 . 1 8 B Instruct - API Pricing & Benchmarks | OpenRouter](https://openrouter.ai/meta-llama/llama-3.1-8b-instruct)
- [Homomorphic encryption - Wikipedia](https://en.m.wikipedia.org/wiki/Homomorphic_encryption)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

评论者肯定这是同态加密进入 LLM 推理的少见实例，但对 1.7 tokens/s 的性能表示低于预期，并怀疑 FHE 难以扩展到更大的 MoE 模型、可能长期只适合稠密模型；也有人认为，只要服务商提供可靠的远程认证记录（attestation），机密计算就能提供相近的机密性。另有评论指出，服务商仍可获知每条消息的长度，恶意方可能利用长度编码信息，而把所有消息填充到同一长度会带来过高算力开销。

</div>

{% endraw %}
