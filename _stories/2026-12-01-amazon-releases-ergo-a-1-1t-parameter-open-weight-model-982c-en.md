---
layout: story
lang: en
date: 2026-12-01 18:26:26 -0500
issue: "2026-12-01"
story_id: "amazon-releases-ergo-a-1-1t-parameter-open-weight-model-982c"
permalink: "/2026/12/01/amazon-releases-ergo-a-1-1t-parameter-open-weight-model-982c/"
title: "Amazon releases Ergo, a 1.1T-parameter open-weight model"
dek: "Amazon released Ergo, its first internally developed open-weight model: a 1.1-trillion-parameter mixture-of-experts (MoE) system that routes each token through only a subset of its parameters."
description: "Amazon released Ergo, its first internally developed open-weight model: a 1.1-trillion-parameter mixture-of-experts (MoE) system that routes each token through only a subset of its parameters."
section: "ai-news"
rank: 201
edition: 2
section_rank: 1
score: 8.0
status: "Released"
source_name: "aboutamazon.com"
source_url: "https://www.aboutamazon.com/amazon-ergo"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50718402"
published_at: "2026-12-01T17:52:30+00:00"
tags: ["open-weights", "Amazon", "model release", "licensing", "inference cost"]
topics: ["open-weights", "amazon", "model-release", "licensing", "inference-cost"]
order: "20261201-2-998"
image: "/assets/stories/2026-12-01/amazon-releases-ergo-a-1-1t-parameter-open-weight-model-982c-share.jpg"
art: "/assets/stories/2026-12-01/amazon-releases-ergo-a-1-1t-parameter-open-weight-model-982c.jpg"
thumb: "/assets/stories/2026-12-01/amazon-releases-ergo-a-1-1t-parameter-open-weight-model-982c-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g7770ee393f68792948fef62d05a5636008e86fa5aceb9f3197b4600e4c4cd23ad3f257442e9d98382a24d28d762106af3c4747f94983d01597f5166362ee150b_1280.jpg", "author": "Akela999", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/data-center-engine-room-2476790/", "provider": "Pixabay", "width": 4096, "height": 2160}
---

{% raw %}
<div class="story-lead" markdown="1">

Amazon released Ergo, its first internally developed open-weight model: a 1.1-trillion-parameter mixture-of-experts (MoE) system that routes each token through only a subset of its parameters. It is served on Amazon Bedrock at $1 per million input tokens, $0.03 per million cached input tokens and $3 per million output tokens, at over 400 output tokens per second on AWS Trainium3 chips.

Amazon says Ergo ranks first or second among open models on coding benchmarks, citing 74.2 percent on DeepSWE and 31.5 percent on FrontierSWE v2, while trailing leading Chinese open models such as Kimi K3.1 Pro. The license is not fully open: AI providers with more than $20 million in revenue need a separate agreement with Amazon, and the terms prohibit using the weights to circumvent Amazon's safety measures or alignment.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Amazon's own Bedrock model card states Ergo-1.0 is a mixture-of-experts model with 1.1 trillion total parameters and 55 billion active per token, running on Bedrock at over 400 output tokens per second for $1.00 per million input tokens and $3.00 per million output tokens, and The Decoder reported the weights were published on December 1, 2026.
- **Not yet confirmed:** All benchmark figures (DeepSWE 74.2 percent, FrontierSWE v2 31.5 percent) and the claim that Ergo ranks first or second among open models for coding come from Amazon itself, with no independent evaluation reported; the license is also not fully open, since providers with more than $20 million in revenue need a separate agreement, and no terms or date for such agreements were disclosed.

</div>

## Background

Open-weight models are models whose trained parameters are published for download and self-hosting, in contrast to proprietary models reached only through an API — a category where Chinese labs such as Moonshot's Kimi and Zhipu's GLM have recently set the pace, with DeepSeek also competing aggressively on price. Ergo is AWS's first internally developed open-weight model, and Amazon is positioning it as a US alternative to those Chinese releases. It is served on Amazon Bedrock on AWS Trainium3 chips, Amazon's in-house AI accelerators.

## Why it matters

Teams that want open weights specifically to avoid sending prompts to a proprietary vendor get a US-hosted option with zero data retention, but the license limits what they can build on top of it: redistributing or reselling the model at scale requires a separate Amazon agreement above $20 million in revenue, and modifying the weights to remove refusals is forbidden. Cost-sensitive workloads should compare it against cheaper hosted alternatives — a commenter cites DeepSeek v4.1 at $0.14/$0.28 per million input/output tokens, though at roughly a quarter of Ergo's throughput — and against the Chinese open models Amazon itself concedes still score slightly higher on coding.

## What to watch

Whether independent evaluators reproduce Amazon's DeepSWE and FrontierSWE v2 scores, and whether third-party inference providers and coding tools add Ergo, which would test the reach of the revenue-threshold license clause.

## Coverage of this story

- 2026-12-01 · Wired AI: [Amazon Says Its Open-Weight Ergo AI Model Is the ‘Most Capable’ to Date](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/)
- 2026-12-01 · TechCrunch AI: [Amazon releases its first open-weight model, Ergo, to protect enterprise ‘exhaust’](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
- 2026-12-01 · aboutamazon.com: [Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo)
- 2026-12-01 · The Decoder: [Amazon pitches open-weight model Ergo against China's top AI, but restricts resellers above $20 million](https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/)

## Further reading

- [Amazon Ergo-1.0 - Amazon Bedrock - docs.aws.amazon.com](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [Amazon Releases Open-Weight Ergo Model for Agentic Coding](https://www.unite.ai/amazon-releases-open-weight-ergo-model-for-agentic-coding/)
- [Amazon pitches open-weight model Ergo against China's top AI ...](https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/)

<div class="community" markdown="1">

## Community discussion: opinion, not evidence

Commenters disputed the "open" label: one argued the license's ban on modifying weights to disable refusals disqualifies it even under generous definitions, while others focused on the economics, calling the pricing very cheap and the throughput claim — more than twice as fast as comparable models — the real draw if it holds up. One tester reported that Ergo's reasoning-effort settings (low through max) did not map cleanly onto actual time and token usage.

</div>

{% endraw %}
