---
layout: story
lang: en
date: 2026-12-01 06:30:27 -0500
issue: "2026-12-01"
story_id: "glm-5-4-brings-loop-transformer-to-750b-flagship-geekpark-reports-fa82"
permalink: "/2026/12/01/glm-5-4-brings-loop-transformer-to-750b-flagship-geekpark-reports-fa82/"
title: "GLM-5.4 brings Loop Transformer to 750B flagship, GeekPark reports"
dek: "Zhipu has released GLM-5.4, a 750B-class flagship that is the company's first production base to use a Loop Transformer: instead of adding parameters, it runs 28 of its layers through two passes…"
description: "Zhipu has released GLM-5.4, a 750B-class flagship that is the company's first production base to use a Loop Transformer: instead of adding parameters, it runs 28 of its layers through two passes…"
section: "ai-news"
rank: 2
edition: 0
section_rank: 2
score: 8.0
status: "Released"
source_name: "GeekPark (极客公园)"
source_url: "http://www.geekpark.net/news/374703"
via: null
discussion_url: null
published_at: "2026-11-30T14:10:44+00:00"
tags: ["GLM-5.4", "Zhipu AI", "Loop Transformer", "model release", "LLM architecture"]
topics: ["glm-5-4", "zhipu-ai", "loop-transformer", "model-release", "llm-architecture"]
order: "20261201-0-997"
image: "/assets/stories/2026-12-01/glm-5-4-brings-loop-transformer-to-750b-flagship-geekpark-reports-fa82-share.jpg"
art: "/assets/stories/2026-12-01/glm-5-4-brings-loop-transformer-to-750b-flagship-geekpark-reports-fa82.jpg"
thumb: "/assets/stories/2026-12-01/glm-5-4-brings-loop-transformer-to-750b-flagship-geekpark-reports-fa82-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gd33a3f3037bd4280654e9b9c9b18f414dd211680e4b8f821adaed3abfc78f2d60b2b6452e828f6d7f4b4facc1f9bdcff49c021bfb69cd5922b32953a1b2c5bbc_1280.jpg", "author": "Tho-Ge", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/server-technology-computer-7014547/", "provider": "Pixabay", "width": 6000, "height": 4000}
---

{% raw %}
<div class="story-lead" markdown="1">

Zhipu has released GLM-5.4, a 750B-class flagship that is the company's first production base to use a Loop Transformer: instead of adding parameters, it runs 28 of its layers through two passes, with the second pass refining and correcting the first. GeekPark's hands-on test found the architecture helped on long, multi-step work—it completed a felt-style browser game prototype and produced a more detailed 3D reconstruction of Yingxian Wooden Pagoda than GLM-5.3 from the same prompt—but it sometimes fell into long reasoning loops and was less stable than 5.3 on short interactions.

A next-day deployment failed repeatedly and the 3D scene shook until the model traced the problem to two stacked animation effects; both issues were then fixed. Zhipu positions GLM-5.4 as the last model on its current base and a precursor to a larger next-generation base.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Zhipu announced GLM-5.4 as its new flagship model and its first built on a Loop Transformer, with the architecture applied to a 750B-parameter base in which 28 layers are run through two passes (Zhipu announcement, dated Nov 23 by the AIHOT aggregator). GeekPark's own hands-on test found the model handled a multi-hour game prototype and a 3D pagoda reconstruction with finer task decomposition than GLM-5.3 on identical prompts, but showed prolonged looping and visible jitter in short interactive tasks.
- **Not yet confirmed:** The claim that GLM-5.4 reaches "2T–3T-class" capability at 750B parameters, and the report's parameter-efficiency and cost-per-token advantages, rest on the vendor and a single hands-on test rather than independent benchmarks. GeekPark does not give pricing, context-window limits or general availability, and it says openly that whether Loop still works at larger base sizes, and whether more than two loops helps or degrades output, is unresolved.

</div>

## Background

Looping layers — feeding information through the same network blocks more than once to gain effective computational depth without adding parameters — is not new: the GeekPark report notes the idea appeared in papers three to four years ago and has been validated on small models, but never shipped in a flagship commercial model at the 750B scale. AI Daily Radar's November 23 digest covered the GLM-5.4 launch itself, reporting that Zhipu runs 28 layers twice at inference in a 750B-parameter model and claims parity with 2–3 trillion-parameter models, while noting that the published benchmark scores came from a 30B test model rather than the full flagship, and that access was limited to the Coding Plan rather than the standard API. The same digest placed the model at the start of Zhipu's "generalized coding" push, in which code models also produce video, games and CAD output — the scenario this hands-on test exercises.

## Why it matters

For developers using GLM for coding and agent-style workflows, the Loop design may buy more reliable long-chain task completion without a proportional parameter increase; GeekPark attributes GLM-5.4's edge on the 3D reconstruction to deeper task decomposition. The trade-off is that short, interactive work still needs stability checks: the test's prototype deployment and scene interaction failed or jittered after the initial build, so teams should validate deployment and UI responsiveness before shipping.

## What to watch

Zhipu's next flagship on a larger base will be the test of whether the Loop approach still holds at greater scale; no launch date has been announced.

## Further reading

- [智 谱 发 布 GLM - 5 . 4 旗舰模型，采用循环 Transformer 架构 · AIHOT](https://aihot.news/story/fc5a905b-54af-4de4-9c7c-a366a60a9f84)
- [GLM - 5 . 4 : Z.ai's First Loop Transformer and the Push... | DataCamp](https://www.datacamp.com/blog/glm-5-4)
- [2026-11-23 — 智谱发布 GLM-5.4：首个 Loop Transformer，28 层各跑两遍](https://z.ai/blog/glm-5.4)

{% endraw %}
