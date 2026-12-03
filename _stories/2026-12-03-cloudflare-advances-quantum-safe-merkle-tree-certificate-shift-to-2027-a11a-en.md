---
layout: story
lang: en
date: 2026-12-03 18:23:29 -0500
issue: "2026-12-03"
story_id: "cloudflare-advances-quantum-safe-merkle-tree-certificate-shift-to-2027-a11a"
permalink: "/2026/12/03/cloudflare-advances-quantum-safe-merkle-tree-certificate-shift-to-2027-a11a/"
title: "Cloudflare advances quantum-safe Merkle Tree Certificate shift to 2027"
dek: "Cloudflare says it has moved up its plan to replace conventional TLS certificate exchange with post-quantum Merkle Tree Certificates (MTCs), a hash-tree-based certificate format, from around 2029 to 2027…"
description: "Cloudflare says it has moved up its plan to replace conventional TLS certificate exchange with post-quantum Merkle Tree Certificates (MTCs), a hash-tree-based certificate format, from around 2029 to 2027…"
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

Cloudflare says it has moved up its plan to replace conventional TLS certificate exchange with post-quantum Merkle Tree Certificates (MTCs), a hash-tree-based certificate format, from around 2029 to 2027, citing AI-accelerated cybersecurity developments and an NSA recommendation. The company already uses post-quantum cryptography by default for data transmission on its network, but server identity checks still rely on conventional certificates; MTCs are meant to make that step quantum-resistant while avoiding the roughly 15 KB overhead and added latency of current post-quantum TLS exchanges.

Cloudflare says 73% of human-initiated browser connections to its network already use PQC for data, while the report cites only 18% PQC support among origin servers—the backend systems that terminate connections—leaving a large compatibility gap. The 2027 target is an announced schedule, not a shipped MTC deployment.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Cloudflare's own blog post announces "Project Quantum Leap" with the stated goal of being fully post-quantum in 2027, including standardizing Merkle Tree Certificates (MTCs); Tom's Hardware reports the company pulled its certificate-exchange migration forward from roughly 2029, citing AI-accelerated security developments and NSA guidance, and that 73% of human-initiated browser connections already use post-quantum key exchange for data transmission (a Cloudflare figure).
- **Not yet confirmed:** Cloudflare's claim that MTC handshakes will be "as fast as, or faster than" existing protocols rests on the company's word with no published independent benchmark; the report gives no specific 2027 date, no pricing or customer-availability details, and no plan for the remaining 27% of clients or for origin servers (only 18% of which support PQC, per a third-party statistic the article cites). Google's separate Chrome testing of Merkle Tree Certificates is reported by The Hacker News, not by Cloudflare, and the two companies' timelines should not be conflated.

</div>

## Background

TLS connections have two halves that each need quantum protection: the key exchange that encrypts traffic, and the certificate that proves a server's identity. Cloudflare had already turned on post-quantum key exchange by default for traffic through its network, but left certificate authentication on classical algorithms for compatibility — the remaining piece Merkle Tree Certificates are meant to replace. The urgency traces to AI-assisted cryptanalysis: AI Daily Radar's December 2 digest reported that Anthropic's research concluded its model did not break RSA-2048, contrary to widespread speculation, but flagged a weakness in a scheme scientists had considered post-quantum-durable.

## Why it matters

Because Cloudflare plans to act as its own post-quantum certificate authority and issue Merkle Tree Certificates free of charge from Q1 2027, the identity half of TLS — not just the key exchange — becomes something site operators inherit from their CDN rather than configure themselves. The catch is that MTCs are still a draft specification from the IETF PLANTS working group, so browsers and other clients must implement it before the 2027 switch delivers a full quantum-safe connection; and since only 18% of origin servers currently support post-quantum cryptography, the certificate change on Cloudflare's edge will not by itself make a site end-to-end quantum-resistant. Teams should track client-side MTC support in their browser and library stacks before treating the 2027 date as a drop-in change.

## What to watch

Watch whether Cloudflare starts deploying MTCs on its 2027 timetable and whether PQC support among origin servers moves above the cited 18%, since a full post-quantum connection needs both sides.

## Further reading

- [2026-12-02 — Anthropic says its AI did not break RSA-2048, but flags a post-quantum gap](https://www.theverge.com/ai-artificial-intelligence/1048360/anthropic-seemed-poised-to-end-privacy-then-its-research-dropped)
- [Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog](https://blog.cloudflare.com/project-quantum-leap/)
- [What are post - quantum certificates ? | ForkLog](https://forklog.com/en/what-are-post-quantum-certificates/)
- [Google Develops Merkle Tree Certificates to Enable...](https://thehackernews.com/2026/03/google-develops-merkle-tree.html)
- [Cloudflare Becomes a Post - Quantum Certificate Authority , Betting...](https://hwbusters.com/news/cloudflare-becomes-a-post-quantum-certificate-authority-betting-on-merkle-tree-certificates-to-keep-tls-lean/)
- [Building a post - quantum certificate authority with Merkle Tree ...](https://blog.cloudflare.com/pq-ca-with-mtcs/)

{% endraw %}
