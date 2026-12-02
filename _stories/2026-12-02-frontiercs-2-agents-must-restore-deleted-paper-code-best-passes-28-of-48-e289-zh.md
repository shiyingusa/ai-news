---
layout: story
lang: zh
date: 2026-12-02 06:33:23 -0500
issue: "2026-12-02"
story_id: "frontiercs-2-agents-must-restore-deleted-paper-code-best-passes-28-of-48-e289"
permalink: "/zh/2026/12/02/frontiercs-2-agents-must-restore-deleted-paper-code-best-passes-28-of-48-e289/"
title: "FrontierCS 2：删掉论文核心代码，让 agent 在隐藏测试上超越作者"
dek: "Berkeley AI Research 发布 FrontierCS 2，一套面向前沿编程 agent 的 48 任务基准：每个任务都是已发表计算机科学论文的官方仓库，但论文的核心贡献代码被删除，agent 需在 5 小时内提交补丁。"
description: "Berkeley AI Research 发布 FrontierCS 2，一套面向前沿编程 agent 的 48 任务基准：每个任务都是已发表计算机科学论文的官方仓库，但论文的核心贡献代码被删除，agent 需在 5 小时内提交补丁。"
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

Berkeley AI Research 发布 FrontierCS 2，一套面向前沿编程 agent 的 48 任务基准：每个任务都是已发表计算机科学论文的官方仓库，但论文的核心贡献代码被删除，agent 需在 5 小时内提交补丁。评分时 agent 只能获得开发集反馈，最终自行选定一个补丁，并必须在隐藏测试集的每一项指标和每一个工作负载上都超过作者原代码才算通过。

基准覆盖 13 个领域，20 个模型中 Claude Opus 5.5 以 28/48（58%）领先，Gemini 4 Carbon 和 Gemini 4 Argon 各通过 26 个，Claude Sonnet 5.5 通过 24 个。任务、代码、排行榜和运行数据已公开。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** BAIR 称 FrontierCS 2 含 48 个任务、覆盖 13 个领域，任务由论文官方仓库删除核心贡献代码构造，并已公开代码、排行榜和运行数据；其公布的领先结果为 Claude Opus 5.5 通过 28/48。
- **尚未证实：** 上述分数来自基准作者自己的评测，尚无独立复现；博客一处称前三名分差不到一分，但同一段给出的通过数为 28、26、26，二者不一致，排名差距需谨慎看待。

</div>

## 背景

FrontierCS 1 是同一团队此前的基准，采用竞赛式设定：智能体只拿到一段问题陈述，运行结束后提交一个程序接受评分，过程中没有任何反馈，也没有一个已知的最优解可以作为及格线。基准（benchmark）指一组标准化任务加统一的评分方式，用来横向比较不同模型的能力；本条目所说的“留出工作负载”，指评分时才使用、智能体在运行期间看不到的输入实例。

## 为什么重要

对用基准选型或评估编码 agent 的团队，FrontierCS 2 的通过条件是在隐藏工作负载上逐项超过作者原代码，而非平均分更高；博客称多数综合分已超过参考实现的运行仍在某个阈值上失败，因此只看总分可能高估 agent 的实际可用性，应查看逐任务是否通过。

{% endraw %}
