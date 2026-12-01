---
layout: story
lang: zh
date: 2026-12-01 06:31:43 -0500
issue: "2026-12-01"
story_id: "nvidia-claims-groq-3-lpx-speeds-quantum-error-correction-decoding-8a04"
permalink: "/zh/2026/12/01/nvidia-claims-groq-3-lpx-speeds-quantum-error-correction-decoding-8a04/"
title: "NVIDIA称Groq 3 LPX量子纠错解码提速近14倍"
dek: "NVIDIA 在 12 月 1 日的官方博客中称，其原本用于推理的 Groq 3 LPX 系统首次被用于量子纠错解码，在运行这类关键算法时实现最高 5 倍准确率和近 14 倍速度提升…"
description: "NVIDIA 在 12 月 1 日的官方博客中称，其原本用于推理的 Groq 3 LPX 系统首次被用于量子纠错解码，在运行这类关键算法时实现最高 5 倍准确率和近 14 倍速度提升…"
section: "chips-compute"
rank: 19
edition: 0
section_rank: 1
score: 7.0
status: "Demonstrated"
source_name: "NVIDIA Blog"
source_url: "https://blogs.nvidia.com/blog/us-quantum-groq-3-lpx-error-correction/"
via: null
discussion_url: null
published_at: "2026-12-01T10:00:02+00:00"
tags: ["quantum error correction", "NVIDIA Groq 3 LPX", "quantum computing", "decoding accelerators", "inference hardware"]
topics: ["quantum-error-correction", "nvidia-groq-3-lpx", "quantum-computing", "decoding-accelerators", "inference-hardware"]
order: "20261201-0-980"
image: "/assets/stories/2026-12-01/nvidia-claims-groq-3-lpx-speeds-quantum-error-correction-decoding-8a04-share.jpg"
art: "/assets/stories/2026-12-01/nvidia-claims-groq-3-lpx-speeds-quantum-error-correction-decoding-8a04.jpg"
thumb: "/assets/stories/2026-12-01/nvidia-claims-groq-3-lpx-speeds-quantum-error-correction-decoding-8a04-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g52e86379a554787eba4b2b7344204d657dc36ac8f2355c22cbd40918064924c42bd0ba4b16ead5f65135b7dfa4837f54fba6b1d0b6cd8db0a42603947ef3de36_1280.jpg", "author": "TheDigitalArtist", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/quantum-computer-processor-computer-3679893/", "provider": "Pixabay", "width": 3500, "height": 1969}
---

{% raw %}
<div class="story-lead" markdown="1">

NVIDIA 在 12 月 1 日的官方博客中称，其原本用于推理的 Groq 3 LPX 系统首次被用于量子纠错解码，在运行这类关键算法时实现最高 5 倍准确率和近 14 倍速度提升，并称可把运行有分量的量子应用所需的物理量子比特数减少 20% 以上。公司研究称，这一方案面向需要数万至数百万个含噪物理量子比特的容错量子计算机，解码精度与低延迟正是该领域的核心瓶颈；LPX 采用 MGX 机架架构，可通过 NVQLink 与其他加速计算设备集成。

这些数字来自 NVIDIA 自家研究，尚无独立验证或完整基准方法披露。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 英伟达在自家官方博客中称，其最初为推理设计的 Groq 3 LPX 系统首次被用于量子纠错解码，在运行关键解码算法时取得最高 5 倍准确率提升和接近 14 倍速度提升，并称可把运行有实际意义的量子应用所需的物理量子比特数量减少 20% 以上；相关配套还包括 CUDA-Q QEC 中的 TCBP-JOBS 解码加速、GPU 加速的 Relay-BP 解码器，以及 Quantum Machines 的 OPX1000 控制器通过 NVQLink 接入 CUDA-Q QEC 解码器。
- **尚未证实：** 所有性能数字（5 倍、14 倍、20%）均来自英伟达单方表述，博客没有披露基准测试方法、对照基线、纠错码类型与量子比特规模，也没有第三方独立复现或同行评审；LPX 用于量子纠错的商用时间、价格与可获得的配置未提及；“减少 20% 物理量子比特”与美国政府 Quantum Genesis 2028 目标之间的因果联系仅为英伟达的表述。

</div>

## 背景

量子纠错的基本做法是把多个物理量子比特编码成一个“逻辑量子比特”，系统需要不断测量这些物理量子比特的状态（即“综合征”），再由解码算法实时判断是否出错并给出纠正方案。当物理量子比特扩展到数万乃至数百万个时，解码的准确率和延迟就成了能否运行有用量子应用的主要瓶颈。美国能源部于 2026 年 6 月 23 日启动 Quantum Genesis 计划，其目标之一是到 2028 年展示逻辑量子比特数量达到数百个的容错量子系统，因此解码环节的效率直接影响这一时间表。

## 为什么重要

对量子硬件团队而言，最直接的后果是纠错解码可能从专用控制硬件转向可编程的推理加速器：同一套 LPX 可通过软件适配不同纠错码，减少为每种新码定制硬件的成本，并通过 NVQLink 接入现有加速计算栈。不过，20% 的量子比特节省和 5 倍、近 14 倍的提升都来自 NVIDIA 自家研究，团队在采购或架构选型前应要求可复现的基准方法、延迟数据和与自身噪声模型匹配的测试结果。

## 后续看点

后续可关注第三方研究团队能否在公开解码任务上复现 5 倍准确率和近 14 倍速度，以及 Infleqtion 的 Sqale 中性原子量子计算机接入 NVAQC 的 GB200 NVL72 后，是否公布经 NVQLink 实现的实时纠错延迟数据。

## 延伸阅读

- [Energy Department Announces Initiative to... | Department of Energy](https://www.energy.gov/science/articles/energy-department-announces-initiative-create-and-deploy-worlds-first)
- [Quantum Genesis Mission | Department of Energy (DOE)](https://everglade.com/doe-sets-2028-deadline-for-fault-tolerance-quantum-computing-under-new-genesis-mission/)

{% endraw %}
