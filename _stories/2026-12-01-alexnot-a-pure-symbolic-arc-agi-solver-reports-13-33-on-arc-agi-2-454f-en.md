---
layout: story
lang: en
date: 2026-12-01 06:30:41 -0500
issue: "2026-12-01"
story_id: "alexnot-a-pure-symbolic-arc-agi-solver-reports-13-33-on-arc-agi-2-454f"
permalink: "/2026/12/01/alexnot-a-pure-symbolic-arc-agi-solver-reports-13-33-on-arc-agi-2-454f/"
title: "AlexNot, a pure-symbolic ARC-AGI solver, reports 13.33% on ARC-AGI-2 public eval"
dek: "A paper titled AlexNot presents a pure-symbolic solver for the ARC-AGI-1 and ARC-AGI-2 benchmarks, alongside a position paper arguing that AI research should shift from purely neural systems toward neuro-symbolic ones."
description: "A paper titled AlexNot presents a pure-symbolic solver for the ARC-AGI-1 and ARC-AGI-2 benchmarks, alongside a position paper arguing that AI research should shift from purely neural systems toward neuro-symbolic ones."
section: "ai-news"
rank: 7
edition: 0
section_rank: 7
score: 7.0
status: "Demonstrated"
source_name: "ncase.me"
source_url: "https://ncase.me/alexnot-paper/AlexNot2026.pdf"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50699057"
published_at: "2026-11-30T12:41:57+00:00"
tags: ["ARC-AGI", "neuro-symbolic AI", "symbolic reasoning", "benchmark evaluation", "AI safety"]
topics: ["arc-agi", "neuro-symbolic-ai", "symbolic-reasoning", "benchmark-evaluation", "ai-safety"]
order: "20261201-0-992"
image: "/assets/stories/2026-12-01/alexnot-a-pure-symbolic-arc-agi-solver-reports-13-33-on-arc-agi-2-454f-share.jpg"
art: "/assets/stories/2026-12-01/alexnot-a-pure-symbolic-arc-agi-solver-reports-13-33-on-arc-agi-2-454f.jpg"
thumb: "/assets/stories/2026-12-01/alexnot-a-pure-symbolic-arc-agi-solver-reports-13-33-on-arc-agi-2-454f-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g26ab564e45e07f908730189935dca49c4efe35aff544e4b56a3f6fd1ca91de07ee63362d4f1f2490cfc132533d1849be5b8526300c0e8cf2a26ab31740d2619e_1280.jpg", "author": "taniadimas", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/move-chess-win-advance-to-play-1009742/", "provider": "Pixabay", "width": 3648, "height": 2432}
---

{% raw %}
<div class="story-lead" markdown="1">

A paper titled AlexNot presents a pure-symbolic solver for the ARC-AGI-1 and ARC-AGI-2 benchmarks, alongside a position paper arguing that AI research should shift from purely neural systems toward neuro-symbolic ones. The authors report a 13.33% score on the ARC-AGI-2 public evaluation set, a leaderboard split that is scored and published separately from the harder private evaluation set.

The paper's framing compares that public score with top private-evaluation results from 2025, a comparison commenters argue is not like-for-like. The accompanying argument holds that symbolic systems are logically rigorous, can be built for human interpretability, and run on ordinary already-available hardware, in contrast to neural models that hallucinate and need specialised accelerators.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** the paper's authors report a 13.33% score on the ARC-AGI-2 public evaluation set and describe the solver as pure-symbolic; the position-paper framing is the authors' own stated argument.
- **Not yet confirmed:** the paper's comparison against top-3 private-evaluation scores from 2025, since no private-evaluation result for AlexNot is reported; independent reproduction of the 13.33% figure, the solver's code, and how the system performs on puzzle types absent from its design assumptions.

</div>

## Background

ARC-AGI is a benchmark of visual-reasoning puzzles, and ARC-AGI-2 is its second edition, with results split between public and private leaderboards. A pure-symbolic solver tackles those puzzles with programmed rules and search rather than a trained neural network. In the Hacker News discussion, commenters noted that AlexNot’s 13.33% is a public-eval score while the paper compares it with top private-eval scores from 2025, and that the current top public ARC-AGI-2 2026 score is 88%.

## Why it matters

Anyone reading ARC-AGI leaderboards should keep public and private splits separate: the public evaluation set is visible to developers, so a public score is not directly comparable with a private-evaluation score, where puzzles are held out to test generalization to unseen task types. That distinction is the crux of the disagreement here, and it decides whether 13.33% represents competitive performance or overfitting to published puzzles.

## What to watch

Watch for AlexNot's private-evaluation result once ARC Prize publishes the 2026 private leaderboard, and for whether the authors release runnable code that others can test on held-out puzzles.

## Further reading

- [AlexNot is a pure - symbolic ARC - AGI -1/ 2 solver | Hacker News](https://news.ycombinator.com/item?id=50699057)
- [Understanding is Compression, Problem- Solving is Search, Intuition is...](https://ncase.me/alexnot-paper/AlexNot2026.pdf)

<div class="community" markdown="1">

## Community discussion: opinion, not evidence

Commenter jrflo argued the headline is misleading because it sets a public-evaluation score against other entrants' 2025 private-evaluation scores, and contended that symbolic solvers built for known puzzle families will struggle once genuinely novel puzzle types appear. Other commenters, including Lichtso and mentalgear, welcomed the result as evidence that efficient, explainable approaches outside deep learning remain underexplored, and bwfan123 praised the authors for testing their cognition principles on a real benchmark rather than only arguing them.

</div>

{% endraw %}
