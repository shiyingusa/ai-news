---
layout: story
lang: en
date: 2026-12-01 18:27:01 -0500
issue: "2026-12-01"
story_id: "nvidia-vera-rubin-reaches-general-availability-on-aws-ec2-p7-2e82"
permalink: "/2026/12/01/nvidia-vera-rubin-reaches-general-availability-on-aws-ec2-p7-2e82/"
title: "NVIDIA Vera Rubin reaches general availability on AWS EC2 P7 UltraServers"
dek: "NVIDIA and AWS said Amazon EC2 P7 UltraServers and P7-Rubin instances powered by the NVIDIA Vera Rubin platform, including Vera Rubin NVL72 systems, are now generally available to AWS customers for training, inference and agentic AI."
description: "NVIDIA and AWS said Amazon EC2 P7 UltraServers and P7-Rubin instances powered by the NVIDIA Vera Rubin platform, including Vera Rubin NVL72 systems, are now generally available to AWS customers for training, inference and agentic AI."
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

NVIDIA and AWS said Amazon EC2 P7 UltraServers and P7-Rubin instances powered by the NVIDIA Vera Rubin platform, including Vera Rubin NVL72 systems, are now generally available to AWS customers for training, inference and agentic AI. NVIDIA claims the P7-VeraRubin UltraServers deliver 2.3x the GPU compute of previous-generation P6e-GB300 UltraServers, while P7-Rubin instances deliver 2.6x the GPU compute of P6-B300 instances.

The announcement also cites software integrations—NVIDIA Dynamo on SageMaker HyperPod Inference, Nemotron 3.5 Super VL in SageMaker JumpStart and AWS's new open-weight Amazon Ergo model—but gives no pricing, regional availability, capacity volumes or independent benchmark results.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** NVIDIA's own announcement states that Amazon EC2 P7-VeraRubin UltraServers and P7-Rubin instances are now generally available, and that NVIDIA's comparison puts them at 2.3x and 2.6x the GPU compute of the previous P6e-GB300 UltraServers and P6-B300 instances respectively; secondary coverage repeats these figures without adding independent testing (tool-2-1, tool-2-2).
- **Not yet confirmed:** pricing, which AWS regions and how much capacity are actually available, and any independent benchmark — the "10x performance increase with high interactivity on Vera Rubin compared with GB300" for Amazon Ergo is described as initial benchmarks run by NVIDIA, and the 2 million additional GPUs are a 2027–2028 deployment plan, not delivered capacity.

</div>

## Background

Vera Rubin is NVIDIA's data-center platform succeeding the Blackwell-generation GB300 systems AWS sold as EC2 P6 instances — the hardware these P7 offerings replace. AI Daily Radar's November 17 digest reported that in NVIDIA's MLPerf Training v6.1 submission, Vera Rubin NVL72 delivered up to 2x more performance per GPU than GB300 NVL72, which until now was the main public evidence of Rubin's speed, given before customers had access. SemiAnalysis's November 28 InferenceX comparison likewise placed Rubin NVL72 at the leading edge of the cost-versus-interactivity frontier, with AWS's own Trainium3 sitting behind it.

## Why it matters

Teams already using AWS can now procure Vera Rubin capacity through existing AWS services and operational tools, reducing the operational change needed to test the new platform; because no pricing or regional availability was disclosed, cost and latency comparisons remain unresolved.

## What to watch

Watch for AWS to publish per-hour pricing and regional availability for P7-VeraRubin UltraServers and P7-Rubin instances, and for independent benchmarks of NVIDIA's 2.3x and 2.6x compute claims.

## Further reading

- [2026-11-28 — SemiAnalysis benchmarks AWS Trainium3, claims best inference cost-per-token after Nvidia Vera Rubin](https://newsletter.semianalysis.com/p/trainium3-inferencex)
- [2026-11-17 — NVIDIA's Vera Rubin tops MLPerf Training v6.1 and agentic Endpoints in debut](https://blogs.nvidia.com/blog/mlperf-training-endpoints-vera-rubin/)
- [AWS открыла доступ к серверам Vera Rubin | CISOCLUB | Дзен](https://dzen.ru/a/aw8jjyaAsBK9TtG1)
- [NVIDIA Vera Rubin AWS EC 2 P 7 ’de kullanıma açıldı · 3dsınıfı](https://3dsinifi.com/haber/nvidia-vera-rubin-aws-ec2de-acildi-p7-sistemlerinde-gpu)

{% endraw %}
