---
layout: story
lang: en
date: 2026-12-01 06:30:32 -0500
issue: "2026-12-01"
story_id: "homomorphic-encryption-demo-runs-llama-3-1-8b-at-1-7-tokens-sec-7b01"
permalink: "/2026/12/01/homomorphic-encryption-demo-runs-llama-3-1-8b-at-1-7-tokens-sec-7b01/"
title: "Homomorphic encryption demo runs Llama 3.1 8B at 1.7 tokens/sec"
dek: "A project at bel.belfortlabs.com demonstrates homomorphically encrypted inference for Llama 3.1 8B, reporting 1.7 tokens per second while inputs remain encrypted."
description: "A project at bel.belfortlabs.com demonstrates homomorphically encrypted inference for Llama 3.1 8B, reporting 1.7 tokens per second while inputs remain encrypted."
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

A project at bel.belfortlabs.com demonstrates homomorphically encrypted inference for Llama 3.1 8B, reporting 1.7 tokens per second while inputs remain encrypted. The setup targets privacy-preserving cloud inference: the operator processes prompts without decrypting them, though the result is a technical demonstration rather than an independently benchmarked product release.

No hardware configuration, pricing, or general-availability details were provided, so it should not be treated as a usable service yet.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** The project's own site describes Bel-0 as "a research preview of a chat assistant that computes on encrypted data," and the submission presents it as homomorphic-encrypted inference of Llama 3.1 8B — a research preview, not a generally available service.
- **Not yet confirmed:** The 1.7 tokens-per-second figure rests on the project's own presentation; no independent benchmark, hardware disclosure, cost, accuracy comparison against unencrypted Llama 3.1 8B, or release date is provided, and commenters note that the model provider still learns each message's length.

</div>

## Background

Homomorphic encryption lets a computer perform calculations directly on encrypted data and hand back an encrypted result, without ever decrypting the input; partial schemes support only limited operations such as addition or subtraction, while fully homomorphic encryption (FHE) aims to support arbitrary computation. Normal LLM serving, by contrast, requires the operator's hardware to hold the prompt and weights in the clear, which is why encrypted inference is hard: every matrix multiplication in the network has to be reworked into encrypted arithmetic. Llama 3.1 8B is Meta's open-weights model with roughly 8 billion parameters, small enough by current standards to make such an experiment tractable.

## Why it matters

At 1.7 tokens per second, a 500-token answer takes roughly five minutes of server compute, so fully homomorphic encryption (FHE — cryptography that lets a server compute on data it never decrypts) currently suits short, batch or offline jobs rather than interactive chat. Commenters note the server still sees each message's length, so anyone using this for metadata privacy would also need padding or fixed-length batching, which adds more compute on top. Teams needing real-time confidentiality are pointed toward confidential computing with a verifiable attestation trail, which trades a hardware trust assumption for far lower overhead.

## Further reading

- [Homomorphic Encryption . - GeeksforGeeks](https://www.geeksforgeeks.org/ethical-hacking/homomorphic-encryption/)
- [Bel · Encrypted chat](https://bel.belfortlabs.com/)
- [Homomorphic encryption - Wikipedia](https://en.m.wikipedia.org/wiki/Homomorphic_encryption)

<div class="community" markdown="1">

## Community discussion: opinion, not evidence

Commenters debated the practical threat model and the performance trade-off. One noted that the model provider still learns each message’s length and could potentially exploit that, while another said FHE may remain limited to dense models and compared it with confidential computing that relies on attestation; a separate commenter asked why the overhead is so high given that matrix multiplication is relatively FHE-friendly.

</div>

{% endraw %}
