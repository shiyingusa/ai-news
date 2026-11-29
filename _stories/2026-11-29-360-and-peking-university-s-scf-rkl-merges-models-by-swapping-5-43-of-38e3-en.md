---
layout: story
lang: en
date: 2026-11-29 06:23:28 -0500
issue: "2026-11-29"
story_id: "360-and-peking-university-s-scf-rkl-merges-models-by-swapping-5-43-of-38e3"
permalink: "/2026/11/29/360-and-peking-university-s-scf-rkl-merges-models-by-swapping-5-43-of-38e3/"
title: "360 and Peking University's SCF-RKL merges models by swapping 5.43% of weights"
dek: "SCF-RKL, a model-merging method from 360's AI team (led by Sun Lin) and Peking University's Yang Tong group at the PKU-360 joint large-model lab…"
description: "SCF-RKL, a model-merging method from 360's AI team (led by Sun Lin) and Peking University's Yang Tong group at the PKU-360 joint large-model lab…"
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

SCF-RKL, a model-merging method from 360's AI team (led by Sun Lin) and Peking University's Yang Tong group at the PKU-360 joint large-model lab, combines two already-trained models by keeping most of an anchor model's weights and replacing only a small, selected subset with parameters from a complementary model — 5.43% of the total in the reported setup. The authors say the fusion needs no training data, model sampling or gradient updates, unlike multi-teacher online distillation, which requires all three.

On GSM8K math tests the method held a "length-type generation-disorder" rate — degenerate, runaway generations of the kind that plague naive merges — below 1% across four model pairs, while some partial-merge baselines exceeded 97% at 14B and 32B scale, according to the QbitAI report. The paper has been accepted to NeurIPS 2026, so the evidence is a publication rather than a released tool.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** QbitAI published an article bylined as a team submission from the PKU-360 LLM Joint Lab (360's Sun Lin group and Peking University's Yang Tong group) describing SCF-RKL, a merging method that keeps most of an anchor model's weights and replaces only a small selected subset with parameters from a complementary model, with no training data, model sampling or gradient updates in the fusion step. The article states the paper was accepted at NeurIPS 2026 and reports that on GSM8K some merging baselines hit length-type generation degeneration rates above 97% at 14B and 32B, while SCF-RKL stayed below 1% across four model pairs.
- **Not yet confirmed:** the 5.43% parameter figure, the full benchmark tables and any comparison against multi-teacher distillation rest on the authors' own account, with no independent reproduction, released code or conference program entry cited in the available reporting; the report also leaves out which specific model pair the 5.43% applies to and how the complementary parameters are selected.

</div>

## Background

Model merging combines the weights of separately fine-tuned models into a single checkpoint, skipping another training run, but naive averaging often breaks generation: the report notes that two individually coherent models can collapse into repetitive loops or meaningless symbols once their parameters are combined. The heavier alternative it contrasts against, multi-teacher online distillation (MOPD), has a student model generate response trajectories and learn from several domain teachers, which requires student sampling, teacher inference and gradient updates. SCF-RKL's premise is to keep the bulk of an anchor model's weights and replace only a sparse subset drawn from a complementary model, making the fusion step training-free.

## Why it matters

For teams that already hold several domain-specialised checkpoints, the pitch is composition without another training run: no data collection, no teacher inference, no gradients — just a partial weight swap. The scope is narrow, though: the sub-1% degeneration figure and the complementary-capability results come from the authors' own four model pairs, and because the method substitutes parameters in place, the anchor and donor models must line up structurally, which in practice means the same architecture and a shared base lineage.

## What to watch

Whether the team releases code and evaluation scripts alongside the NeurIPS 2026 proceedings, and whether outside groups reproduce the sub-1% degeneration rate on model pairs beyond the four tested.

{% endraw %}
