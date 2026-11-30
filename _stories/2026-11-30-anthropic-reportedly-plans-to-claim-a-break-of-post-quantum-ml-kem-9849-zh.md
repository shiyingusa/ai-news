---
layout: story
lang: zh
date: 2026-11-30 18:26:05 -0500
issue: "2026-11-30"
story_id: "anthropic-reportedly-plans-to-claim-a-break-of-post-quantum-ml-kem-9849"
permalink: "/zh/2026/11/30/anthropic-reportedly-plans-to-claim-a-break-of-post-quantum-ml-kem-9849/"
title: "Anthropic 据报将宣布量子算法破解 ML-KEM，并推迟新模型"
dek: "据《卫报》报道，Anthropic 计划宣布已找到破解 ML-KEM（即 Kyber，NIST 后量子加密标准之一，广泛用于抵抗未来量子计算机攻击的密钥封装）的方法，同时推迟下一代模型的发布以降低安全威胁。"
description: "据《卫报》报道，Anthropic 计划宣布已找到破解 ML-KEM（即 Kyber，NIST 后量子加密标准之一，广泛用于抵抗未来量子计算机攻击的密钥封装）的方法，同时推迟下一代模型的发布以降低安全威胁。"
section: "ai-news"
rank: 201
edition: 2
section_rank: 1
score: 8.0
status: "Rumored"
source_name: "The Guardian"
source_url: "https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers"
via: "Techmeme"
discussion_url: null
published_at: "2026-11-30T21:15:00+00:00"
tags: ["Anthropic", "quantum computing", "post-quantum cryptography", "ML-KEM/Kyber", "AI safety"]
topics: ["anthropic", "quantum-computing", "post-quantum-cryptography", "ml-kem-kyber", "ai-safety"]
order: "20261130-2-998"
image: "/assets/stories/2026-11-30/anthropic-reportedly-plans-to-claim-a-break-of-post-quantum-ml-kem-9849-share.jpg"
art: "/assets/stories/2026-11-30/anthropic-reportedly-plans-to-claim-a-break-of-post-quantum-ml-kem-9849.jpg"
thumb: "/assets/stories/2026-11-30/anthropic-reportedly-plans-to-claim-a-break-of-post-quantum-ml-kem-9849-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gf75e2810b6899d8b7e2b6322210f515bfa29f8ebe47efef56e407e154d692c0011817ed2efb83bdcbbc1e978579cfbcd35c39c1b7086582554340a7a2cc43c4f_1280.jpg", "author": "TheDigitalArtist", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/quantum-computer-processor-computer-3679893/", "provider": "Pixabay", "width": 3500, "height": 1969}
---

{% raw %}
<div class="story-lead" markdown="1">

据《卫报》报道，Anthropic 计划宣布已找到破解 ML-KEM（即 Kyber，NIST 后量子加密标准之一，广泛用于抵抗未来量子计算机攻击的密钥封装）的方法，同时推迟下一代模型的发布以降低安全威胁。The Decoder 则援引密码学研究者 Nadim Kobeissi 的说法称，这一缺陷由 Claude 发现，涉及基于格的 ML-KEM、Falcon 与 ML-DSA，且目前只对量子计算机成立。

两家报道对成果性质的描述并不一致：《卫报》称其为可破解 ML-KEM 的“量子算法”，The Decoder 称其为 Claude 找到的格密码潜在缺陷。Techmeme 转述的这则消息没有 Anthropic 的原始公告、论文或技术细节，攻击所需的量子计算条件、受影响参数集与可复现性均未公开，应视为未证实。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据《卫报》周一报道，Anthropic 准备公开宣布其找到了一种攻破 ML-KEM 的方法；ML-KEM 是美国国家标准与技术研究院（NIST）推广的抗量子加密标准之一，于 2024 年 8 月定稿（Cryptobriefing 亦转述该报道）。同篇报道称，Anthropic 因安全顾虑推迟发布下一代模型。密码学研究者 Nadim Kobeissi 的说法是，这一发现由 Claude 得出，且影响 ML-KEM、Falcon 和 ML-DSA，目前只对量子计算机成立。
- **尚未证实：** Anthropic 与 NIST 均未公开确认这一结果，也未见论文、算法细节或独立复现，因此它是“真正攻破”还是仅在特定模型下的理论性攻击、需要多大规模的量子计算机、以及是否波及 Falcon 与 ML-DSA，目前都只有单一报道或研究者转述作为依据。报道标题所称的“量子算法”与“目前仅涉及量子计算机”的限定之间存在落差，源报道未作解释；宣布的具体时间与内容亦未确定。

</div>

## 背景

ML-KEM（原名 Kyber）是一种密钥封装机制，2024 年被美国国家标准与技术研究院（NIST）标准化，设计目标是抵御未来强大量子计算机的攻击；它属于后量子密码（PQC）家族，也是美国 CNSA 2.0 合规要求的核心算法之一，已被部分 VPN 与网络设备厂商采用。就 Anthropic 的模型发布节奏而言，11 月 25 日的日报曾援引 Axios 报道称，OpenAI 与 Anthropic 内部有数十名员工认为尚未发布的模型已超出安全控制能力，两家公司正在讨论是否暂停发布；此次报道的延期决定发生在这场内部讨论之后。

## 为什么重要

若该结果获独立验证，直接受影响的是已把 ML-KEM 纳入混合密钥交换的 TLS、VPN 与即时通讯等部署方：他们需要知道攻击是否只在拥有大规模容错量子计算机时才成立，以及现有参数集是否仍可用。在方法与论文公布、并被第三方复现之前，无法判断当前部署是否需要更换算法或参数。

## 后续看点

值得关注的是 Anthropic 的正式公告与论文是否公开、能否被 NIST 或独立密码学家复现，以及被推迟的下一代模型何时发布。

## 本事件的相关报道

- 2026-11-30 · The Decoder: [Anthropic reportedly used Claude to find a potential flaw in encryption meant to withstand future quantum computers](https://the-decoder.com/anthropic-reportedly-used-claude-to-find-a-potential-flaw-in-encryption-meant-to-withstand-future-quantum-computers/)
- 2026-11-30 · The Guardian: [Source: Anthropic plans to announce a quantum algorithm that can break ML-KEM, or Kyber, a widely used NIST post-quantum encryption standard (The Guardian)](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers)

## 延伸阅读

- [Anthropic to announce it has cracked advanced data protection ...](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers)
- [Anthropic reportedly cracks encryption designed to withstand ...](https://cryptobriefing.com/quantum-resistant-encryption-discovery/)
- [Anthropic to Reveal Method to Break ML-KEM Quantum-Safe ... Anthropic AI challenges the math behind quantum-safe ... Anthropic reportedly used Claude to find a potential flaw in ... Guardian: Anthropic’s Result Affects ML-KEM, Needs Quantum Anthropic's encryption reveal puts quantum-safe security to test](https://www.youtube.com/watch?v=TrNx9b_QNBc)
- [2026-11-25 — Insiders say OpenAI and Anthropic frontier models have outgrown safety controls, Axios reports](https://the-decoder.com/dozens-of-insiders-say-openai-and-anthropics-unreleased-models-have-outgrown-their-safety-measures/)
- [ML - KEM - Wikipedia](https://en.wikipedia.org/wiki/ML-KEM)
- [ZeroTier | RSA Is on Borrowed Time: What ML - KEM , ML - DSA , and...](https://www.zerotier.com/blog/nist-post-quantum-standards/)

{% endraw %}
