---
layout: story
lang: en
date: 2026-12-02 06:31:37 -0500
issue: "2026-12-02"
story_id: "anthropic-says-its-ai-did-not-break-rsa-2048-but-flags-a-post-quantum-5e53"
permalink: "/2026/12/02/anthropic-says-its-ai-did-not-break-rsa-2048-but-flags-a-post-quantum-5e53/"
title: "Anthropic says its AI did not break RSA-2048, but flags a post-quantum gap"
dek: "Anthropic released research concluding that an internal AI model did not break 2048-bit RSA, the encryption standard The Verge describes as vital to internet platforms, financial infrastructure and cryptocurrency."
description: "Anthropic released research concluding that an internal AI model did not break 2048-bit RSA, the encryption standard The Verge describes as vital to internet platforms, financial infrastructure and cryptocurrency."
section: "ai-news"
rank: 9
edition: 0
section_rank: 9
score: 7.0
status: "Released"
source_name: "The Verge"
source_url: "https://www.theverge.com/ai-artificial-intelligence/1048360/anthropic-seemed-poised-to-end-privacy-then-its-research-dropped"
via: null
discussion_url: null
published_at: "2026-12-01T21:07:43+00:00"
tags: ["Anthropic", "AI security", "cryptography", "post-quantum", "RSA"]
topics: ["anthropic", "ai-security", "cryptography", "post-quantum", "rsa"]
order: "20261202-0-990"
image: "/assets/stories/2026-12-02/anthropic-says-its-ai-did-not-break-rsa-2048-but-flags-a-post-quantum-5e53-share.jpg"
art: "/assets/stories/2026-12-02/anthropic-says-its-ai-did-not-break-rsa-2048-but-flags-a-post-quantum-5e53.jpg"
thumb: "/assets/stories/2026-12-02/anthropic-says-its-ai-did-not-break-rsa-2048-but-flags-a-post-quantum-5e53-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g0e0d2544eb19f37616abd375ebf7c6808e15f700b530c941692fb9fef19aa720a38ebc34410d101f8c9180574f2d9c2feb3cb13000a7679c2b0049985f0a7fc6_1280.jpg", "author": "Pexels", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/code-coding-computer-data-1839406/", "provider": "Pixabay", "width": 3543, "height": 2365}
---

{% raw %}
<div class="story-lead" markdown="1">

Anthropic released research concluding that an internal AI model did not break 2048-bit RSA, the encryption standard The Verge describes as vital to internet platforms, financial infrastructure and cryptocurrency. The publication followed days of rampant speculation among high-profile commentators that such a break had already happened.

Anthropic says its models instead flagged a gap in post-quantum cryptography, a class of schemes scientists had thought was especially durable — a result the report calls "not exactly a good result." The account is Anthropic's own characterization of its findings; the report does not name the affected post-quantum scheme or describe the gap.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** The Verge reported that Anthropic released new research stating that 2048-bit RSA, the encryption standard underpinning internet platforms and financial infrastructure, is safe for now — contradicting rumors that an internal Anthropic model had cracked it. Cryptographer Nadim Kobeissi said on November 30 that he had seen an upcoming Anthropic cryptography result and that it does not concern RSA, and a leaked paper title points to lattice-based post-quantum cryptography rather than RSA, which rests on prime factorization.
- **Not yet confirmed:** The substance of the post-quantum finding itself — which scheme is affected, how severe the gap is, and whether it implies a practical weakness in standards such as ML-KEM — rests only on Anthropic's account as summarized by The Verge; the article excerpt is truncated and no independent cryptanalysis or peer review is cited. The origin of the RSA rumor has not been traced to any named source, and Elon Musk's remark that he had "heard" it provides no evidence of a break.

</div>

## Background

For days, rumors amplified by a mystery cybersecurity paper — which The Verge reported on earlier — held that an internal Anthropic model had broken 2048-bit RSA, the public-key encryption widely used for internet traffic, financial infrastructure and cryptocurrency. Post-quantum cryptography refers to schemes designed to withstand attacks from future quantum computers, and researchers had treated those schemes as a durable successor to RSA and elliptic-curve methods; Anthropic's new work says the RSA standard itself is intact but points to a weakness in that post-quantum armor.

## Why it matters

The consequence lands on organizations planning post-quantum migrations: Anthropic's finding argues against treating the newer schemes as settled, so migration timelines should leave room for the flagged gap to be specified and independently reviewed. Because the report does not identify which scheme or what the weakness is, no one should change a cryptographic deployment on the strength of this announcement alone.

## What to watch

Watch for independent cryptographers to review the released research and for the specific post-quantum scheme and gap to be identified; whether the finding holds up under outside scrutiny, rather than Anthropic's account as relayed by The Verge, is the checkable next step.

## Further reading

- [Elon Musk Said He 'Heard' Anthropic Cracked 2048 - Bit RSA ...](https://wccftech.com/elon-musk-said-he-heard-anthropic-cracked-2048-bit-rsa-encryption-but-the-upcoming-papers-leaked-title-suggests-otherwise/)
- [Musk Confirms He Heard the AI RSA - 2048 Rumor](https://hacked.com/news/musk-ai-rsa-2048-encryption-rumor/)
- [Anthropic 's encryption reveal puts quantum -safe security to test](https://interestingengineering.com/ai-robotics/anthropic-quantum-encryption-discovery)

{% endraw %}
