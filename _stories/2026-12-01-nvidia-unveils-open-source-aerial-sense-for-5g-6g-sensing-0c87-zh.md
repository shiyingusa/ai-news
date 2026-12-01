---
layout: story
lang: zh
date: 2026-12-01 06:31:43 -0500
issue: "2026-12-01"
story_id: "nvidia-unveils-open-source-aerial-sense-for-5g-6g-sensing-0c87"
permalink: "/zh/2026/12/01/nvidia-unveils-open-source-aerial-sense-for-5g-6g-sensing-0c87/"
title: "NVIDIA 开源 Aerial Sense：用 5G/6G 信号感知物体"
dek: "NVIDIA 在 GTC 华盛顿站宣布开源 Aerial Sense，这是一套包含软件、开发者工具、数据集和示例应用的软件组合，可从 5G 信号（未来扩展到 6G）中提取感知信息，实现目标检测、跟踪与定位，无需专用雷达硬件。"
description: "NVIDIA 在 GTC 华盛顿站宣布开源 Aerial Sense，这是一套包含软件、开发者工具、数据集和示例应用的软件组合，可从 5G 信号（未来扩展到 6G）中提取感知信息，实现目标检测、跟踪与定位，无需专用雷达硬件。"
section: "ai-news"
rank: 10
edition: 0
section_rank: 10
score: 7.0
status: "Released"
source_name: "NVIDIA Blog"
source_url: "https://blogs.nvidia.com/blog/wireless-networks-physical-ai/"
via: null
discussion_url: null
published_at: "2026-12-01T10:00:52+00:00"
tags: ["NVIDIA", "physical AI", "wireless sensing", "5G/6G", "open source"]
topics: ["nvidia", "physical-ai", "wireless-sensing", "5g-6g", "open-source"]
order: "20261201-0-989"
image: "/assets/stories/2026-12-01/nvidia-unveils-open-source-aerial-sense-for-5g-6g-sensing-0c87-share.jpg"
art: "/assets/stories/2026-12-01/nvidia-unveils-open-source-aerial-sense-for-5g-6g-sensing-0c87.jpg"
thumb: "/assets/stories/2026-12-01/nvidia-unveils-open-source-aerial-sense-for-5g-6g-sensing-0c87-640.jpg"
photo_credit: {"url": "https://thumb.wikimedia.org/wikipedia/commons/thumb/4/48/Cellular_5G_Equipment_-_Cell_Tower_Antennas.jpg/1920px-Cellular_5G_Equipment_-_Cell_Tower_Antennas.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail", "author": "Tony Webster", "licence": "CC BY 2.0", "licence_url": "https://creativecommons.org/licenses/by/2.0", "source_url": "https://commons.wikimedia.org/wiki/File:Cellular_5G_Equipment_-_Cell_Tower_Antennas.jpg", "provider": "Wikimedia Commons", "width": 7829, "height": 5222}
---

{% raw %}
<div class="story-lead" markdown="1">

NVIDIA 在 GTC 华盛顿站宣布开源 Aerial Sense，这是一套包含软件、开发者工具、数据集和示例应用的软件组合，可从 5G 信号（未来扩展到 6G）中提取感知信息，实现目标检测、跟踪与定位，无需专用雷达硬件。NVIDIA 称，借助包括 Neural MTI（用于检测与跟踪移动目标）在内的 AI 方法，其检测精度比未加速的「通信与感知融合」方案最高提升 1.4 倍；但这是厂商自估，博客未说明测试条件与基线细节。

NVIDIA 表示开发者即日起可用这套软件、工具、数据集和示例应用开始构建，但未披露开源许可证类型或代码仓库地址。同步公布的多为试点：Booz Allen 在 10 个政府现场（含 3 次安全演习）试验在同一平台上运行 5G、感知与加速计算的共享 AI-RAN；T-Mobile、诺基亚与 Vaidio 在洛杉矶银河队主场用摄像头配合 Aerial RAN Computer 做停车位与应急车道管理。

此外，东北大学与 NVIDIA 计划共建 AI 原生 6G 超算测试床 Colosseum 2.0，预计头三年服务最多 3000 名研究者。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** NVIDIA 官方博客宣布开源 Aerial Sense，包含软件、开发者工具、数据集和示例应用，用于从 5G/未来 6G 信号中检测、跟踪和定位目标，并称开发者即日起可以开始构建；Booz Allen、DeepSig、Unikie、WNC、VIAVI 及 T-Mobile/诺基亚/Vaidio、Serve Robotics、Highway 9 Networks、东北大学等合作方与试点场景均由 NVIDIA 自行公布。
- **尚未证实：** 1.4 倍检测精度提升仅为 NVIDIA 的估计，缺少测试环境、对比基线与第三方复现；开源许可证、代码托管位置、硬件与频段门槛、是否已在真实商用网络中验证，博客均未说明；各试点（10 个政府现场、球场停车、汽车工厂机器人）尚无独立的效果数据。

</div>

## 背景

5G/6G 信号在传输数据之外，其反射回波也能反映环境中物体的位置与移动，这类能力通常被称为“通感一体”（ISAC）。NVIDIA 此前已通过 Aerial 软件框架推动把 5G 基带处理放到 GPU 上运行，形成所谓 AI-RAN，即同一套加速平台既承载无线接入网又运行 AI 推理；Aerial Sense 把这条路线延伸到感知层，用 Neural MTI 等 AI 方法替代传统动目标指示处理，从既有信号中提取探测与跟踪信息，而无需另装雷达。

## 为什么重要

对想做无线感知的开发者，这意味着不必自建雷达阵列，就能用现有 5G 网络的信号做检测与跟踪原型；但实际门槛在于算力与测试：软件依赖 NVIDIA Aerial RAN Computer 一类 GPU 加速平台，且需借助 VIAVI 的信道仿真、城市级网络模拟等手段验证设计，短期内在商用网络中大规模部署，仍取决于各试点能否拿出可复核的精度数据。

## 后续看点

关注 Colosseum 2.0 测试床的开工与上线时间，以及 Booz Allen 在 10 个政府站点、洛杉矶银河队主场停车这两处试点是否公布可复核的检测精度与误报数据。

{% endraw %}
