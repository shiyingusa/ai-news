---
layout: story
lang: zh
date: 2026-12-03 06:28:33 -0500
issue: "2026-12-03"
story_id: "allenai-introduces-molmoweb-2-an-open-visual-web-agent-built-with-622a"
permalink: "/zh/2026/12/03/allenai-introduces-molmoweb-2-an-open-visual-web-agent-built-with-622a/"
title: "AllenAI 发布 MolmoWeb 2：以强化学习推进开放视觉网页智能体"
dek: "AllenAI 在 Hugging Face 博客发文，介绍 MolmoWeb 2——一款以强化学习（reinforcement learning…"
description: "AllenAI 在 Hugging Face 博客发文，介绍 MolmoWeb 2——一款以强化学习（reinforcement learning…"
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

AllenAI 在 Hugging Face 博客发文，介绍 MolmoWeb 2——一款以强化学习（reinforcement learning，让模型通过试错与奖励信号改进策略的训练方法）推进的“开放”视觉网页智能体（visual web agent，即直接读取网页画面、通过点击与输入完成操作任务的模型）。从命名看这是 MolmoWeb 系列的下一代版本，发布渠道为 AllenAI 在 Hugging Face 的官方博客。

就目前可获得的发布信息而言，博客并未披露模型参数量、基准测试成绩、权重与许可证条款，也没有给出可试用的入口或上线时间。因此可以确认的是一次官方发布与产品命名，“开放”与强化学习带来的具体能力仍待模型卡、评测数据或第三方复现来验证。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** Ai2 于 2026 年 12 月 2 日发布了 MolmoWeb 2，这是一组用强化学习训练的开放式视觉网页智能体，并公开了模型权重、训练数据和代码（allenai.org 博客、Hugging Face 博客）。据 4B 模型卡，MolmoWeb2-4B 的 bf16 权重为 9.1 GB，可在单张 16–24 GB 显存的 GPU 上运行；其许可证为 Apache 2.0（Openlux、TheHype 的报道）。
- **尚未证实：** 所有跑分都是 Ai2 自行公布的表格数据，尚无第三方独立复测——WebVoyager 上 4B 为 89.1%，落后于 27B 参数的 Fara1.5-27B 的 89.3%；9B 模型在 Online-Mind2Web 上为 66.8%，但两个数字分属不同基准，不能直接比较。另外两款模型的完整基准、公开发布时间表，以及这些成绩能否在真实网站任务中复现，现有信源都未给出说明。

</div>

## 背景

视觉网页代理（visual web agent）是一类直接「看」浏览器画面的模型：输入当前页面截图，输出下一步操作（点击、输入、滚动等），而不依赖网页的 HTML 结构或专用 API。Ai2 在介绍 MolmoWeb 2 时把难点归结为三点：代理要学会在何时动用哪项技能、如何在陌生网站上摸索导航，以及识别何时不该出手——这正是强化学习训练要针对的行为。

## 延伸阅读

- [Introducing MolmoWeb 2: Advancing open visual web agents with ...](https://huggingface.co/blog/allenai/molmoweb2)
- [Ai2 Releases MolmoWeb 2: Open Visual Web Agents Trained With ...](https://www.marktechpost.com/2026/12/02/ai2-molmoweb-2-open-visual-web-agent/)
- [MolmoWeb2-4B Release: 9.1 GB of Weights, 89.1% WebVoyager](https://www.openlux.ai/ai-news/430)
- [Introducing MolmoWeb 2: Advancing open visual web agents with ...](https://allenai.org/blog/molmoweb2)
- [MolmoWeb2: Ai2's Open Web Agent, Benchmarks and Limits](https://thehype.news/molmoweb2-open-web-agent/)

{% endraw %}
