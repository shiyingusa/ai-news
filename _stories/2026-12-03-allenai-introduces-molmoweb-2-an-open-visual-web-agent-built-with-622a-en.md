---
layout: story
lang: en
date: 2026-12-03 06:27:27 -0500
issue: "2026-12-03"
story_id: "allenai-introduces-molmoweb-2-an-open-visual-web-agent-built-with-622a"
permalink: "/2026/12/03/allenai-introduces-molmoweb-2-an-open-visual-web-agent-built-with-622a/"
title: "AllenAI introduces MolmoWeb 2, an open visual web agent built with reinforcement learning"
dek: "The Allen Institute for AI (AllenAI) published a Hugging Face blog post introducing MolmoWeb 2, described as an open visual web agent trained with reinforcement learning."
description: "The Allen Institute for AI (AllenAI) published a Hugging Face blog post introducing MolmoWeb 2, described as an open visual web agent trained with reinforcement learning."
section: "ai-news"
rank: 4
edition: 0
section_rank: 4
score: 7.0
status: "Announced"
source_name: "Hugging Face Blog"
source_url: "https://huggingface.co/blog/allenai/molmoweb2"
via: null
discussion_url: null
published_at: "2026-12-02T15:59:23+00:00"
tags: ["visual web agents", "reinforcement learning", "open models", "AI agents", "Hugging Face"]
topics: ["visual-web-agents", "reinforcement-learning", "open-models", "ai-agents", "hugging-face"]
order: "20261203-0-995"
image: "/assets/stories/2026-12-03/allenai-introduces-molmoweb-2-an-open-visual-web-agent-built-with-622a-share.jpg"
art: "/assets/stories/2026-12-03/allenai-introduces-molmoweb-2-an-open-visual-web-agent-built-with-622a.jpg"
thumb: "/assets/stories/2026-12-03/allenai-introduces-molmoweb-2-an-open-visual-web-agent-built-with-622a-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g745d68ceb8fa503af61ac59debe4625edc16835a8c68143b3f31f16c8a300ce916c60b0d47af21f0e4f7020dcb29151984f02abaa57545a5c0780ec9c5a39594_1280.jpg", "author": "Monoar_CGI_Artist", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/laptop-workstation-browsing-tablet-1483974/", "provider": "Pixabay", "width": 3807, "height": 2121}
---

{% raw %}
<div class="story-lead" markdown="1">

The Allen Institute for AI (AllenAI) published a Hugging Face blog post introducing MolmoWeb 2, described as an open visual web agent trained with reinforcement learning. A visual web agent is a model that operates a browser by looking at rendered pages rather than relying only on page source code, and "open" signals that the team intends to share model artifacts publicly.

Beyond that framing, the announcement carries no verifiable specifics: the feed entry supplies no model size, benchmark scores, licence, weight availability or pricing, so the claimed advance over earlier MolmoWeb work cannot yet be checked. Treat the capability claims as the team's own until an independent evaluation or the published model card appears.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Ai2's own blog post confirms MolmoWeb 2 is a family of open visual web agents trained with reinforcement learning, released with model weights, training data and code; secondary coverage reports three model sizes under an Apache 2.0 license, with the 4B model's bf16 weights taking 9.1 GB and running on a single 16–24 GB GPU.
- **Not yet confirmed:** All benchmark figures — 89.1% task success on WebVoyager for the 4B model (0.2 points behind Fara1.5-27B at 89.3%) and 66.8% on Online-Mind2Web for the 9B — come from Ai2's own comparison table and have not been independently reproduced; the report also leaves the 12B-class model's scores, release terms for hosted access, and real-world reliability outside benchmarks unaddressed.

</div>

## Background

A visual web agent takes a screenshot of a browser page as input and outputs the next action — a click, a keystroke, a scroll — rather than relying on parsed page HTML. Ai2 (the Allen Institute for AI, which publishes as AllenAI) is shipping MolmoWeb 2 in 4B, 9B and 27B parameter sizes, according to MarkTechPost's write-up of the release. The Hugging Face post frames the change as moving beyond teaching individual skills: reinforcement learning, harder training examples and safety training are meant to teach an agent when to apply those skills, how to navigate unfamiliar sites, and when not to act at all.

## Further reading

- [Introducing MolmoWeb 2: Advancing open visual web agents with ...](https://huggingface.co/blog/allenai/molmoweb2)
- [Ai2 Releases MolmoWeb 2: Open Visual Web Agents Trained With ...](https://www.marktechpost.com/2026/12/02/ai2-molmoweb-2-open-visual-web-agent/)
- [MolmoWeb2-4B Release: 9.1 GB of Weights, 89.1% WebVoyager](https://www.openlux.ai/ai-news/430)
- [Introducing MolmoWeb 2: Advancing open visual web agents with ...](https://allenai.org/blog/molmoweb2)
- [MolmoWeb2: Ai2's Open Web Agent, Benchmarks and Limits](https://thehype.news/molmoweb2-open-web-agent/)

{% endraw %}
