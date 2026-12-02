---
layout: story
lang: en
date: 2026-12-02 18:25:44 -0500
issue: "2026-12-02"
story_id: "nsa-advisory-sets-2027-and-2030-post-quantum-migration-markers-265a"
permalink: "/2026/12/02/nsa-advisory-sets-2027-and-2030-post-quantum-migration-markers-265a/"
title: "NSA advisory sets 2027 and 2030 post-quantum migration markers"
dek: "The National Security Agency urged federal agencies and the companies that supply national security systems (NSS) to move faster to quantum-resistant cryptography…"
description: "The National Security Agency urged federal agencies and the companies that supply national security systems (NSS) to move faster to quantum-resistant cryptography…"
section: "tech-industry"
rank: 212
edition: 2
section_rank: 1
score: 7.0
status: "Available"
source_name: "words.filippo.io"
source_url: "https://words.filippo.io/nsa-advisory/"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50734452"
published_at: "2026-12-02T19:24:41+00:00"
tags: ["post-quantum cryptography", "NSA", "cybersecurity policy", "cryptography standards", "security migration"]
topics: ["post-quantum-cryptography", "nsa", "cybersecurity-policy", "cryptography-standards", "security-migration"]
order: "20261202-2-987"
image: "/assets/stories/2026-12-02/nsa-advisory-sets-2027-and-2030-post-quantum-migration-markers-265a-share.jpg"
art: "/assets/stories/2026-12-02/nsa-advisory-sets-2027-and-2030-post-quantum-migration-markers-265a.jpg"
thumb: "/assets/stories/2026-12-02/nsa-advisory-sets-2027-and-2030-post-quantum-migration-markers-265a-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/ge3e248a444505cf6807fdcb47b9d8bfc46bab5e45bd6a54befa8790bdab8f19befd5c6171e1c88a859e24b8daba99e52f1cbe0b269db25313657426677fd6f12_1280.jpg", "author": "TheDigitalArtist", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/quantum-computer-processor-computer-3679893/", "provider": "Pixabay", "width": 3500, "height": 1969}
---

{% raw %}
<div class="story-lead" markdown="1">

The National Security Agency urged federal agencies and the companies that supply national security systems (NSS) to move faster to quantum-resistant cryptography, arguing adversaries are already collecting encrypted data so they can decrypt it later, Nextgov/FCW reported. A cryptographer's analysis on words.filippo.io, discussed on Hacker News, focuses on the practical migration questions; commenters quoting the guidance note that RSA remains permitted temporarily at key sizes of at least 3072 bits, that starting in 2027 no new NSS product should ship a burned-in root of trust relying on a non-quantum-resistant primitive, and that by the end of 2030 all available devices should fully support quantum-resistant algorithms.

The allowance for hybrid schemes is described in the discussion as the genuinely new element, while the core algorithm recommendations repeat long-standing guidance. The advisory covers national security systems, not the general public, and the specific deadlines are quoted from the guidance by commenters rather than independently verified here.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** The NSA's own press releases state that it is urging operators of national security systems (NSS) to move faster on post-quantum cryptography, warning that adversaries are already collecting encrypted data to decrypt later; the releases tie the timetable to Committee on National Security Systems Policy 15, under which all new commercial NSS must be capable of supporting quantum-resistant algorithms starting in 2027, with legacy systems that cannot support them phased out by 2030.
- **Not yet confirmed:** The scope is limited to national security systems, not general commercial or consumer infrastructure; the specific algorithm rules readers are debating (RSA permitted only at 3072-bit and above, 384-bit elliptic curves as the baseline, a 2027 ban on non-quantum-resistant burned-in roots of trust) come from the advisory as read by commenters rather than from an independent check; and the end date is inconsistent across sources, with a vendor summary citing full transition by December 31, 2033 against the 2030 legacy phase-out, so the two should not be treated as the same deadline. Commenters' speculation that undisclosed quantum-computing results prompted the advisory is unsupported.

</div>

## Background

CNSA 2.0 is the NSA's Commercial National Security Algorithm Suite 2.0, a set of quantum-resistant algorithms approved for national security systems and phased in under the policy known as CNSSP 15. That policy already requires new national security system acquisitions to be CNSA 2.0-compliant starting January 1, 2027, so the new advisory's timing builds on an existing acquisition rule rather than introducing the first deadline.

## Why it matters

For the engineers who actually run these systems, the near-term options remain narrow: commenters note that TLS key exchange can already be configured for the hybrid X25519MLKEM768 group, but certificate authorities such as Let's Encrypt do not yet offer post-quantum authentication, and no commercially available hardware SSH keys support ML-DSA or a hybrid scheme — so the 2027 milestone for new products with burned-in roots of trust will land before much of the tooling is purchasable.

## What to watch

The first checkable marker is 2027, when new national security systems products should no longer ship a burned-in root of trust based on a non-quantum-resistant primitive. Whether hardware authenticator vendors and certificate authorities ship ML-DSA or hybrid support ahead of the end-of-2030 full-support deadline will show how much of the timeline is actually achievable.

## Coverage of this story

- 2026-12-02 · FCW: [NSA urges a faster shift to post-quantum cryptography for national security systems, saying adversaries are already collecting encrypted data to decrypt later (David DiMolfetta/Nextgov/FCW)](https://www.nextgov.com/cybersecurity/2026/12/nsa-urges-faster-shift-quantum-resistant-encryption-national-security-systems/417516/)
- 2026-12-02 · words.filippo.io: [What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/)

## Further reading

- [EO 14412: the post - quantum cryptography executive order | Elisity](https://www.elisity.com/blog/post-quantum-cryptography-executive-order-eo-14412)
- [Post - Quantum Readiness for Software Vendors](https://www.keyfactor.com/blog/post-quantum-readiness-for-software-vendors-the-timeline-is-now-written-down/)
- [NSA Announces Post-Quantum Cryptography Measures to Safeguard ...](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/)
- [NSA Advises Immediate Transition to Post-Quantum Cryptography ...](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [Quantum-Proof with CNSA 2.0: What Defense Contractors Need ...](https://www.encryptionconsulting.com/quantum-proof-with-cnsa-2-0/)

<div class="community" markdown="1">

## Community discussion: opinion, not evidence

Commenter adrian_b disputed the framing that RSA is being called out, noting it stays allowed at 3072 bits or larger while non-quantum-resistant roots of trust are excluded from new products from 2027. BoppreH argued the algorithm list largely restates NSA recommendations dating to 2016's CNSSP 15 and that the hybrid allowance is the only new part, while quaz4r speculated — explicitly as a guess — that undisclosed results on quantum attack costs may be driving the urgency.

</div>

{% endraw %}
