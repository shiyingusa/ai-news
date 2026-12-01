---
layout: story
lang: zh
date: 2026-12-01 06:31:43 -0500
issue: "2026-12-01"
story_id: "glm-5-4-brings-loop-transformer-to-750b-flagship-geekpark-reports-fa82"
permalink: "/zh/2026/12/01/glm-5-4-brings-loop-transformer-to-750b-flagship-geekpark-reports-fa82/"
title: "智谱 GLM-5.4 实测：750B 基座首用 Loop Transformer"
dek: "智谱发布新一代旗舰大模型 GLM-5.4，首次在 750B 级基座上落地 Loop Transformer 架构：参数量不增加，而是让基座中的 28 层网络对信息做两轮循环推演，第一轮完成理解与框架搭建，第二轮做细化、纠错与逻辑对齐…"
description: "智谱发布新一代旗舰大模型 GLM-5.4，首次在 750B 级基座上落地 Loop Transformer 架构：参数量不增加，而是让基座中的 28 层网络对信息做两轮循环推演，第一轮完成理解与框架搭建，第二轮做细化、纠错与逻辑对齐…"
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

智谱发布新一代旗舰大模型 GLM-5.4，首次在 750B 级基座上落地 Loop Transformer 架构：参数量不增加，而是让基座中的 28 层网络对信息做两轮循环推演，第一轮完成理解与框架搭建，第二轮做细化、纠错与逻辑对齐，以此加深等效计算深度。极客公园的实测显示，在应县木塔 3D 复刻这类长链条任务上，GLM-5.4 的拆解比上一代 GLM-5.3 更细，并补上了原生视觉能力；但在短交互场景中，页面出现持续倾斜抖动，次日部署反复失败，模型也容易陷入过长的循环思考，这些问题在提出后较快得到修复。

文章称 GLM-5.4 是在已预训练的 750B 成熟基座上改造，并非从头训练，仅做两轮循环是效果与成本的平衡点；增加循环次数是否仍有收益、方案能否平移到更大基座，目前均无结论。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 极客公园的实测文章与智谱公众号的发布信息（经 AIHOT 收录，标注为 11 月 23 日发布）相互印证，GLM-5.4 是智谱新发布的旗舰模型，也是首个在 750B 级基座上实际应用 Loop Transformer 的模型：它并非从头训练，而是在已完成预训练的基座上，让其中 28 层网络对信息做两轮循环推演，在不增加参数的前提下加深等效计算深度；智谱称其为当前基座的收官之作、下一代更大基座的技术前哨。
- **尚未证实：** 所谓“750B 参数达到 2T–3T 级能力”的说法来自厂商介绍和第三方博客（DataCamp、YouTube 评测），目前没有可核验的独立基准结果；实测中出现的“长任务拆解更细、但交互抖动和部署反复失败”只是极客公园一次复刻测试中的观察，智谱未对此回应；报道也没有给出价格、开放方式与可用范围，并明确表示增加循环次数是否持续收益、这套方法能否平移到更大基座，目前均无结论。

</div>

## 背景

传统 Transformer 是线性单程处理：输入从第一层逐层向后传递，走完全部层就输出结果；Loop 架构则让同一批网络层对信息做多轮推演，从而在不增加参数的情况下加深等效计算深度。这一思路在学术论文和小参数模型上已有三四年验证，但此前未在 750B 级旗舰商用模型上落地。AI Daily Radar 11 月 23 日的日报曾报道智谱发布 GLM-5.4：28 层各执行两遍、总参数 7500 亿，官方称可对标 2 万亿至 3 万亿参数级模型，但当时公开基准只来自一个 300 亿参数的测试用小模型，7500 亿正式模型尚无自家跑分，且该模型不在常规 API 套餐中，需通过 Coding Plan 获取。本次实测补充的正是这一缺口下的真实使用表现。

## 为什么重要

对以 Coding 和 Agent 工具调用为主的重度开发者，按文章说法，Loop 带来的参数效率提升意味着在代码、逻辑推导这类强链条任务上，可用更少算力获得接近更大模型的任务稳定性；但同一套架构在短交互、需要频繁切换的页面上表现出抖动和部署不稳，选型时应把长链路任务与交互型前端分开评估，后者需自行压测验证。

## 后续看点

智谱已明确 GLM-5.4 是当前基座的收官之作、也是下一代更大基座的技术前哨，可关注新基座发布时 Loop 架构能否在更大参数规模上复现同样的效率收益。

## 延伸阅读

- [智 谱 发 布 GLM - 5 . 4 旗舰模型，采用循环 Transformer 架构 · AIHOT](https://aihot.news/story/fc5a905b-54af-4de4-9c7c-a366a60a9f84)
- [GLM - 5 . 4 : Как петлевой трансформатор Z.ai, по... - YouTube](https://www.youtube.com/watch?v=UAStEBPhs9M)
- [GLM - 5 . 4 : Z.ai's First Loop Transformer and the Push... | DataCamp](https://www.datacamp.com/blog/glm-5-4)
- [2026-11-23 — 智谱发布 GLM-5.4：首个 Loop Transformer，28 层各跑两遍](https://z.ai/blog/glm-5.4)

{% endraw %}
