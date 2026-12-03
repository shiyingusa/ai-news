---
layout: story
lang: en
date: 2026-12-03 18:23:12 -0500
issue: "2026-12-03"
story_id: "openeurollm-releases-prelude-9b-with-training-data-and-code-under-2701"
permalink: "/2026/12/03/openeurollm-releases-prelude-9b-with-training-data-and-code-under-2701/"
title: "OpenEuroLLM releases Prelude 9B with training data and code under Apache 2.0"
dek: "OpenEuroLLM has released Prelude 9B, a 9-billion-parameter European language model, under Apache 2.0, with the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training code and configuration…"
description: "OpenEuroLLM has released Prelude 9B, a 9-billion-parameter European language model, under Apache 2.0, with the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training code and configuration…"
section: "ai-news"
rank: 203
edition: 2
section_rank: 3
score: 7.0
status: "Released"
source_name: "openeurollm.eu"
source_url: "https://openeurollm.eu/blog/prelude-announcement"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50749376"
published_at: "2026-12-03T17:32:51+00:00"
tags: ["open-source LLM", "model release", "European AI", "training transparency", "Apache 2.0"]
topics: ["open-source-llm", "model-release", "european-ai", "training-transparency", "apache-2-0"]
order: "20261203-2-996"
image: "/assets/stories/2026-12-03/openeurollm-releases-prelude-9b-with-training-data-and-code-under-2701-share.jpg"
art: "/assets/stories/2026-12-03/openeurollm-releases-prelude-9b-with-training-data-and-code-under-2701.jpg"
thumb: "/assets/stories/2026-12-03/openeurollm-releases-prelude-9b-with-training-data-and-code-under-2701-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g244c78b5f9f0965d7aa70a8828aaba26b1c621eff5883792c9eb251252d45f708752cc88ca1b606863576a61e02425f5fd562f1d59043b09cdab8846f239e64a_1280.jpg", "author": "Tho-Ge", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/server-technology-computer-7014547/", "provider": "Pixabay", "width": 6000, "height": 4000}
---

{% raw %}
<div class="story-lead" markdown="1">

OpenEuroLLM has released Prelude 9B, a 9-billion-parameter European language model, under Apache 2.0, with the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training code and configuration, W&B logs and evaluation results all published. An instruct version is still pending, so the current release is a base model for researchers and developers to inspect, reproduce and fine-tune.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** OpenEuroLLM's announcement states that the Prelude 9B base model, its pre-anneal, post-anneal and intermediate checkpoints, training data, training code and configuration, W&B logs and evaluation results are released under Apache 2.0.
- **Not yet confirmed:** independent benchmark performance, the release date for the instruct model, and whether the 32B model mentioned by commenters will follow the same open terms; no third-party licence or data-provenance audit is cited.

</div>

## Background

OpenEuroLLM is a European project building openly licensed multilingual language models; Prelude is its experimental 9B dense base model, published with intermediate checkpoints and a public progress tracker that follows the project's training runs, according to its Hugging Face model cards. Hacker News commenters pointed to that tracker as showing a 32B run next, though this release covers only the 9B model.

## Why it matters

Researchers can reproduce the training pipeline and inspect the data, and developers can fine-tune the Apache 2.0 base model, including for commercial use; teams that need an instruction-tuned model must wait for the pending instruct release.

## What to watch

Watch OpenEuroLLM's public training-progress page, where commenters expect the next 32B model to be tracked, and the release of the still-pending instruct version of Prelude 9B.

## Further reading

- [Prelude 9B | OpenEuroLLM](https://www.openeurollm.eu/prelude)
- [openeurollm/prelude · Hugging Face](https://huggingface.co/openeurollm/prelude)

<div class="community" markdown="1">

## Community discussion: opinion, not evidence

Commenters welcomed the full training transparency, while one questioned whether such efforts have real impact or mainly serve to access European funding, a suspicion the commenter said they hoped was wrong. Another added that Leonardo and LUMI are backed by the EuroHPC JU.

</div>

{% endraw %}
