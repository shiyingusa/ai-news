---
layout: story
lang: zh
date: 2026-12-01 06:31:43 -0500
issue: "2026-12-01"
story_id: "samsung-to-detail-500-plus-layer-nand-with-1-5tb-dies-at-february-isscc-42af"
permalink: "/zh/2026/12/01/samsung-to-detail-500-plus-layer-nand-with-1-5tb-dies-at-february-isscc-42af/"
title: "三星将于2月ISSCC公布500层以上NAND：单die 1.5Tb"
dek: "三星计划在明年2月的ISSCC 2027（国际固态电路会议）第30场会议上公布其500层以上V-NAND的细节：单die容量从上一代V10的1Tb提升至1.5Tb（TLC，即每单元存3比特），位密度42 Gb/mm²…"
description: "三星计划在明年2月的ISSCC 2027（国际固态电路会议）第30场会议上公布其500层以上V-NAND的细节：单die容量从上一代V10的1Tb提升至1.5Tb（TLC，即每单元存3比特），位密度42 Gb/mm²…"
section: "chips-compute"
rank: 21
edition: 0
section_rank: 3
score: 7.0
status: "Planned"
source_name: "Tom's Hardware"
source_url: "https://www.tomshardware.com/pc-components/ssds/samsung-to-reveal-500-plus-layer-nand-with-1-5tb-per-die-in-february-50-percent-more-capacity-per-chip-and-21-percent-faster-i-o-than-its-400-plus-layer-design"
via: null
discussion_url: null
published_at: "2026-11-30T12:30:00+00:00"
tags: ["NAND flash", "Samsung", "ISSCC", "memory density", "semiconductor manufacturing"]
topics: ["nand-flash", "samsung", "isscc", "memory-density", "semiconductor-manufacturing"]
order: "20261201-0-978"
image: "/assets/stories/2026-12-01/samsung-to-detail-500-plus-layer-nand-with-1-5tb-dies-at-february-isscc-42af-share.jpg"
art: "/assets/stories/2026-12-01/samsung-to-detail-500-plus-layer-nand-with-1-5tb-dies-at-february-isscc-42af.jpg"
thumb: "/assets/stories/2026-12-01/samsung-to-detail-500-plus-layer-nand-with-1-5tb-dies-at-february-isscc-42af-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g3baf5c4c0c73387cfd6b5fe701f8bb9c8a6021171640c9bdad5db78df74f8f427fb3b8af034e10ee758dac87144895da1a505ed52cbc86bf484aa78fdc1514cb_1280.jpg", "author": "aleksaseverina", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/wafer-rolls-food-dessert-cooking-3390181/", "provider": "Pixabay", "width": 4957, "height": 3305}
---

{% raw %}
<div class="story-lead" markdown="1">

三星计划在明年2月的ISSCC 2027（国际固态电路会议）第30场会议上公布其500层以上V-NAND的细节：单die容量从上一代V10的1Tb提升至1.5Tb（TLC，即每单元存3比特），位密度42 Gb/mm²，I/O速率6.8 Gb/s每引脚，较V10论文的5.6 Gb/s快约21%。据Tom's Hardware援引会议议程与《首尔经济日报》，该闪存每die写入吞吐最高290 MB/s，比V8快约77%，并沿用V10的晶圆对晶圆混合键合（WF-Bonding，把CMOS逻辑与闪存阵列分开制造后再贴合）。

消费级SSD封装通常最多放16颗die，换用新芯片后单封装容量将从2TB升到3TB。上述数字来自会议论文标题与厂商提交资料，并非独立实测，目前也没有对应的量产产品。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据Tom's Hardware援引的ISSCC 2027议程，第30场会议列出三星论文，标题含500层以上、1.5Tb TLC die、42 Gb/mm²与6.8 Gb/s每引脚；同场还有SK海力士375层1Tb、Kioxia 128Gb SLC与Solidigm 240层2.5Tb PLC。
- **尚未证实：** 实际性能、功耗与良率均无独立测量，论文要到2月才发表；报道提到三星今年已试产包括576层在内的多款芯片、良率约30%，这一数字并非出自三星公开确认；量产时间和最终产品形态同样未定。

</div>

## 背景

3D NAND 通过把存储单元垂直堆叠来提升密度：层数越多、单颗 die 的容量越大，同一封装内可容纳的数据量就越高——消费级 SSD 的一个闪存封装通常最多放 16 颗 die。三星的上一代 V10 是在 2025 年 ISSCC 上以论文形式公布的 400 多层 TLC 方案，密度 28 Gb/mm²、接口 5.6 Gb/s per pin；再往前一代 V9 为 280 层，且没有采用晶圆键合。此次 500+ 层方案沿用 V10 引入的晶圆对晶圆键合（CMOS 逻辑电路与闪存阵列分开制造再贴合），这也是其层数与位密度能同时抬升的前提。

## 为什么重要

对SSD厂商来说，单die从1Tb升到1.5Tb意味着同样的16 die封装可做到3TB而不是2TB，不必增加封装内die数量就能提高容量，同时每die写入吞吐的提升也有助于维持性能。但采购与选型决策不宜以此为依据：Tom's Hardware提醒闪存论文常与实际产品不符，V10论文写的是5.6 Gb/s，三星后来的官方表述却是“超过4.8Gbps”，对应的PCIe Gen7 SSD预计要到2028年。

## 后续看点

2月ISSCC 2027第30场会议上三星论文的正式发表，以及三星是否同时给出量产时间表——报道称其V11产品最早可能在明年面世。

{% endraw %}
