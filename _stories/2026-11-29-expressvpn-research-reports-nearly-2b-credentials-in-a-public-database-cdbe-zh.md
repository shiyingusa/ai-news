---
layout: story
lang: zh
date: 2026-11-29 18:21:40 -0500
issue: "2026-11-29"
story_id: "expressvpn-research-reports-nearly-2b-credentials-in-a-public-database-cdbe"
permalink: "/zh/2026/11/29/expressvpn-research-reports-nearly-2b-credentials-in-a-public-database-cdbe/"
title: "ExpressVPN 研究称一公开数据库暴露近 20 亿条凭据"
dek: "ExpressVPN 的一项研究称，一个可公开访问的数据库暴露了近 20 亿条登录凭据（用户名与密码的组合）。"
description: "ExpressVPN 的一项研究称，一个可公开访问的数据库暴露了近 20 亿条登录凭据（用户名与密码的组合）。"
section: "tech-industry"
rank: 204
edition: 2
section_rank: 1
score: 7.0
status: "Released"
source_name: "expressvpn.com"
source_url: "https://www.expressvpn.com/research/2billion-credentials-exposed"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50690043"
published_at: "2026-11-29T17:26:09+00:00"
tags: ["data breach", "credential exposure", "cybersecurity", "privacy", "ExpressVPN"]
topics: ["data-breach", "credential-exposure", "cybersecurity", "privacy", "expressvpn"]
order: "20261129-2-995"
image: "/assets/stories/2026-11-29/expressvpn-research-reports-nearly-2b-credentials-in-a-public-database-cdbe-share.jpg"
art: "/assets/stories/2026-11-29/expressvpn-research-reports-nearly-2b-credentials-in-a-public-database-cdbe.jpg"
thumb: "/assets/stories/2026-11-29/expressvpn-research-reports-nearly-2b-credentials-in-a-public-database-cdbe-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gc14755f9e0fcf2a2afac3402b0b4d30964d50e679d1bd00ec9d7056391aabb1d56012d7116784d84a7e8df0cce2679d3f46497e26739fa1bf8661d0d28db1d85_1280.jpg", "author": "ColossusCloud", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/server-cloud-development-business-1235959/", "provider": "Pixabay", "width": 1980, "height": 1320}
---

{% raw %}
<div class="story-lead" markdown="1">

ExpressVPN 的一项研究称，一个可公开访问的数据库暴露了近 20 亿条登录凭据（用户名与密码的组合）。报告没有说明该数据库由谁搭建或持有、这批凭据是新的泄露还是从以往泄露事件中汇集而来、涉及哪些服务，也没有提到任何补救或下架措施。

因此在现有信息下，无法判断哪些账号实际受影响，也无法确认该数据集是否已被 Have I Been Pwned 等泄露查询服务收录。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** ExpressVPN 发布的研究称，安全研究员 Jeremiah Fowler 发现了一个无需密码、未加密即可公开访问的数据库，内含 8,471 个文件夹、约 20 亿条凭据记录，且多为明文存储；Cybernews 与 How-To Geek 的报道也描述了同一规模和结构，并称该数据集聚合了多起数据泄露的成果。
- **尚未证实：** 该数据库究竟属于地下凭据交易市场还是合法的研究数据集，目前只有“两种可能”的说法；这些凭据是全新泄露还是旧泄露的再聚合、涉及哪些具体服务或平台、是否已通知受影响方或纳入 Have I Been Pwned 等泄露索引，以及数据库当前是否已下线，报道均未给出确证。

</div>

## 背景

这类被公开暴露的数据库通常是“集合库”（combolist）：把历史上多次泄露的用户名与密码汇总到一起，攻击者再用它进行“撞库”（credential stuffing），也就是拿同一组账号密码去批量尝试登录其他网站。据 HowToGeek 报道，安全研究员 Jeremiah Fowler 发现的这个库包含 8,471 个文件夹、约 20 亿条凭据记录，且既没有密码保护也没有加密；Wccftech 则称其中仅与 Gmail 相关的记录就超过 6.08 亿条。因此判断这类事件的实际风险，关键在于其中有多少是新增泄露、有多少只是旧泄露的重新打包。

## 为什么重要

对普通用户来说，这类大规模凭据集的实际影响取决于两点：它是否被 Have I Been Pwned 等查询服务索引，从而让用户按邮箱自查；以及其中是否包含仍在使用、且被跨站复用的密码。由于报告未披露来源、受影响服务与时间范围，读者目前无法据此判断自己的账号是否在内，只能等待第三方索引或后续披露。

## 后续看点

值得留意该数据集是否会被 Have I Been Pwned 收录并开放查询，以及 ExpressVPN 或其他机构是否补充公布数据库归属、受影响服务名单与泄露时间范围。

## 延伸阅读

- [Massive Password Leak Exposes Nearly 2 Billion Login Records...](https://wccftech.com/massive-password-leak-exposes-nearly-2-billion-login-records-including-amazon-google-netflix-and-paypal-credentials-even-2fa-may-not-be-enough/)
- [2 billion passwords are exposed , and multiple malware strains are...](https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/)
- [2 Billion Credentials Exposed in Massive Database Leak](https://www.expressvpn.com/research/2billion-credentials-exposed)
- [2 Billion Records Exposed in Massive Credential Leak | Cybernews](https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/)
- [2 billion passwords are exposed, and multiple malware strains ...](https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

有评论者询问这份数据集是否已被、或能否被 Have I Been Pwned 收录，以便用户自查；也有人问如何把这份数据导入自己的数据库。另有评论提到用 Syncthing 配合 KeePass 管理密码，并贴出《连线》一篇关于 30 亿用户名和密码的报道链接，但该链接所述内容未在本条目中得到核实。

</div>

{% endraw %}
