---
layout: story
lang: zh
date: 2026-12-01 06:31:43 -0500
issue: "2026-12-01"
story_id: "alexnot-a-pure-symbolic-arc-agi-solver-reports-13-33-on-arc-agi-2-454f"
permalink: "/zh/2026/12/01/alexnot-a-pure-symbolic-arc-agi-solver-reports-13-33-on-arc-agi-2-454f/"
title: "AlexNot 纯符号求解器在 ARC-AGI-2 公共评测得分 13.33%"
dek: "AlexNot 公开了一个面向 ARC-AGI-1/2 的纯符号求解器及配套立场论文，报告在 ARC-AGI-2 公共评测（Public Eval）上得分 13.33%。"
description: "AlexNot 公开了一个面向 ARC-AGI-1/2 的纯符号求解器及配套立场论文，报告在 ARC-AGI-2 公共评测（Public Eval）上得分 13.33%。"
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

AlexNot 公开了一个面向 ARC-AGI-1/2 的纯符号求解器及配套立场论文，报告在 ARC-AGI-2 公共评测（Public Eval）上得分 13.33%。论文主张从纯神经 AI 转向神经符号 AI，理由是符号方法逻辑严谨、可解释，并能在已普及的普通硬件上运行；这些是作者的安全与民主化论点，尚未独立验证。

社区评论则质疑把该公共评测成绩与 2025 年私有评测（Private Eval）前三名相比的做法，认为两类榜单不可直接比较，且符号求解器仍难应对训练数据外的新题型。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 论文作者报告其纯符号求解器在 ARC-AGI-2 公共评测上取得 13.33%，并同时发表一篇主张神经符号 AI 的立场文章。
- **尚未证实：** 该成绩与 2025 年私有评测前三“相当”的说法、私有评测集上的表现、代码是否已开放及能否被独立复现，以及方法对训练数据外新题型的泛化能力；公共与私有榜单的差异也使横向比较存在争议。

</div>

## 背景

ARC-AGI 是衡量抽象推理能力的基准，每道题只给出少数几个示例网格，要求解题者归纳出变换规则并把它应用到新题上，题目刻意避开可以从训练数据中直接复述的内容。所谓“纯符号”求解器不训练神经网络，而是通过程序搜索和规则组合直接构造答案，因此算力开销极低——论文称其每个任务约消耗 30 CPU 秒、成本约 0.000035 美元。ARC-AGI-2 同时设有公开评测集和未公开的私有留出集，这两个集合的分数不能直接对比，这也是评论者对“与 2025 年前三名私有评测分数持平”这一说法提出质疑的原因。

## 为什么重要

对 ARC 研究者和评估者而言，这个结果提供了一个纯符号路线的公开参照点，但 13.33% 的公共评测分数不能直接当作私有榜单排名；在引用或比较前，应等待私有评测或独立复现结果。

## 后续看点

后续可关注 ARC-AGI-2 私有评测结果公布，或第三方独立复现 AlexNot 并测试其在未见题型上的表现。

## 延伸阅读

- [AlexNot is a pure - symbolic ARC - AGI -1/ 2 solver | Hacker News](https://news.ycombinator.com/item?id=50699057)
- [Understanding is Compression, Problem- Solving is Search, Intuition is...](https://ncase.me/alexnot-paper/AlexNot2026.pdf)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

评论者 jrflo 认为，用公共评测成绩对比他人 2025 年私有评测前三有误导性，并指出符号求解器仍会被训练数据外的新题型卡住；mentalgear、Lichtso 等则赞赏其可解释性和非神经网络路线的高效潜力。bwfan123 表示欣赏作者把认知原则放到 ARC 基准上实测，而非只停留在论述。

</div>

{% endraw %}
