---
layout: story
lang: en
date: 2026-12-01 06:30:43 -0500
issue: "2026-12-01"
story_id: "microsoft-study-finds-unlearned-facts-often-recoverable-under-83a0"
permalink: "/2026/12/01/microsoft-study-finds-unlearned-facts-often-recoverable-under-83a0/"
title: "Microsoft study finds 'unlearned' facts often recoverable under adversarial prompts"
dek: "Microsoft Research and University of Massachusetts Amherst researchers report that machine unlearning—altering a trained model so it behaves as if designated data was never in its training set—often leaves the targeted facts recoverable."
description: "Microsoft Research and University of Massachusetts Amherst researchers report that machine unlearning—altering a trained model so it behaves as if designated data was never in its training set—often leaves the targeted facts recoverable."
section: "ai-news"
rank: 8
edition: 0
section_rank: 8
score: 7.0
status: "Demonstrated"
source_name: "Microsoft Research"
source_url: "https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn/"
via: null
discussion_url: null
published_at: "2026-11-30T17:00:54+00:00"
tags: ["machine unlearning", "adversarial testing", "model evaluation", "AI privacy", "Microsoft Research"]
topics: ["machine-unlearning", "adversarial-testing", "model-evaluation", "ai-privacy", "microsoft-research"]
order: "20261201-0-991"
image: "/assets/stories/2026-12-01/microsoft-study-finds-unlearned-facts-often-recoverable-under-83a0-share.jpg"
art: "/assets/stories/2026-12-01/microsoft-study-finds-unlearned-facts-often-recoverable-under-83a0.jpg"
thumb: "/assets/stories/2026-12-01/microsoft-study-finds-unlearned-facts-often-recoverable-under-83a0-640.jpg"
photo_credit: {"url": "https://thumb.wikimedia.org/wikipedia/commons/thumb/4/4f/Microsoft_Data_Center_Middenmeer%2C_the_Netherlands_-_2.jpg/1920px-Microsoft_Data_Center_Middenmeer%2C_the_Netherlands_-_2.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail", "author": "Hay Kranen", "licence": "CC BY 4.0", "licence_url": "https://creativecommons.org/licenses/by/4.0", "source_url": "https://commons.wikimedia.org/wiki/File:Microsoft_Data_Center_Middenmeer,_the_Netherlands_-_2.jpg", "provider": "Wikimedia Commons", "width": 4032, "height": 3024}
---

{% raw %}
<div class="story-lead" markdown="1">

Microsoft Research and University of Massachusetts Amherst researchers report that machine unlearning—altering a trained model so it behaves as if designated data was never in its training set—often leaves the targeted facts recoverable. In a controlled study with Llama-3.2-3B-Instruct trained on TOFU's 200 synthetic author biographies, the methods that scored best on forgetting (NPO, SimNPO and AltPO, with Forget Quality between 0.919 and 0.999) still revealed the targeted facts in 72.8% to 84.3% of adversarial attempts after being asked to forget 2, 10 or 20 authors, close to the 87.5% rate for a model that never unlearned.

Authority claims and system-style instructions were the most effective attacks, while asking the same questions in seven other languages leaked about 3% of the time. The authors introduce Attack Success Rate to measure this gap and argue that a high score on standard forgetting benchmarks can create false confidence that data is unrecoverable.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Microsoft Research, with the University of Massachusetts Amherst, reports in the paper "Can LLMs Truly Forget? Revealing Unlearning Gaps Through Adversarial Evaluation" that it trained Llama-3.2-3B-Instruct on 200 fictitious authors from the TOFU benchmark, then ran six unlearning methods (SPUL, ICUL, NPO, SimNPO, RMU, AltPO) under one shared evaluation harness. Under adversarial prompting, the strongest forgetters still leaked the targeted facts in 72.8%–84.3% of attempts, versus 87.5% for a model that never unlearned; prompt-based methods' Forget Quality collapsed as the forget set grew (SPUL 0.266 to ~0.001), and asking in seven other languages leaked only about 3% of the time.
- **Not yet confirmed:** These figures come from the authors' own harness and a judge model that scores leaks, and the report reports no independent replication, no released code or tool, and no test on models other than the 3B Llama variant with synthetic TOFU biographies — so the claim that standard forgetting benchmarks give a false sense of security, and any implication about satisfying legal or regulatory erasure requirements, remains the authors' argument rather than a demonstrated real-world result.

</div>

## Background

Machine unlearning refers to modifying an already-trained model so that its behavior on designated data resembles that of a model never trained on those data, while keeping performance on everything else. Because this is a behavioral goal, evaluations have typically probed the model with plain, non-adversarial questions, and past comparisons of unlearning methods each used their own model, data and scorecard, which made cross-method ranking unreliable. The study builds on TOFU (Task of Fictitious Unlearning), a benchmark of 200 synthetic authors each with a biography and 20 question-answer pairs, so that the origin of any recovered fact is unambiguous.

## Why it matters

Teams using unlearning to satisfy privacy or data-removal requirements should add adversarial stress tests before treating a high forgetting score as evidence of deletion; this study shows that plain-question benchmarks can miss facts that authority or role-play prompts recover.

{% endraw %}
