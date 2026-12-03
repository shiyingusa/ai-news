---
layout: story
lang: zh
date: 2026-12-03 18:23:29 -0500
issue: "2026-12-03"
story_id: "cloudflare-advances-quantum-safe-merkle-tree-certificate-shift-to-2027-a11a"
permalink: "/zh/2026/12/03/cloudflare-advances-quantum-safe-merkle-tree-certificate-shift-to-2027-a11a/"
title: "Cloudflare 后量子 TLS 证书迁移提前至 2027 年"
dek: "Cloudflare 宣布把用后量子安全的 Merkle Tree Certificates（MTC）替换 TLS 证书交换的计划从约 2029 年提前到 2027 年，理由是 AI 加速的网络安全变化和美国 NSA 的建议。"
description: "Cloudflare 宣布把用后量子安全的 Merkle Tree Certificates（MTC）替换 TLS 证书交换的计划从约 2029 年提前到 2027 年，理由是 AI 加速的网络安全变化和美国 NSA 的建议。"
section: "tech-industry"
rank: 212
edition: 2
section_rank: 4
score: 7.0
status: "Planned"
source_name: "Tom's Hardware"
source_url: "https://www.tomshardware.com/tech-industry/cyber-security/cloudflare-accelerates-full-shift-to-post-quantum-encryption-amid-ai-driven-cracking-fears-tls-certificates-to-be-replaced-with-quantum-safe-merkle-tree-certificates-in-2027"
via: null
discussion_url: null
published_at: "2026-12-03T19:19:11+00:00"
tags: ["post-quantum cryptography", "Cloudflare", "TLS certificates", "internet security", "Merkle Tree Certificates"]
topics: ["post-quantum-cryptography", "cloudflare", "tls-certificates", "internet-security", "merkle-tree-certificates"]
order: "20261203-2-987"
image: "/assets/stories/2026-12-03/cloudflare-advances-quantum-safe-merkle-tree-certificate-shift-to-2027-a11a-share.jpg"
art: "/assets/stories/2026-12-03/cloudflare-advances-quantum-safe-merkle-tree-certificate-shift-to-2027-a11a.jpg"
thumb: "/assets/stories/2026-12-03/cloudflare-advances-quantum-safe-merkle-tree-certificate-shift-to-2027-a11a-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/ge131a55a54ce8c937862f1490d19647e85634b9f1c15cdd0cfa359b820470debcbe43d309c4f7359cdc3cff40760455f1a5921d7f65c44639151722967ad0c74_1280.jpg", "author": "FunkyFocus", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/mobile-phone-smartphone-1875813/", "provider": "Pixabay", "width": 5184, "height": 3456}
---

{% raw %}
<div class="story-lead" markdown="1">

Cloudflare 宣布把用后量子安全的 Merkle Tree Certificates（MTC）替换 TLS 证书交换的计划从约 2029 年提前到 2027 年，理由是 AI 加速的网络安全变化和美国 NSA 的建议。其数据传输此前已默认启用后量子加密，但服务器身份验证仍沿用旧式证书交换以兼容现有生态。

Cloudflare 称，当前后量子 TLS 交换需传输约 15 KB 数据，带来明显延迟和带宽开销，而 MTC 旨在让完整的后量子连接速度不低于现有协议。Cloudflare 给出的现状是：73% 的人类发起的浏览器连接已用后量子加密传输数据，但仅 18% 的源站支持后量子加密，剩余 27% 的连接可能涉及数百万台设备；这是公布的时间表，不是已交付的能力。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** Cloudflare 官方博客将“Project Quantum Leap”的目标定为 2027 年实现完全后量子化，并称 Merkle Tree Certificates（MTC）是该转型的关键标准之一；Tom's Hardware 报道称，Cloudflare 已把证书交换环节的 PQC 迁移从原定约 2029 年提前到 2027 年，此前数据传输已默认启用 PQC，且 73% 由人类发起的浏览器连接已使用 PQC。
- **尚未证实：** MTC 能让完整 PQC 连接“与现有协议一样快甚至更快”，这一说法仅出自 Cloudflare 自己的测试，尚无独立复测结果；2027 年这一时间点的具体月份、覆盖哪些客户与地区以及回退（fallback）方案均未公布；文中“仅 18% 源站支持 PQC”来自第三方统计站点 technologychecker.io，未获独立核实；“AI 加速破解”这一背景所指的 Anthropic 论文，最终并未攻破 RSA；The Hacker News 报道 Google 也在 Chrome 中测试 MTC，说明该标准仍处于多方试验阶段，互操作性尚未验证。

</div>

## 背景

TLS 连接分两步：先通过密钥交换协商加密，再核对服务器证书确认对方身份。Cloudflare 早已默认在数据传输环节启用抗量子（PQC）密钥交换，但证书验证仍沿用传统算法，主要是为了兼容现有客户端；而用 PQC 做证书交换会让 TLS 握手多传输约 15 KB 数据，带来明显的延迟和带宽开销，Merkle Tree Certificates（MTC，默克尔树证书）正是为压缩这部分开销设计的新证书与交换方式。AI Daily Radar 12 月 2 日的日报曾报道，Anthropic 的研究结论是其模型并未攻破 2048 位 RSA，但指出了后量子密码方案中的一处缺口；Cloudflare 此次把证书环节的迁移从原计划的 2029 年前后提前到 2027 年。

## 为什么重要

对网站运营方而言，证书一侧才是短板：Cloudflare 称已有 73% 的人类发起的浏览器连接默认使用后量子密钥交换，但据第三方统计仅 18% 的源站服务器支持 PQC。Cloudflare 计划自 2027 年第一季度起以免费方式签发 Merkle Tree Certificates，并为此收购 GlobalSign 的根密钥材料以成为后量子证书颁发机构。这意味着源站、行业专用设备和较保守的企业环境（航空、医疗、工业控制等）需要在 2027 年前确认自身 TLS 栈能否处理 MTC；否则即便浏览器端已就绪，完整连接仍会退回到传统证书交换。

## 后续看点

2027 年 Cloudflare 是否按计划完成 MTC 证书交换的部署，以及届时源站侧的后量子支持率是否足以避免兼容性问题。

## 延伸阅读

- [2026-12-02 — Anthropic says its AI did not break RSA-2048, but flags a post-quantum gap](https://www.theverge.com/ai-artificial-intelligence/1048360/anthropic-seemed-poised-to-end-privacy-then-its-research-dropped)
- [Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog](https://blog.cloudflare.com/project-quantum-leap/)
- [What are post - quantum certificates ? | ForkLog](https://forklog.com/en/what-are-post-quantum-certificates/)
- [Google Develops Merkle Tree Certificates to Enable...](https://thehackernews.com/2026/03/google-develops-merkle-tree.html)
- [Cloudflare Becomes a Post - Quantum Certificate Authority , Betting...](https://hwbusters.com/news/cloudflare-becomes-a-post-quantum-certificate-authority-betting-on-merkle-tree-certificates-to-keep-tls-lean/)
- [Building a post - quantum certificate authority with Merkle Tree ...](https://blog.cloudflare.com/pq-ca-with-mtcs/)

{% endraw %}
