---
layout: story
lang: en
date: 2026-12-01 06:30:47 -0500
issue: "2026-12-01"
story_id: "nvidia-unveils-open-source-aerial-sense-for-5g-6g-sensing-0c87"
permalink: "/2026/12/01/nvidia-unveils-open-source-aerial-sense-for-5g-6g-sensing-0c87/"
title: "NVIDIA unveils open-source Aerial Sense for 5G/6G sensing"
dek: "NVIDIA announced Aerial Sense, an open-source portfolio of software, developer tools, datasets and sample applications that extracts sensing information from 5G and future 6G signals to detect…"
description: "NVIDIA announced Aerial Sense, an open-source portfolio of software, developer tools, datasets and sample applications that extracts sensing information from 5G and future 6G signals to detect…"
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

NVIDIA announced Aerial Sense, an open-source portfolio of software, developer tools, datasets and sample applications that extracts sensing information from 5G and future 6G signals to detect, track and locate objects without dedicated radar hardware. The company says developers can start building with it today.

NVIDIA estimates that AI techniques including Neural MTI, which targets moving objects, can deliver up to 1.4x better detection accuracy than non-accelerated methods that combine sensing and communications; that figure is NVIDIA's own estimate, not an independent benchmark. Partners are already testing related AI-RAN setups, including Booz Allen across 10 government field sites and T-Mobile and Nokia at an LA Galaxy parking pilot.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** NVIDIA's blog announced Aerial Sense as open-source software, tools, datasets and sample applications for sensing from 5G and future 6G signals, and said developers can start building today.
- **Not yet confirmed:** The up-to-1.4x detection-accuracy gain is NVIDIA's estimate, not an independent test; the post gives no version number, license terms, supported hardware configurations or independent performance results.

</div>

## Background

Radio sensing rests on a simple idea: the same transmissions that carry data bounce off objects, and the returning echoes carry information about where those objects are. NVIDIA's Aerial software stack already targets AI-RAN — AI-powered radio access networks that run 5G workloads on GPU-accelerated hardware — and the new portfolio extends that stack from connecting devices to interpreting what the radio channel reflects, rather than relying on dedicated radar. The Aerial RAN Computer, NVIDIA's edge platform, is what the pilot deployments described here (T-Mobile and Nokia at the LA Galaxy venue, Serve Robotics, and Highway 9 Networks) run their AI models on, and it is also the hardware basis for the planned Colosseum 2.0 6G testbed with Northeastern University.

## Why it matters

For telecom developers, Aerial Sense provides an open starting kit for adding RF sensing to 5G networks without dedicated radar, bundling datasets, sample applications and Neural MTI rather than leaving each team to assemble a stack. The practical constraint is infrastructure: the pilot architectures rely on NVIDIA's Aerial RAN Computer or partner radio hardware, and NVIDIA does not specify supported configurations.

## What to watch

Watch results from Booz Allen's pilot of shared AI-RAN across 10 government field sites, including three security exercises, for evidence that 5G communications, sensing and accelerated processing can run on one platform; NVIDIA gave no completion date.

{% endraw %}
