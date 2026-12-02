---
layout: story
lang: zh
date: 2026-12-02 18:25:53 -0500
issue: "2026-12-02"
story_id: "nsa-advisory-sets-2027-and-2030-post-quantum-migration-markers-265a"
permalink: "/zh/2026/12/02/nsa-advisory-sets-2027-and-2030-post-quantum-migration-markers-265a/"
title: "NSA 敦促加速后量子密码迁移，Filippo 解读现实约束"
dek: "美国国家安全局（NSA）周三发布指引，敦促联邦机构以及国家安全系统（NSS）的供应商加快向后量子密码迁移，理由是竞争对手已在收集加密数据，准备日后解密。"
description: "美国国家安全局（NSA）周三发布指引，敦促联邦机构以及国家安全系统（NSS）的供应商加快向后量子密码迁移，理由是竞争对手已在收集加密数据，准备日后解密。"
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

美国国家安全局（NSA）周三发布指引，敦促联邦机构以及国家安全系统（NSS）的供应商加快向后量子密码迁移，理由是竞争对手已在收集加密数据，准备日后解密。密码学家 Filippo Valsorda 对这份指引的解读引发讨论：评论者引述的文件文本称，从 2027 年起，新的国家安全系统产品不得在烧录的信任根（设备出厂时固化的根证书或密钥）中使用非抗量子原语，到 2030 年底，所有在用设备都应完全支持抗量子算法，RSA 在 3072 位以上仍被暂时允许。

这属于指引，并非有约束力的法规，适用范围限于国家安全系统，而非商用市场。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 美国国家安全局（NSA）公开发布指导意见，敦促国家安全系统（NSS）的联邦机构与供应商加快迁移到抗量子密码，理由是对手已在收集加密数据以备日后解密（Nextgov/FCW 报道，NSA 新闻稿佐证）。NSA 自己的公告称，依据 CNSSP 15 政策，2027 年起所有新的商用 NSS 必须能够支持抗量子算法，无法支持的传统系统须在 2030 年前淘汰；NSA 另在近期公告中要求优先处理固件签名与硬件信任根，因为这类组件采购后难以或无法更新。
- **尚未证实：** NSA 未公开说明此次“加快”背后是否出现了新的量子攻击进展——评论中有人猜测存在未公开的研究结果，但这只是个人推测。各来源对最终时限的说法并不一致：NSA 新闻稿与评论引用的政策原文指向“2030 年底前所有在用设备全面支持抗量子算法”，而行业解读称 CNSA 2.0 的分类别截止时间一直排到 2033 年 12 月 31 日完成全面迁移，两个日期孰为整体过渡终点，公开材料未给出统一答案。此外，该指导只约束国家安全系统，对普通商用系统不具强制力；反对“这不过是重申 2016 年以来建议”的观点也仅来自评论区，未获独立评估。

</div>

## 背景

美国国家安全系统（NSS）的抗量子迁移以 NSA 主导的 CNSA 2.0 算法套件为准，并通过 CNSSP 15 政策文件落地：自 2027 年 1 月 1 日起，新采购的 NSS 必须符合 CNSA 2.0，而全面换用其规定算法的时间点定在 2031 年底（据 Elisity、Keyfactor 对该政策的梳理）。正是这套已经写进采购日历的时间表，让 NSA 此次“加快迁移”的呼吁有了具体的合规落点。

## 为什么重要

最直接的压力落在供应链厂商：2027 年的节点意味着新产品要在一年多内把 RSA/ECC 从信任根中换掉，而不是只升级协议层。对普通运维人员，评论者 ramblurr 指出可动的空间有限：TLS 可以配置 X25519MLKEM768 混合密钥交换，但 Let's Encrypt 等 CA 尚未提供后量子认证；SSH 侧目前也没有商用硬件密钥支持 ML-DSA 或混合方案，只能等厂商跟进。

## 后续看点

第一个可检验的节点是 2027 年：届时新的国家安全系统产品不得再使用基于非抗量子原语的烧录信任根；到 2030 年底，全部在用设备都要支持抗量子算法。

## 本事件的相关报道

- 2026-12-02 · FCW: [NSA urges a faster shift to post-quantum cryptography for national security systems, saying adversaries are already collecting encrypted data to decrypt later (David DiMolfetta/Nextgov/FCW)](https://www.nextgov.com/cybersecurity/2026/12/nsa-urges-faster-shift-quantum-resistant-encryption-national-security-systems/417516/)
- 2026-12-02 · words.filippo.io: [What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/)

## 延伸阅读

- [EO 14412: the post - quantum cryptography executive order | Elisity](https://www.elisity.com/blog/post-quantum-cryptography-executive-order-eo-14412)
- [Post - Quantum Readiness for Software Vendors](https://www.keyfactor.com/blog/post-quantum-readiness-for-software-vendors-the-timeline-is-now-written-down/)
- [PQC Deadlines Tracker: NIST, NSA , NCSC, EU Dates](https://nhimg.org/pqc-deadlines-tracker)
- [NSA Announces Post-Quantum Cryptography Measures to Safeguard ...](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/)
- [NSA Advises Immediate Transition to Post-Quantum Cryptography ...](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [Quantum-Proof with CNSA 2.0: What Defense Contractors Need ...](https://www.encryptionconsulting.com/quantum-proof-with-cnsa-2-0/)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

评论者 BoppreH 认为，这份算法清单基本是 2016 年以来 CNSA 2.0 建议的重申（RSA 至少 3072 位、回避 256 位椭圆曲线），真正新增的只是允许混合模式，因此这篇解读可能"想得太多"；leishman 补充说，NSA 自 2015 年起就把 384 位椭圆曲线作为基线。另有从事量子计算的评论者猜测，NSA 提速的背后可能存在未公开的量子攻击资源削减结果，但这只是个人推测。

</div>

{% endraw %}
