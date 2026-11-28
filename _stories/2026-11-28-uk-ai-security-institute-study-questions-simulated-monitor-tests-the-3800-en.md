---
layout: story
lang: en
date: 2026-11-28 18:20:26 -0500
issue: "2026-11-28"
story_id: "uk-ai-security-institute-study-questions-simulated-monitor-tests-the-3800"
permalink: "/2026/11/28/uk-ai-security-institute-study-questions-simulated-monitor-tests-the-3800/"
title: "UK AI Security Institute study questions simulated monitor tests, The Decoder reports"
dek: "A study attributed to the UK AI Security Institute concludes that simulated sabotage tests do not on their own prove an AI monitor will hold up in live deployment."
description: "A study attributed to the UK AI Security Institute concludes that simulated sabotage tests do not on their own prove an AI monitor will hold up in live deployment."
section: "ai-news"
rank: 201
edition: 2
section_rank: 1
score: 7.0
status: "Demonstrated"
source_name: "The Decoder"
source_url: "https://the-decoder.com/new-study-casts-doubt-on-how-ai-companies-test-the-safety-systems-meant-to-keep-their-agents-in-check/"
via: null
discussion_url: null
published_at: "2026-11-28T18:46:09+00:00"
tags: ["AI safety", "AI agents", "evaluation methodology", "UK AI Security Institute", "monitoring"]
topics: ["ai-safety", "ai-agents", "evaluation-methodology", "uk-ai-security-institute", "monitoring"]
order: "20261128-2-998"
image: "/assets/stories/2026-11-28/uk-ai-security-institute-study-questions-simulated-monitor-tests-the-3800-share.jpg"
art: "/assets/stories/2026-11-28/uk-ai-security-institute-study-questions-simulated-monitor-tests-the-3800.jpg"
thumb: "/assets/stories/2026-11-28/uk-ai-security-institute-study-questions-simulated-monitor-tests-the-3800-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gb0e80849f0dec5f76915866de536f19010e0ed9d75c7332f32b5069f07e53d186dd3d3076e228161e375bc7a5f592a171578568e3bfc649992a8c2900396df84_1280.jpg", "author": "cliff1126", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/control-center-internet-8004870/", "provider": "Pixabay", "width": 5824, "height": 3264}
---

{% raw %}
<div class="story-lead" markdown="1">

A study attributed to the UK AI Security Institute concludes that simulated sabotage tests do not on their own prove an AI monitor will hold up in live deployment. According to The Decoder's account, a monitor built on GPT-5.4 — described as a former OpenAI monitor — missed only 0.2 to 0.5 percent of harmful actions under standard attacks, but missed nearly 23 percent when researchers switched to optimized attack methods.

The gap suggests that evaluations using fixed, standard attacks can understate how often a monitor fails when an adversary adapts to it. The Decoder's write-up does not link to the primary study, so the experimental setup, sample size and exact attack methods are not available from this report.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** The Decoder reported that a UK AI Security Institute study found a monitor built on GPT-5.4 missed 0.2–0.5% of harmful actions under standard attacks, but nearly 23% under optimized attacks, and concluded that simulated tests alone do not prove a monitor will hold up in live deployment. AISI is the UK's state-backed body for evaluating AI risks to national security and public safety.
- **Not yet confirmed:** The Decoder's article does not link to the study itself, so the number of trials, how a "harmful action" was defined, how the optimized attacks were generated, whether the work was peer-reviewed, and whether the result generalizes beyond this single GPT-5.4-based monitor all rest on the article's summary rather than a primary document.

</div>

## Background

AI agents are increasingly paired with "monitors": a second model that watches the agent's actions and flags or blocks harmful ones, a setup AI developers cite when arguing their agents are safe to deploy. Because real sabotage is rare and hard to stage, monitor performance is typically measured in simulated tests, where a deliberately misbehaving agent tries to cause harm while the monitor tries to catch it — the setup the new study says can understate failure rates.

## Why it matters

Teams that treat a low miss rate from a standard simulated red-team run as evidence their agent monitor is safe may be overstating protection by roughly two orders of magnitude — 0.2 to 0.5 percent versus nearly 23 percent in this study — so evaluation reports for agent deployments should specify whether attacks were optimized against the monitor rather than drawn from a fixed set.

## What to watch

Watch for the primary UK AI Security Institute study to be published or linked, which would let readers check the attack methods and sample sizes behind the 0.2–0.5 percent and nearly 23 percent figures. Watch also whether AI labs change the monitor evaluations reported in their agent safety documentation to include optimized attacks.

## Further reading

- [The AI Security Institute (AISI)](https://www.aisi.gov.uk/)

{% endraw %}
