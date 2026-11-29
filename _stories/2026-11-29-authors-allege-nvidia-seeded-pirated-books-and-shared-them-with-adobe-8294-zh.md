---
layout: story
lang: zh
date: 2026-11-29 18:21:40 -0500
issue: "2026-11-29"
story_id: "authors-allege-nvidia-seeded-pirated-books-and-shared-them-with-adobe-8294"
permalink: "/zh/2026/11/29/authors-allege-nvidia-seeded-pirated-books-and-shared-them-with-adobe-8294/"
title: "作者指控 Nvidia 下载并传播盗版书籍，还分享给 Adobe"
dek: "一群作者在修订起诉状中指控，Nvidia 使用 aria2c 和 put.io 从 Anna's Archive、LibGen 等影子图书馆下载盗版书籍，并通过 BitTorrent 在上传过程中向第三方发送文件片段，在下载完成后继续做种。"
description: "一群作者在修订起诉状中指控，Nvidia 使用 aria2c 和 put.io 从 Anna's Archive、LibGen 等影子图书馆下载盗版书籍，并通过 BitTorrent 在上传过程中向第三方发送文件片段，在下载完成后继续做种。"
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

一群作者在修订起诉状中指控，Nvidia 使用 aria2c 和 put.io 从 Anna's Archive、LibGen 等影子图书馆下载盗版书籍，并通过 BitTorrent 在上传过程中向第三方发送文件片段，在下载完成后继续做种。起诉状还称，Nvidia 将这些盗版书籍分享给了 Adobe。

原告承认 Nvidia 采取了一些限制做种的措施，但称其并未完全停止上传。这些目前仍是诉讼中的单方指控，法院尚未作出认定。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 作者们在 Nazemian v. NVIDIA 案（美国加州北区联邦法院，案号 4:24-cv-01454-JST）中提交了第二份合并修订起诉书，指控 Nvidia 通过 BitTorrent 从 Anna's Archive、LibGen 等影子图书馆下载盗版书籍并进行做种（seeding）；法院已允许这份修订诉状继续推进——以上据 TorrentFreak 及 MLQ 对起诉书的报道。
- **尚未证实：** Nvidia 是否确实上传或做种、以及是否把盗版书籍交给 Adobe（报道提到的“PDF 提取项目”涉约 2.5 亿页）及 Cohere、Imbue，目前仅是原告的指控，尚无判决或 Nvidia 的回应；Magica 的报道也指出，涉及作者本人作品的传输尚未得到证明。

</div>

## 背景

影子图书馆（如 Anna's Archive、LibGen）指未经授权收录扫描图书并提供下载的站点；用 BitTorrent 下载时，客户端会一边从其他用户处取回文件分片，一边把已获得的分片上传给别人，下载完成后继续上传则称为“做种”（seeding）。这起指控出现在一份修正起诉书（amended complaint）中，意味着它是对既有诉讼的补充修订，而非法院裁决或认定。

## 为什么重要

这起指控把风险从“下载”延伸到“转发”：若作者的主张成立，把从影子图书馆取得的语料交给合作方（此处指 Adobe）本身就可能构成独立的侵权环节，因此审查对象不只是最初抓取数据的一方，还包括下游使用这些数据的公司。可量化的赔付基准已经出现——据美联社报道，一名联邦法官于 2026 年 7 月批准了 Anthropic 的 15 亿美元版权和解，按每本书约 3,000 美元向数千名作者赔付。对使用公开网页或影子图书馆语料训练模型的团队来说，现实动作是保留语料来源与对外流转的记录，以免在二次分发环节被单独追责。

## 后续看点

接下来可关注 Nvidia 对修订起诉状的回应，以及法院是否允许新增指控进入审理。

## 延伸阅读

- [Authors allege Nvidia seeded pirated books over BitTorrent ...](https://mlq.ai/news/authors-allege-nvidia-seeded-pirated-books-over-bittorrent-and-shared-them-with-adobe/)
- [NVIDIA Seeded Pirated Books and Shared Them With Adobe ...](https://www.torlock.com/news/11452/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege.html)
- [Authors allege NVIDIA shared pirated books with Adobe | Magica](https://magica.com/news/nvidia-authors-pirated-books-adobe-distribution-complaint)
- [Judge approves a $1.5B Anthropic settlement over pirated ...](https://apnews.com/article/ai-anthropic-copyright-settlement-claude-books-bartz-74b140444023898aeba8579b6e9f0d63)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

评论者更关注“二手数据”的责任：bonsai_spool 提出，Adobe 的“合法 LLM”数据究竟从何而来，以及如果上游数据聚合者被追责，像 Adobe 这样的下游用户会处于什么位置。Legend2440 则认为，在 Anthropic 和解之后，几乎所有用过 LibGen 的 AI 公司都会面临诉讼，但这只是评论者的判断。

</div>

{% endraw %}
