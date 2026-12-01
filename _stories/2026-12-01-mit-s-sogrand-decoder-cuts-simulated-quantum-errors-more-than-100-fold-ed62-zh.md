---
layout: story
lang: zh
date: 2026-12-01 06:31:43 -0500
issue: "2026-12-01"
story_id: "mit-s-sogrand-decoder-cuts-simulated-quantum-errors-more-than-100-fold-ed62"
permalink: "/zh/2026/12/01/mit-s-sogrand-decoder-cuts-simulated-quantum-errors-more-than-100-fold-ed62/"
title: "MIT与东北大学新解码器让量子纠错错误率降约两个数量级"
dek: "麻省理工学院（MIT）与东北大学的研究人员提出一种新的量子纠错解码方法，在模拟中把无法纠正的错误数量比标准基线降低两个以上数量级，同时显著加快解码速度。"
description: "麻省理工学院（MIT）与东北大学的研究人员提出一种新的量子纠错解码方法，在模拟中把无法纠正的错误数量比标准基线降低两个以上数量级，同时显著加快解码速度。"
section: "chips-compute"
rank: 22
edition: 0
section_rank: 4
score: 7.0
status: "Demonstrated"
source_name: "MIT News"
source_url: "https://news.mit.edu/2026/new-study-improves-error-correction-in-quantum-systems-1201"
via: null
discussion_url: null
published_at: "2026-12-01T05:00:00+00:00"
tags: ["quantum error correction", "quantum computing", "decoders", "MIT research", "scalability"]
topics: ["quantum-error-correction", "quantum-computing", "decoders", "mit-research", "scalability"]
order: "20261201-0-977"
image: "/assets/stories/2026-12-01/mit-s-sogrand-decoder-cuts-simulated-quantum-errors-more-than-100-fold-ed62-share.jpg"
art: "/assets/stories/2026-12-01/mit-s-sogrand-decoder-cuts-simulated-quantum-errors-more-than-100-fold-ed62.jpg"
thumb: "/assets/stories/2026-12-01/mit-s-sogrand-decoder-cuts-simulated-quantum-errors-more-than-100-fold-ed62-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gbc2f3aa78cd95b24f8af8280a4adb37e1998b5b7d2348f0074f14711a8cbee075da095bd6e2fe5def1c904a73062691aed4bf71022826f211454497522fe58ca_1280.jpg", "author": "Simon", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/keyboard-computer-keys-white-886462/", "provider": "Pixabay", "width": 4608, "height": 2592}
---

{% raw %}
<div class="story-lead" markdown="1">

麻省理工学院（MIT）与东北大学的研究人员提出一种新的量子纠错解码方法，在模拟中把无法纠正的错误数量比标准基线降低两个以上数量级，同时显著加快解码速度。该方法把原本为无线通信开发的 SOGRAND（Soft-Output Guessing Random Additive Noise Decoding，软输出猜测随机加性噪声解码）移植到量子领域：不再对每个量子比特是否出错做硬性判断，而是输出一组按可能性排序的错误模式，并在各分量码之间反复传递这些概率信息。

研究针对量子 Tanner 码，一次解码更大块的编码量子比特，从而减少迭代次数，并避开传统顺序解码容易陷入的“陷阱集”。若再叠加原本用于补救的顺序统计译码，错误率还能再降一个数量级，而新方法本身已不需要这一计算代价高昂的后处理步骤。

成果发表在《Physical Review A》，目前仅为模拟结果，作者称其“有朝一日”可能提升量子计算机的精度与可扩展性。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据麻省理工学院新闻（MIT News）报道，麻省理工学院与东北大学的研究人员在《物理评论 A》（Physical Review A）上发表论文，将原本用于无线通信的 SOGRAND 解码算法改造用于量子 Tanner 码，可一次解码更大的分量码块，并以“软输出”概率信息代替硬判决。该报道称，在模拟中该方法把无法纠正的错误数比标准基线降低了两个数量级以上，若再叠加有序统计解码（ordered statistics decoding），错误率还能再降一个数量级。
- **尚未证实：** 上述降幅全部来自模拟结果而非量子硬件演示，且由研究团队自己给出，未见独立复现或第三方测评；报道未给出绝对错误率、具体比特/码块规模、与哪些解码器对比等细节；研究者的说法是这项技术“有朝一日”可能提升量子计算的精度与可扩展性，SOGRAND 纠错芯片目前只是未来计划，没有时间表。

</div>

## 背景

量子纠错不能直接逐个检查物理量子比特——测量会破坏其量子态，因此只能读取称为“syndrome”（校验子）的间接信号，再由经典解码算法推断最可能发生了什么错误并给出纠正方案。解码速度和准确率因此成为实时纠错的关键瓶颈：传统方法按顺序对网格上的比特做硬性判断，容易被量子比特互连结构困在数学上的“trapping set”（陷阱集）里，还需要代价高昂的后处理。MIT 与东北大学团队此次把名为 SOGRAND（Soft-Output Guessing Random Additive Noise Decoding）的解码器移植到量子领域，它原本是该团队为无线通信解码开发的通用算法，特点是输出“软信息”即各错误模式的概率排序，而非一次性下定论。

## 为什么重要

对做纠错的团队来说，这条路径的价值在于解码器是软件层面的改动，不需要更换硬件：SOGRAND 的结构更通用，论文作者称其更容易适配不同硬件方案和更多种类的纠错码，因此可能先以仿真和对比基准的形式被其他研究组复现。需要注意的是，目前没有任何代码或芯片可供使用，所有“两个数量级”的改善都来自模拟中的特定基线对比，实际硬件上的噪声模型、解码延迟和资源开销尚未验证。

## 后续看点

作者表示下一步是把该方法做成专用的 SOGRAND 芯片用于量子纠错，并测试它在其他类型量子纠错码上的效果；这两项进展，以及是否有独立团队在真实硬件上复现其错误率优势，是判断该方法能否走出模拟的关键。

{% endraw %}
