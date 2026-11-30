---
layout: story
lang: en
date: 2026-11-30 06:26:02 -0500
issue: "2026-11-30"
story_id: "bel-0-tests-fully-homomorphic-encryption-for-private-ai-chat-slowly-3ca8"
permalink: "/2026/11/30/bel-0-tests-fully-homomorphic-encryption-for-private-ai-chat-slowly-3ca8/"
title: "Bel-0 Tests Fully Homomorphic Encryption for Private AI Chat, Slowly"
dek: "Bel-0 is a research preview of a large language model that uses fully homomorphic encryption (FHE) — a technique that lets a server compute on encrypted data without decrypting it — to keep AI chat private, WIRED reported."
description: "Bel-0 is a research preview of a large language model that uses fully homomorphic encryption (FHE) — a technique that lets a server compute on encrypted data without decrypting it — to keep AI chat private, WIRED reported."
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

Bel-0 is a research preview of a large language model that uses fully homomorphic encryption (FHE) — a technique that lets a server compute on encrypted data without decrypting it — to keep AI chat private, WIRED reported. WIRED describes it as the first LLM to offer this kind of encrypted chat, but also as “comically slow” with limited capabilities.

Those constraints make it a demonstration of a privacy approach rather than a usable replacement for mainstream chatbots.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Wired reports that Bel-0 is a research preview of a large language model that performs its computations under fully homomorphic encryption, a technique that lets a model process data while it remains encrypted (as described in the FHE explainer at tool-2-2); the same report states that the system is very slow and has limited capabilities today.
- **Not yet confirmed:** The report gives no latency, throughput, model-size or cost figures, no public availability date, and no independent benchmark; the claim that Bel-0 is the first LLM of its kind rests on its developers' description, and it is not established that this setup delivers the same guarantees as the “end-to-end encrypted” messaging apps the phrase usually evokes.

</div>

## Background

Fully homomorphic encryption (FHE) lets a server compute on data while it remains encrypted, so the operator never sees the plaintext. Belfort Labs' research preview Bel-0 applies that approach to Meta's Llama 3.1 8B Instruct: according to the company, the prompt is encrypted on the user's device, processed as ciphertext on the server, and only the user can decrypt the answer. The preview launched on November 30, 2026, and Belfort reports 4.8 seconds to the first token and operation roughly 70 times slower than an unencrypted equivalent.

## Why it matters

For privacy-sensitive users, Bel-0 points to a setup where the server can process prompts without seeing them in plaintext, but WIRED’s description of very slow performance and limited capabilities means it cannot support everyday chat or production workloads yet. Organizations should treat FHE-based AI chat as experimental.

## Further reading

- [Belfort's Bel-0 runs an LLM on data it cannot read - topfive.ai](https://topfive.ai/2026/11/30/belfort-bel-0-encrypted-llm-fhe-preview/)
- [Belfort Labs Releases Bel-0, an LLM Running Entirely on ...](https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/)
- [Belfort Labs launches Bel-0, a fully homomorphic encrypted ...](https://letsdatascience.com/news/belfort-labs-launches-bel-0-a-fully-homomorphic-encrypted-ch-1c586f61)
- [DESILO's THOR Selected as Reference Implementation for Encrypted ...](https://aijourn.com/desilos-thor-selected-as-reference-implementation-for-encrypted-ai-in-global-fhe-benchmarking-suite/)

{% endraw %}
