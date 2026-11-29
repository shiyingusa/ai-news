---
layout: story
lang: en
date: 2026-11-29 18:21:29 -0500
issue: "2026-11-29"
story_id: "authors-allege-nvidia-seeded-pirated-books-and-shared-them-with-adobe-8294"
permalink: "/2026/11/29/authors-allege-nvidia-seeded-pirated-books-and-shared-them-with-adobe-8294/"
title: "Authors allege Nvidia seeded pirated books and shared them with Adobe"
dek: "Authors suing Nvidia over AI training data allege in an amended complaint that the company downloaded pirated books from Anna's Archive, LibGen and other shadow libraries using tools including aria2c and put.io…"
description: "Authors suing Nvidia over AI training data allege in an amended complaint that the company downloaded pirated books from Anna's Archive, LibGen and other shadow libraries using tools including aria2c and put.io…"
section: "ai-news"
rank: 201
edition: 2
section_rank: 1
score: 7.0
status: "Announced"
source_name: "torrentfreak.com"
source_url: "https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50689389"
published_at: "2026-11-29T16:24:27+00:00"
tags: ["AI copyright", "training data", "Nvidia", "Adobe", "AI lawsuits"]
topics: ["ai-copyright", "training-data", "nvidia", "adobe", "ai-lawsuits"]
order: "20261129-2-998"
image: "/assets/stories/2026-11-29/authors-allege-nvidia-seeded-pirated-books-and-shared-them-with-adobe-8294-share.jpg"
art: "/assets/stories/2026-11-29/authors-allege-nvidia-seeded-pirated-books-and-shared-them-with-adobe-8294.jpg"
thumb: "/assets/stories/2026-11-29/authors-allege-nvidia-seeded-pirated-books-and-shared-them-with-adobe-8294-640.jpg"
photo_credit: {"url": "https://thumb.wikimedia.org/wikipedia/commons/thumb/0/08/NVIDIA_GPU_workstation.webp/1920px-NVIDIA_GPU_workstation.webp?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail", "author": "Wikideas1", "licence": "CC0", "licence_url": "http://creativecommons.org/publicdomain/zero/1.0/deed.en", "source_url": "https://commons.wikimedia.org/wiki/File:NVIDIA_GPU_workstation.webp", "provider": "Wikimedia Commons", "width": 4000, "height": 2250}
---

{% raw %}
<div class="story-lead" markdown="1">

Authors suing Nvidia over AI training data allege in an amended complaint that the company downloaded pirated books from Anna's Archive, LibGen and other shadow libraries using tools including aria2c and put.io, then uploaded pieces of those files to other users while its BitTorrent client was running and "seeded" completed files afterward. According to the complaint as reported by TorrentFreak, Nvidia also shared the pirated books with Adobe.

The filing is an accusation, not a finding: no court has ruled on the claims, and Nvidia has not responded to them in this report. The allegations widen a copyright fight that has already produced a settlement between Anthropic and book authors.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** The second consolidated amended complaint in Nazemian v. Nvidia (N.D. Cal. No. 4:24-cv-01454-JST) alleges Nvidia downloaded books from Anna's Archive and LibGen, uploaded pieces of the files to third parties and seeded them over BitTorrent, and shared books with Adobe in a 250-million-page "PDF Extraction Project" and with Cohere and Imbue; the court allowed the amended pleading, according to reports on the filing.
- **Not yet confirmed:** That Nvidia transferred the authors' own works, that Adobe, Cohere or Imbue received or used them, and the 250-million-page figure rest on the complaint's allegations; no court has ruled on the merits, and the reports do not include responses from Nvidia or Adobe.

</div>

## Background

The claim comes in an amended complaint, meaning an existing lawsuit has been expanded with new allegations rather than a new case being filed — the earlier complaint in the same matter is what the new filing builds on. Two technical points frame the dispute: shadow libraries such as LibGen and Anna's Archive host scanned books without publishers' permission, and a BitTorrent client "seeds" by uploading pieces of a file to other users, which is why the authors can argue Nvidia distributed the works rather than merely downloading them.

## Why it matters

The exposure alleged here goes beyond training on pirated text to distributing it: the complaint claims Nvidia's BitTorrent client uploaded and seeded book files to third parties, a distinct act from downloading. The benchmark for that risk is now concrete — a federal judge approved Anthropic's $1.5 billion settlement in July 2026, paying authors about $3,000 per book over pirated training copies — so teams should be able to document where a training corpus came from and how it was acquired before similar demands arrive. None of this is established against Nvidia; it remains an allegation that has yet to be tested in court.

## Further reading

- [Authors allege Nvidia seeded pirated books over BitTorrent ...](https://mlq.ai/news/authors-allege-nvidia-seeded-pirated-books-over-bittorrent-and-shared-them-with-adobe/)
- [NVIDIA Seeded Pirated Books and Shared Them With Adobe ...](https://www.torlock.com/news/11452/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege.html)
- [Authors allege NVIDIA shared pirated books with Adobe | Magica](https://magica.com/news/nvidia-authors-pirated-books-adobe-distribution-complaint)
- [Anthropic pays authors $1.5 billion to settle copyright ...](https://www.npr.org/2025/09/05/nx-s1-5529404/anthropic-settlement-authors-copyright-ai)
- [Judge approves a $1.5B Anthropic settlement over pirated ...](https://apnews.com/article/ai-anthropic-copyright-settlement-claude-books-bartz-74b140444023898aeba8579b6e9f0d63)

<div class="community" markdown="1">

## Community discussion: opinion, not evidence

Commenters read the filing as part of a wave of suits against AI companies that trained on LibGen, with one arguing that "basically now after the Anthropic settlement" every such company is being sued — an opinion, not an established legal outcome. Another raised the unresolved question of downstream liability for second-order data users like Adobe if the primary data aggregators are found liable.

</div>

{% endraw %}
