---
layout: story
lang: en
date: 2026-12-02 06:31:19 -0500
issue: "2026-12-02"
story_id: "frontiercs-2-agents-must-restore-deleted-paper-code-best-passes-28-of-48-e289"
permalink: "/2026/12/02/frontiercs-2-agents-must-restore-deleted-paper-code-best-passes-28-of-48-e289/"
title: "FrontierCS 2: agents must restore deleted paper code; best passes 28 of 48"
dek: "Berkeley AI Research has released FrontierCS 2, a benchmark of 48 open-ended R&D tasks across 13 CS domains in which an agent receives a real paper's repository with the paper's key contribution deleted and has to write it back."
description: "Berkeley AI Research has released FrontierCS 2, a benchmark of 48 open-ended R&D tasks across 13 CS domains in which an agent receives a real paper's repository with the paper's key contribution deleted and has to write it back."
section: "ai-news"
rank: 4
edition: 0
section_rank: 4
score: 7.0
status: "Available"
source_name: "Berkeley AI Research"
source_url: "http://bair.berkeley.edu/blog/2026/12/02/fcs2/"
via: null
discussion_url: null
published_at: "2026-12-02T09:00:00+00:00"
tags: ["AI benchmarks", "coding agents", "research evaluation", "FrontierCS 2", "code and dataset release"]
topics: ["ai-benchmarks", "coding-agents", "research-evaluation", "frontiercs-2", "code-and-dataset-release"]
order: "20261202-0-995"
image: "/assets/stories/2026-12-02/frontiercs-2-agents-must-restore-deleted-paper-code-best-passes-28-of-48-e289-share.jpg"
art: "/assets/stories/2026-12-02/frontiercs-2-agents-must-restore-deleted-paper-code-best-passes-28-of-48-e289.jpg"
thumb: "/assets/stories/2026-12-02/frontiercs-2-agents-must-restore-deleted-paper-code-best-passes-28-of-48-e289-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gb7cf0e7d47286f0756f985787676e813d6b786929ecba6b31f22f09497060b168847468b4b493f1cd49886fabe825de2653f17be626cb4dd6852398b06c78415_1280.jpg", "author": "Pexels", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/laptop-notebook-cellphone-computer-1839876/", "provider": "Pixabay", "width": 3778, "height": 2519}
---

{% raw %}
<div class="story-lead" markdown="1">

Berkeley AI Research has released FrontierCS 2, a benchmark of 48 open-ended R&D tasks across 13 CS domains in which an agent receives a real paper's repository with the paper's key contribution deleted and has to write it back. Each run gets five hours of wall-clock time and may submit patches whenever it likes; every patch returns a development-suite score, but only the single patch the agent names as final is graded on a hidden suite, and the run passes only if that patch beats the authors' released code on every metric and every held-out workload.

Thresholds are taken from the reference's own measurements — for the SVG-EAR sparse-attention task, for example, latency must be at most 0.96× the reference's with PSNR within 0.25 dB, SSIM within 0.01 and LPIPS within 0.005 on every held-out clip. Across 20 models, the authors report Claude Opus 5.5 leading with 28 of 48 tasks passed (58%), with Gemini 4 Carbon and Gemini 4 Argon at 26 and Claude Sonnet 5.5 at 24, putting the top three within a point of each other; the paper, leaderboard, code and run data are public.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** BAIR's blog states the benchmark contains 48 tasks built from published papers across 13 domains, that the agent's sandbox is separated from the judge and has no network access beyond the driver, and that a run passes only when its final patch beats the authors' code on every metric and held-out workload; the paper (arXiv 2610.29932), leaderboard, GitHub repository and Hugging Face run data are linked from the announcement.
- **Not yet confirmed:** the leaderboard numbers — 28 of 48 for Claude Opus 5.5, 26 for the two Gemini 4 variants, 24 for Claude Sonnet 5.5 — come from the authors' own harness and have not been independently reproduced, and the task selection and pass thresholds were set by the same team that scores the models.

</div>

## Background

FrontierCS 2 follows the same group's earlier FrontierCS 1, which gave agents a problem statement and graded a single final program with no feedback and no known optimum. The new benchmark changes the setup to a real paper repository with the paper's contribution removed, returns a development-suite score for each submitted patch during the run, and uses the authors' released code on held-out workloads as the pass bar.

## Why it matters

Teams comparing coding agents now have a benchmark where a high average score is not a pass: the authors report that most runs whose combined final score beats the reference still miss a threshold somewhere, and that Claude Opus 5.5 posts the top score on the KV Compaction task yet fails because it falls short of the reference's accuracy on 2 of 24 articles. Agent vendors citing FrontierCS 2 will therefore need to report pass rates against the authors' code on held-out workloads, not just mean scores or speedups.

## What to watch

Watch the public leaderboard for new model entries and for the arXiv paper (2610.29932) to see whether outside groups reproduce the 28-of-48 top pass rate using the released run data on Hugging Face.

{% endraw %}
