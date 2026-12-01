---
layout: story
lang: zh
date: 2026-12-01 18:27:31 -0500
issue: "2026-12-01"
story_id: "transformers-v5-25-0-adds-amazon-ergo-support-and-makes-kernels-a-6493"
permalink: "/zh/2026/12/01/transformers-v5-25-0-adds-amazon-ergo-support-and-makes-kernels-a-6493/"
title: "Transformers v5.25.0 接入 1.1T 参数 Amazon Ergo，kernels 转为默认依赖"
dek: "Hugging Face Transformers 发布 v5.25.0，新增对 Amazon 开放权重模型 Ergo 的支持：这是一个 1.1 万亿参数的混合专家（MoE）模型，每 token 激活 550 亿参数…"
description: "Hugging Face Transformers 发布 v5.25.0，新增对 Amazon 开放权重模型 Ergo 的支持：这是一个 1.1 万亿参数的混合专家（MoE）模型，每 token 激活 550 亿参数…"
section: "ai-news"
rank: 202
edition: 2
section_rank: 2
score: 7.0
status: "Released"
source_name: "GitHub"
source_url: "https://github.com/huggingface/transformers/releases/tag/v5.25.0"
via: null
discussion_url: null
published_at: "2026-12-01T18:05:19+00:00"
tags: ["huggingface-transformers", "open-weights", "mixture-of-experts", "agentic-workflows", "model-release"]
topics: ["huggingface-transformers", "open-weights", "mixture-of-experts", "agentic-workflows", "model-release"]
order: "20261201-2-997"
image: "/assets/stories/2026-12-01/transformers-v5-25-0-adds-amazon-ergo-support-and-makes-kernels-a-6493-share.jpg"
art: "/assets/stories/2026-12-01/transformers-v5-25-0-adds-amazon-ergo-support-and-makes-kernels-a-6493.jpg"
thumb: "/assets/stories/2026-12-01/transformers-v5-25-0-adds-amazon-ergo-support-and-makes-kernels-a-6493-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g92995cf50c6103bdeea267c26aa8d424267b7e4c30afc072f10f538a33cf2a0b3f19c5851d93d3bddef59480513a116d8415d885845f08ce39809458f0520833_1280.jpg", "author": "blickpixel", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/it-server-server-cabinet-network-838379/", "provider": "Pixabay", "width": 3095, "height": 2063}
---

{% raw %}
<div class="story-lead" markdown="1">

Hugging Face Transformers 发布 v5.25.0，新增对 Amazon 开放权重模型 Ergo 的支持：这是一个 1.1 万亿参数的混合专家（MoE）模型，每 token 激活 550 亿参数，上下文窗口达 100 万 token，主打软件工程与智能体（agentic）长任务，权重放在 Hugging Face 的 Amazon-FMR/Ergo 下。同一版本还以库层面接入的方式加入了 Aleph Alpha 的 Kolibri 1.1、MiniCPM5-15B-A2.5B、Physical Intelligence 的机器人视觉-语言-动作模型 PI0.5、BharatGen 的 Param2Moe，以及 LLaVA-OneVision-1.5 和 Ovis2.5；这些是架构与权重适配，不是模型发布或评测结果。

对现有用户影响更大的是依赖变化：kernels 成为基础依赖并随 pip install transformers 自动安装，from_pretrained 默认启用（use_kernels=True），未安装 flash-attn 时传入 attn_implementation="flash_attention_2" 会回退到 Hub 上的对应 kernel，传 use_kernels=False 可恢复旧行为。该版本同时包含破坏性变更：Molmo2 的视频抽帧方式改为与 Hub 处理器一致（25 fps 下 9.72 秒视频从 19 帧变为 21 帧），图像与视频的 pooling 索引改为逐条计算，此前缓存的结果需要重新生成。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** Hugging Face Transformers v5.25.0 的发布说明列出了本版新增的模型支持，包括 Amazon Ergo（1.1 万亿总参数、每 token 激活 550 亿参数、100 万 token 上下文）、Aleph Alpha 的 Kolibri 1.1、MiniCPM5-15B-A2.5B、Physical Intelligence 的 PI0.5、BharatGen 的 Param2Moe、LLaVA-OneVision-1.5 与 Ovis2.5；同时 `kernels` 成为基础依赖并在 `from_pretrained` 中默认启用，可用 `use_kernels=False` 恢复旧行为，Molmo2 的视频采样与池化索引改动被列为破坏性变更。Amazon 官方博客与 Bedrock 模型卡也确认了 Ergo 的总参数、激活参数和开放权重属性。
- **尚未证实：** Ergo 在 DeepSWE、AutomationBench-AA、Terminal-Bench Science 0.1 等基准上的表现，以及“最快、成本最低”的说法，目前仅来自 Amazon 自身的发布材料（TechPowerUp 等媒体为转述），尚无独立评测；Transformers 发布说明正文在破坏性变更一节处被截断，完整的不兼容改动清单与实测的 kernels 加速幅度均未给出。

</div>

## 背景

Hugging Face Transformers 是这家模型托管平台维护的开源库：各家模型必须先由社区或厂商在库里实现对应的网络结构，用户才能用 `from_pretrained` 直接加载权重，所以版本说明里的"新增模型"属于库端适配，而不是模型本身的首次发布。混合专家（MoE，Mixture-of-Experts）模型每次推理只让一部分参数参与计算，因此总参数与激活参数往往相差一个数量级，读参数规模时需要分开看。按这份发布说明，Ergo 的权重已托管在 Hugging Face Hub 的 Amazon-FMR 组织下，同一版本还加入了 Aleph Alpha 的 Kolibri 1.1 以及 MiniCPM5、PI0.5 等架构。

## 为什么重要

对使用 Transformers 的开发者而言，升级到 5.25.0 后计算路径默认改变：需要复现旧结果或在特定硬件上排查精度、性能回归时，应显式传入 use_kernels=False；反过来，依赖 Flash Attention 2 的项目不必再自行编译安装 flash-attn，设置 attn_implementation="flash_attention_2" 即可在受支持的硬件上走 Hub kernel 回退。用 Molmo2 处理视频的项目则必须清空并重算缓存，因为抽帧数量和 pooling 索引的算法都变了。

## 延伸阅读

- [Introducing Amazon Ergo: A fast, cost-effective open-weights ...](https://www.aboutamazon.com/amazon-ergo)
- [Amazon Ergo-1.0 - Amazon Bedrock - docs.aws.amazon.com](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [Amazon Announces Ergo, a 1.1 Trillion Parameter Open Model](https://www.techpowerup.com/355395/amazon-announces-ergo-a-1-1-trillion-parameter-open-model)

{% endraw %}
