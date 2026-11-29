---
layout: story
lang: zh
date: 2026-11-29 06:24:53 -0500
issue: "2026-11-29"
story_id: "360-and-peking-university-s-scf-rkl-merges-models-by-swapping-5-43-of-38e3"
permalink: "/zh/2026/11/29/360-and-peking-university-s-scf-rkl-merges-models-by-swapping-5-43-of-38e3/"
title: "360与北大提出SCF-RKL，仅替换5.43%参数融合模型能力"
dek: "360智脑孙林团队与北京大学杨仝团队（北大-360大模型联合实验室）提出稀疏互补融合方法SCF-RKL：保留锚点模型的大部分权重，只从互补模型中挑选少量参数进行替换；据称替换参数比例约为5.43%…"
description: "360智脑孙林团队与北京大学杨仝团队（北大-360大模型联合实验室）提出稀疏互补融合方法SCF-RKL：保留锚点模型的大部分权重，只从互补模型中挑选少量参数进行替换；据称替换参数比例约为5.43%…"
section: "ai-news"
rank: 4
edition: 0
section_rank: 4
score: 7.0
status: "Demonstrated"
source_name: "QbitAI (量子位)"
source_url: "https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&mid=2247949614&idx=3&sn=ae83524ba1b3e762e320080938cd7e81"
via: null
discussion_url: null
published_at: "2026-11-28T12:40:00+00:00"
tags: ["model merging", "parameter-efficient tuning", "AI research", "NeurIPS", "model composition"]
topics: ["model-merging", "parameter-efficient-tuning", "ai-research", "neurips", "model-composition"]
order: "20261129-0-995"
image: "/assets/stories/2026-11-29/360-and-peking-university-s-scf-rkl-merges-models-by-swapping-5-43-of-38e3-share.jpg"
art: "/assets/stories/2026-11-29/360-and-peking-university-s-scf-rkl-merges-models-by-swapping-5-43-of-38e3.jpg"
thumb: "/assets/stories/2026-11-29/360-and-peking-university-s-scf-rkl-merges-models-by-swapping-5-43-of-38e3-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g16f49156ba5dd153bb39d073aabaaa7667f46035136809b92df37604061f381abfd11007ca01b497498683cbc3260088553e80b1db3f7771d73784876ea4360a_1280.jpg", "author": "blickpixel", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/it-server-server-cabinet-network-838379/", "provider": "Pixabay", "width": 3095, "height": 2063}
---

{% raw %}
<div class="story-lead" markdown="1">

360智脑孙林团队与北京大学杨仝团队（北大-360大模型联合实验室）提出稀疏互补融合方法SCF-RKL：保留锚点模型的大部分权重，只从互补模型中挑选少量参数进行替换；据称替换参数比例约为5.43%，融合过程不需要训练数据、模型采样或梯度更新。团队在GSM8K上报告，部分合并基线在14B、32B设置下的长度型生成失调率超过97%，而SCF-RKL在四组模型对中均低于1%，并在多项任务上展示出专家能力的互补。

论文已被NeurIPS 2026接收。上述数字来自论文团队自述，尚未看到独立复现或公开代码。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据量子位报道，360智脑孙林团队与北京大学杨仝团队（北大-360大模型联合实验室）提出稀疏互补融合方法 SCF-RKL，做法是保留锚点模型的绝大部分权重、只从互补模型中挑少量参数替换，融合阶段不需要训练数据、模型采样或梯度更新；文章称在 GSM8K 测试中，部分合并基线在 14B、32B 设置下的“长度型生成失调率”超过 97%，而 SCF-RKL 在四组模型对中均低于 1%，论文已被 NeurIPS 2026 接收。
- **尚未证实：** 标题所称“只改 5.43% 参数”未见正文给出对应的模型规模、统计口径或对照基线，正文仅写“少量参数”；融合后各专家能力的具体提升幅度、生成稳定性在 GSM8K 之外任务上的表现、代码与权重是否开源，以及上述数字能否被第三方复现，均只有论文作者一方说法，尚无独立评测。

</div>

## 背景

模型合并（model merging）指的是直接组合多个已训练模型的权重，不重新训练模型。与多教师在线蒸馏（如 MOPD：学生生成回答轨迹，向多个领域教师学习，需要学生采样、教师推理和梯度更新）相比，它省去了训练开销。但参数直接叠加并不等于能力叠加：两个原本正常的模型合并后，常出现循环推理或输出无意义符号，生成稳定性因此成为这类方法的核心难点，也是稀疏互补融合试图解决的问题。

## 为什么重要

对已经拥有多个专家模型的团队，若SCF-RKL能在自有模型对上复现，就可以用少量权重替换代替多教师蒸馏中的学生采样、教师推理和梯度更新，从而降低整合能力的计算成本；但目前论文尚未公开代码，采用前应等待独立评测。

## 后续看点

接下来的检查点是NeurIPS 2026的正式论文页面，以及作者是否公开代码与评测脚本，供外部复现5.43%参数替换和GSM8K结果。

{% endraw %}
