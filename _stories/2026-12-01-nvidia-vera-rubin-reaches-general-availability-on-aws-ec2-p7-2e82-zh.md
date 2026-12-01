---
layout: story
lang: zh
date: 2026-12-01 18:27:31 -0500
issue: "2026-12-01"
story_id: "nvidia-vera-rubin-reaches-general-availability-on-aws-ec2-p7-2e82"
permalink: "/zh/2026/12/01/nvidia-vera-rubin-reaches-general-availability-on-aws-ec2-p7-2e82/"
title: "NVIDIA Vera Rubin 登陆 AWS，EC2 P7 实例正式可用"
dek: "NVIDIA 与 AWS 宣布，基于 NVIDIA Vera Rubin 平台（含 Vera Rubin NVL72 系统）的 Amazon EC2 P7 UltraServers 与 P7-Rubin 实例已正式可用（general…"
description: "NVIDIA 与 AWS 宣布，基于 NVIDIA Vera Rubin 平台（含 Vera Rubin NVL72 系统）的 Amazon EC2 P7 UltraServers 与 P7-Rubin 实例已正式可用（general…"
section: "chips-compute"
rank: 211
edition: 2
section_rank: 1
score: 7.0
status: "Available"
source_name: "NVIDIA Blog"
source_url: "https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/"
via: null
discussion_url: null
published_at: "2026-12-01T18:00:22+00:00"
tags: ["NVIDIA Vera Rubin", "AWS EC2", "AI accelerators", "cloud AI capacity", "agentic AI"]
topics: ["nvidia-vera-rubin", "aws-ec2", "ai-accelerators", "cloud-ai-capacity", "agentic-ai"]
order: "20261201-2-988"
image: "/assets/stories/2026-12-01/nvidia-vera-rubin-reaches-general-availability-on-aws-ec2-p7-2e82-share.jpg"
art: "/assets/stories/2026-12-01/nvidia-vera-rubin-reaches-general-availability-on-aws-ec2-p7-2e82.jpg"
thumb: "/assets/stories/2026-12-01/nvidia-vera-rubin-reaches-general-availability-on-aws-ec2-p7-2e82-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g5df425c32a4c014626fcb55f978fb9a1c3c16e88d6bcde2a6d462236750da168212b29add2df5f5f5dfa706f10d90f6febe274ccf651443f6993fe8a32713a19_1280.jpg", "author": "blickpixel", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/switch-it-server-server-cabinet-838385/", "provider": "Pixabay", "width": 2400, "height": 1735}
---

{% raw %}
<div class="story-lead" markdown="1">

NVIDIA 与 AWS 宣布，基于 NVIDIA Vera Rubin 平台（含 Vera Rubin NVL72 系统）的 Amazon EC2 P7 UltraServers 与 P7-Rubin 实例已正式可用（general availability），AWS 客户可通过现有 AWS 服务和运维工具使用这一代加速计算平台，用于模型训练、推理与 agentic AI（智能体式 AI）负载。NVIDIA 称，P7-VeraRubin UltraServers 的 GPU 算力是上一代 P6e-GB300 UltraServers 的 2.3 倍，面向数万亿参数级混合专家（MoE）模型与长上下文推理模型的部署；P7-Rubin 实例算力为上一代 P6-B300 实例的 2.6 倍，支持约 1 万亿参数以内模型的中大规模训练与推理。

软件层面，SageMaker HyperPod Inference 上月已支持 NVIDIA Dynamo 分布式推理，Nemotron 3.5 Super VL 通过 SageMaker JumpStart 提供，AWS 新发布的开放权重模型 Amazon Ergo 可在 NVIDIA GPU 实例上运行，NVIDIA 称其初步基准在 Vera Rubin 上相比 GB300 有 10 倍的高交互性能提升。这些功能均来自 NVIDIA 官方博客，文中未给出价格、可用区域、出货或部署容量数据。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** NVIDIA 在 AWS re:Invent 上宣布，基于 Vera Rubin 平台的 Amazon EC2 P7-VeraRubin UltraServers 与 P7-Rubin 实例已正式可用；NVIDIA 称 P7-VeraRubin UltraServer 的 GPU 算力是上一代 P6e-GB300 UltraServer 的 2.3 倍，P7-Rubin 是 P6-B300 的 2.6 倍，P7-Rubin 可支持约 1 万亿参数规模的模型训练与推理。这些数据均出自 NVIDIA 自己的对比，另有俄语和土耳其语媒体报道复述了同一批数字与实例名称。
- **尚未证实：** 新实例的价格、开放区域、可售容量与配额均未披露；2.3 倍、2.6 倍以及 Nemotron/Ergo 在 Vera Rubin 上“10 倍性能”的说法都是厂商自测，没有第三方基准验证；Vera CPU 基础设施只是“正在推进”接入 AWS，尚无时间表；此前公布的 2027-2028 年在 AWS 部署 200 万块 GPU 仍是计划而非已交付。

</div>

## 背景

Vera Rubin 是 NVIDIA 面向数据中心的新一代加速平台，AWS 上一代对应产品是 P6e-GB300 UltraServers 和 P6-B300 实例。AI Daily Radar 11 月 17 日的日报曾报道，NVIDIA 在 MLPerf Training v6.1 首次提交 Vera Rubin 成绩，称 NVL72 每 GPU 性能最高为 GB300 NVL72 的 2 倍，并在 DeepSeek-V3 上从 256 个 GPU 扩展到 1,024 个 GPU 时保持约 97% 的扩展效率；当时是基准测试结果，现在该平台通过 EC2 P7 进入一般可用。

## 为什么重要

对需要服务数万亿参数 MoE 模型或长上下文推理的团队来说，P7-VeraRubin UltraServers 把新硬件放进了他们已在使用的 AWS 账户、区域与运维工具链中，迁移时不必重建调度和监控体系；但 NVIDIA 只公布了相对上一代的算力倍数，没有价格、可用区域和单位 token 成本，因此在做成本对比前无法判断 2.3 倍算力是否带来同等的性价比提升，采购方应先把这些数字要到手。

## 后续看点

关注 AWS 是否公布 P7-VeraRubin 与 P7-Rubin 实例的具体定价和可用区域，以及 NVIDIA Vera CPU 基础设施在 AWS 上线的官方时间表。第三方基准测试（尤其是 Amazon Ergo 在 Vera Rubin 上“10 倍”这一 NVIDIA 自测数据）是否被独立复现同样值得跟踪。

## 延伸阅读

- [2026-11-17 — NVIDIA's Vera Rubin tops MLPerf Training v6.1 and agentic Endpoints in debut](https://blogs.nvidia.com/blog/mlperf-training-endpoints-vera-rubin/)
- [AWS открыла доступ к серверам Vera Rubin | CISOCLUB | Дзен](https://dzen.ru/a/aw8jjyaAsBK9TtG1)
- [NVIDIA Vera Rubin AWS EC 2 P 7 ’de kullanıma açıldı · 3dsınıfı](https://3dsinifi.com/haber/nvidia-vera-rubin-aws-ec2de-acildi-p7-sistemlerinde-gpu)

{% endraw %}
