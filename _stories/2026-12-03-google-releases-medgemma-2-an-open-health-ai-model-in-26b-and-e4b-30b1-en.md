---
layout: story
lang: en
date: 2026-12-03 18:23:11 -0500
issue: "2026-12-03"
story_id: "google-releases-medgemma-2-an-open-health-ai-model-in-26b-and-e4b-30b1"
permalink: "/2026/12/03/google-releases-medgemma-2-an-open-health-ai-model-in-26b-and-e4b-30b1/"
title: "Google releases MedGemma 2, an open health AI model in 26B and E4B"
dek: "Google released MedGemma 2, an open model for health AI developers, built on Gemma 4 and offered in a 26B mixture-of-experts (MoE) variant and a smaller E4B variant."
description: "Google released MedGemma 2, an open model for health AI developers, built on Gemma 4 and offered in a 26B mixture-of-experts (MoE) variant and a smaller E4B variant."
section: "ai-news"
rank: 202
edition: 2
section_rank: 2
score: 8.0
status: "Released"
source_name: "Google"
source_url: "https://blog.google/innovation-and-ai/technology/health/medgemma-2/"
via: "Techmeme"
discussion_url: null
published_at: "2026-12-03T18:45:01+00:00"
tags: ["MedGemma 2", "Google", "open models", "health AI", "Gemma 4"]
topics: ["medgemma-2", "google", "open-models", "health-ai", "gemma-4"]
order: "20261203-2-997"
image: "/assets/stories/2026-12-03/google-releases-medgemma-2-an-open-health-ai-model-in-26b-and-e4b-30b1-share.jpg"
art: "/assets/stories/2026-12-03/google-releases-medgemma-2-an-open-health-ai-model-in-26b-and-e4b-30b1.jpg"
thumb: "/assets/stories/2026-12-03/google-releases-medgemma-2-an-open-health-ai-model-in-26b-and-e4b-30b1-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gcbf9a31a8706cb9eefc23a01180d73e02558812de4b16da5598344b255fddb8e45858a0fdc823f5a14e1b566c9fa609e83d178964042c81e36951746b423e6d0_1280.jpg", "author": "Alexandra_Koch", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/computer-artificial-intelligence-ai-7718768/", "provider": "Pixabay", "width": 4547, "height": 2782}
---

{% raw %}
<div class="story-lead" markdown="1">

Google released MedGemma 2, an open model for health AI developers, built on Gemma 4 and offered in a 26B mixture-of-experts (MoE) variant and a smaller E4B variant. Google says it has native medical tool calling and grounding, and that developers can use it to build clinical tools that let clinicians query patient histories.

The Decoder reports that E4B runs entirely offline on phones, while the 26B model activates 4B parameters per query; both can run locally. The Decoder also reports that neither model matches older frontier models such as Claude Opus 5 or GPT-5.6 Sol in benchmarks.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Google released MedGemma 2, built on Gemma 4 with native medical tool calling and grounding, in 26B MoE and E4B sizes, and says developers can use it to build clinical tools for querying patient histories.
- **Not yet confirmed:** The Decoder's claims that E4B runs entirely offline on phones and that the 26B model activates 4B parameters per query are single-outlet reports; its statement that neither model matches Claude Opus 5 or GPT-5.6 Sol is not supported in the available reporting by published benchmark numbers. Licensing, download availability, hardware requirements, and clinical validation are not specified.

</div>

## Background

MedGemma 2's larger variant is a mixture-of-experts model: it holds 26 billion parameters in total but routes each query through only about 4 billion of them, a design meant to cut the compute needed per answer. The E4B variant is the small version, and The Decoder reports it runs entirely offline on phones, while the 26B model runs on local computers rather than a hosted API. Both are built on Gemma 4, the open base-model family Google licenses for outside use; AI Daily Radar's November 24 digest reported that AWS's Strands Decider v2 family was likewise built on Gemma 4 and released under Apache 2.0.

## Why it matters

For developers, the practical effect is that health tools can be designed for local or on-device inference, which matters when patient data should not leave the device or when connectivity is limited. Teams evaluating MedGemma 2 will need to weigh that deployment advantage against the reported gap to older frontier models on benchmarks.

## What to watch

Watch for licensing, download, and hardware details, plus independent benchmark results, to verify the reported offline and performance claims.

## Coverage of this story

- 2026-12-03 · Google Research: [Introducing MedGemma 2: Our most capable open model for health AI developers](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)
- 2026-12-03 · Google: [Google releases MedGemma 2, an open model for health AI developers, built on Gemma 4 with native medical tool calling and grounding, in 26B MoE and E4B sizes (Google)](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)
- 2026-12-03 · The Decoder: [Google releases MedGemma 2 as an open healthcare AI that runs offline on phones and local computers](https://the-decoder.com/google-releases-medgemma-2-as-an-open-healthcare-ai-that-runs-offline-on-phones-and-local-computers/)

## Further reading

- [2026-11-24 — AWS launches five open Strands Decider v2 models, The New Stack reports](https://www.techmeme.com/261123/p55#a261123p55)

{% endraw %}
