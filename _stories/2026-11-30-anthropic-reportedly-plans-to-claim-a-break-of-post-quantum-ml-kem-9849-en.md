---
layout: story
lang: en
date: 2026-11-30 18:25:28 -0500
issue: "2026-11-30"
story_id: "anthropic-reportedly-plans-to-claim-a-break-of-post-quantum-ml-kem-9849"
permalink: "/2026/11/30/anthropic-reportedly-plans-to-claim-a-break-of-post-quantum-ml-kem-9849/"
title: "Anthropic reportedly plans to claim a break of post-quantum ML-KEM"
dek: "The Guardian reported that Anthropic plans to announce it has found a way to break ML-KEM (also known as Kyber), a lattice-based encryption standard NIST finalized for protection against future quantum computers…"
description: "The Guardian reported that Anthropic plans to announce it has found a way to break ML-KEM (also known as Kyber), a lattice-based encryption standard NIST finalized for protection against future quantum computers…"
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

The Guardian reported that Anthropic plans to announce it has found a way to break ML-KEM (also known as Kyber), a lattice-based encryption standard NIST finalized for protection against future quantum computers, and that the company is delaying its next Claude model to reduce safety risk. The account is not a primary announcement: Techmeme relays only the Guardian's headline and summary line, and The Decoder reports that cryptography researcher Nadim Kobeissi described the result as a potential flaw found by Claude in lattice-based post-quantum schemes affecting ML-KEM, Falcon and ML-DSA, relevant only to quantum computers for now.

That framing differs from the Guardian's "cracked encryption" headline, and no algorithm, paper, attack parameters or affected parameter sets have been published. Whether the claimed method is a practical break, a theoretical weakness, or a flaw in specific implementations therefore remains unresolved.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** The Guardian reported on Monday, as relayed by Techmeme and CryptoBriefing, that Anthropic plans to announce it has found a way to break ML-KEM, the NIST post-quantum key-encapsulation standard finalized in August 2024. Cryptography researcher Nadim Kobeissi is cited as saying Anthropic's Claude found a vulnerability in lattice-based post-quantum schemes that affects ML-KEM as well as Falcon and ML-DSA, and that the result for now concerns only quantum computers — meaning exploiting it is described as requiring a quantum machine, not a classical one.
- **Not yet confirmed:** Anthropic has not published the algorithm, a paper, or any technical detail, and no independent cryptographer has reproduced or reviewed the claimed break; it is unclear whether this is a theoretical weakness, a full break, or a claim about attack cost. The reported delay of Anthropic's next model on safety grounds, the scope of the affected standards, and any disclosure timeline rest on the Guardian's reporting and the researcher's account rather than a primary Anthropic statement.

</div>

## Background

ML-KEM — originally called Kyber — is a key-encapsulation mechanism (the algorithm two parties use to agree on a shared secret key) built to resist cryptanalysis by future quantum computers; NIST standardized it in 2024. It and its companion signature scheme ML-DSA now anchor post-quantum migration plans, including the US NSA's CNSA 2.0 requirements and networking products that implement the FIPS 203 and 204 standards. That makes any workable break of ML-KEM a direct threat to infrastructure that has already been switched over to it.

## Why it matters

ML-KEM is the key-encapsulation mechanism NIST selected in 2024 and that browsers, cloud providers and hardware vendors have begun deploying as the first line of post-quantum defense in TLS and similar protocols; a credible break, even one limited to quantum computers, would force a re-examination of migration timelines. Because nothing technical has been released, organizations currently rolling out ML-KEM should treat the claim as unverified and wait for a published description that independent cryptographers can check before changing deployments.

## What to watch

The concrete test is whether Anthropic follows through with the announcement and publishes enough detail — algorithm, attack assumptions and affected parameter sets — for outside cryptographers to reproduce or refute it, and whether NIST or the ML-KEM designers respond to that publication.

## Coverage of this story

- 2026-11-30 · The Decoder: [Anthropic reportedly used Claude to find a potential flaw in encryption meant to withstand future quantum computers](https://the-decoder.com/anthropic-reportedly-used-claude-to-find-a-potential-flaw-in-encryption-meant-to-withstand-future-quantum-computers/)
- 2026-11-30 · The Guardian: [Source: Anthropic plans to announce a quantum algorithm that can break ML-KEM, or Kyber, a widely used NIST post-quantum encryption standard (The Guardian)](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers)

## Further reading

- [Anthropic to announce it has cracked advanced data protection ...](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers)
- [Anthropic reportedly cracks encryption designed to withstand ...](https://cryptobriefing.com/quantum-resistant-encryption-discovery/)
- [Anthropic to Reveal Method to Break ML-KEM Quantum-Safe ... Anthropic AI challenges the math behind quantum-safe ... Anthropic reportedly used Claude to find a potential flaw in ... Guardian: Anthropic’s Result Affects ML-KEM, Needs Quantum Anthropic's encryption reveal puts quantum-safe security to test](https://www.youtube.com/watch?v=TrNx9b_QNBc)
- [ML - KEM - Wikipedia](https://en.wikipedia.org/wiki/ML-KEM)
- [ZeroTier | RSA Is on Borrowed Time: What ML - KEM , ML - DSA , and...](https://www.zerotier.com/blog/nist-post-quantum-standards/)

{% endraw %}
