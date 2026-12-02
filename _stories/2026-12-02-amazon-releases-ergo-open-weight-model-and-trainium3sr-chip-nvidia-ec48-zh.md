---
layout: story
lang: zh
date: 2026-12-02 06:33:23 -0500
issue: "2026-12-02"
story_id: "amazon-releases-ergo-open-weight-model-and-trainium3sr-chip-nvidia-ec48"
permalink: "/zh/2026/12/02/amazon-releases-ergo-open-weight-model-and-trainium3sr-chip-nvidia-ec48/"
title: "英伟达与SpaceX开发Kyber Galaxy太空计算平台，2027年发射"
dek: "英伟达宣布与 SpaceX 合作，基于 Vera Rubin NVL72 系统开发名为 Kyber Galaxy 的太空计算基础设施，计划 2027 年通过 SpaceX 火箭发射，集成至 SpaceX 卫星并部署在近地轨道。"
description: "英伟达宣布与 SpaceX 合作，基于 Vera Rubin NVL72 系统开发名为 Kyber Galaxy 的太空计算基础设施，计划 2027 年通过 SpaceX 火箭发射，集成至 SpaceX 卫星并部署在近地轨道。"
section: "ai-news"
rank: 11
edition: 0
section_rank: 11
score: 7.0
status: "Released"
source_name: "GeekPark (极客公园)"
source_url: "http://www.geekpark.net/news/374758"
via: null
discussion_url: null
published_at: "2026-12-02T00:26:51+00:00"
tags: ["NVIDIA", "Amazon", "open-weight models", "AI infrastructure", "space computing"]
topics: ["nvidia", "amazon", "open-weight-models", "ai-infrastructure", "space-computing"]
order: "20261202-0-988"
image: "/assets/stories/2026-12-02/amazon-releases-ergo-open-weight-model-and-trainium3sr-chip-nvidia-ec48-share.jpg"
art: "/assets/stories/2026-12-02/amazon-releases-ergo-open-weight-model-and-trainium3sr-chip-nvidia-ec48.jpg"
thumb: "/assets/stories/2026-12-02/amazon-releases-ergo-open-weight-model-and-trainium3sr-chip-nvidia-ec48-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g7abfed50ca1078fe4aa5f3d90a268e6d1a3c58547ff3bc22690e61fff4316e5a8a2497f3dfa9374fbb6c85784de8e1e8a34aeab3637100a213812cb2db32bb18_1280.jpg", "author": "blickpixel", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/switch-it-server-server-cabinet-838385/", "provider": "Pixabay", "width": 2400, "height": 1735}
---

{% raw %}
<div class="story-lead" markdown="1">

英伟达宣布与 SpaceX 合作，基于 Vera Rubin NVL72 系统开发名为 Kyber Galaxy 的太空计算基础设施，计划 2027 年通过 SpaceX 火箭发射，集成至 SpaceX 卫星并部署在近地轨道。该系统搭载 Rubin GPU 和 36 颗 Vera CPU，通过 NVLink 互联，采用无缆线紧凑设计、太阳能供电，并具备抗辐射及单粒子翻转恢复能力。

亚马逊则发布开放权重模型 Ergo，面向智能体编程及专业办公，运行于自研 Trainium3 时每秒生成超过 400 个 Token，Trainium3SR 高速方案可达每秒 2200 个；权重可在 Hugging Face 免费下载并商业化使用，Bedrock 定价为每百万 Token 输入 1 美元、输出 3 美元。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 英伟达官方新闻稿宣布与 SpaceX 合作推出 Kyber Galaxy，即经过太空适配的 Vera Rubin NVL72 计算平台，用于轨道 AI 数据中心（tool-1-1、tool-1-3）；亚马逊官网与 CNBC 证实开放权重模型 Ergo 在 Bedrock 上由 Trainium 3 承载，输出速度超过每秒 400 token，定价为每百万输入 token 1 美元、每百万输出 token 3 美元，权重可从 Hugging Face 下载（tool-2-3、tool-2-1）。
- **尚未证实：** 2027 年发射、轨道数据中心集成进 SpaceX 卫星、抗辐射与单粒子翻转恢复能力，以及 Trainium3SR 方案下每秒 2200 token，目前只见于公司说法和极客公园转述的 IT 之家、财联社报道，既没有独立测试数据，也没有一手发布链接；Ergo 在七项编程基准中「美国开放权重模型第一」的说法同样来自公司自述。

</div>

## 背景

围绕太空算力的布局此前已分两步展开。11 月 29 日的日报曾报道，美国联邦通信委员会（FCC）批准了 SpaceX 的「Starmind」轨道数据中心星座申请，授权其部署最多 100 万个轨道算力模块；但当时这仍是一份长期计划：尚无在轨算力硬件，首颗算力卫星预计要到 2033 年前才发射。12 月 1 日的日报则记录了英伟达在华盛顿特区 GTC 大会上公布为外太空环境设计的数据中心计算机，当时未披露芯片型号、算力指标与上市时间。此次 Kyber Galaxy 把这两条线并到一起，给出了 Vera Rubin NVL72 的具体配置与 2027 年的发射目标。

## 为什么重要

对开发者而言，Ergo 的权重可在 Hugging Face 下载并用于商业化，Bedrock 上每百万 Token 输入 1 美元、输出 3 美元的定价，让企业能在自研 Trainium3 上评估一个可下载、可商用的开放权重选项。

## 后续看点

可关注 2027 年 SpaceX 火箭发射 Kyber Galaxy 的时间表，以及 Ergo 在 Amazon Bedrock 的实际可用范围和 Trainium3SR 的独立吞吐测试结果。

## 延伸阅读

- [Nvidia NewsroomNVIDIA Launches Vera Rubin NVL72 Space ...](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)
- [Nvidia Debuts Computing Platform for Space, Working With SpaceX](https://www.satellitetoday.com/technology/2026/12/01/nvidia-debuts-computing-platform-for-space-working-with-spacex/)
- [AWS releases open - weight Ergo AI model after China crackdown...](https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html)
- [Introducing Amazon Ergo : A fast, cost-effective open - weights model](https://www.aboutamazon.com/amazon-ergo)
- [2026-11-29 — FCC 批准 SpaceX 百万颗卫星轨道数据中心计划](https://www.tomshardware.com/tech-industry/space/fcc-approves-elon-musks-1-million-satellite-starmind-orbital-data-center-plan-first-747-sized-compute-unit-due-by-2033-despite-kessler-syndrome-fears)
- [2026-12-01 — 英伟达在华盛顿 GTC 发布太空级 AI 服务器，并与富士康达成休斯敦代工协议](https://www.techmeme.com/261201/p9#a261201p9)

{% endraw %}
