---
layout: story
lang: zh
date: 2026-11-29 06:24:53 -0500
issue: "2026-11-29"
story_id: "digit-e-government-platform-has-critical-sql-injection-bug-over-1-000-94eb"
permalink: "/zh/2026/11/29/digit-e-government-platform-has-critical-sql-injection-bug-over-1-000-94eb/"
title: "印度电子政务平台 DIGIT 曝严重 SQL 注入漏洞"
dek: "《The Register》报道，印度免费电子政务平台 DIGIT（Digital Infrastructure for Governance Impact and Transformation）存在一个严重的 SQL 注入漏洞…"
description: "《The Register》报道，印度免费电子政务平台 DIGIT（Digital Infrastructure for Governance Impact and Transformation）存在一个严重的 SQL 注入漏洞…"
section: "tech-industry"
rank: 8
edition: 0
section_rank: 1
score: 8.0
status: "Available"
source_name: "The Register"
source_url: "https://www.theregister.com/security/2026/11/27/free-e-government-platform-that-serves-two-billion-people-in-ten-countries-has-critical-sql-injection-bug/5312449"
via: "Techmeme"
discussion_url: null
published_at: "2026-11-29T04:35:00+00:00"
tags: ["cybersecurity", "SQL injection", "e-government", "India", "DIGIT"]
topics: ["cybersecurity", "sql-injection", "e-government", "india", "digit"]
order: "20261129-0-991"
image: "/assets/stories/2026-11-29/digit-e-government-platform-has-critical-sql-injection-bug-over-1-000-94eb-share.jpg"
art: "/assets/stories/2026-11-29/digit-e-government-platform-has-critical-sql-injection-bug-over-1-000-94eb.jpg"
thumb: "/assets/stories/2026-11-29/digit-e-government-platform-has-critical-sql-injection-bug-over-1-000-94eb-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gabd72e820bd1fa7c7556db400eededa56f754e0fd59aba6bd8117f6043982c75306cef35a1b4fb4440923ebaaea76318a10fa549d86ffd0da24282cc27522fa4_1280.jpg", "author": "ColossusCloud", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/server-cloud-development-business-1235959/", "provider": "Pixabay", "width": 1980, "height": 1320}
---

{% raw %}
<div class="story-lead" markdown="1">

《The Register》报道，印度免费电子政务平台 DIGIT（Digital Infrastructure for Governance Impact and Transformation）存在一个严重的 SQL 注入漏洞，可能泄露数据。该平台在 10 个国家有超过 1,000 个在用部署，服务人口最多可达 20 亿，相关部署被要求尽快打补丁。

报道没有说明漏洞是否已被利用，也没有给出具体补丁版本或修复时间表。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据《The Register》记者 Simon Sharwood 报道，印度免费电子政务平台 DIGIT（Digital Infrastructure for Governance Impact and Transformation）存在一个被评定为严重的 SQL 注入漏洞，该平台据称部署在 10 个国家、覆盖多达 20 亿人，超过 1000 个在线实例需要打补丁。
- **尚未证实：** 报道未给出该漏洞的 CVE 编号、修复版本或补丁发布方，也未说明漏洞是否已被利用；“20 亿人”“10 个国家”“1000 多个部署”均为报道自身引用的数字，尚无平台维护方声明或独立安全研究予以确认。

</div>

## 背景

DIGIT（Digital Infrastructure for Governance Impact and Transformation）是印度推出的免费电子政务平台，据《Register》报道，它已在 10 个国家拥有 1000 多个正在运行的部署实例，服务人口最多可达 20 亿。SQL 注入是一类常见漏洞：应用程序把用户输入直接拼进数据库查询语句，攻击者只要在输入里嵌入构造好的 SQL 片段，就能让系统执行本不该执行的查询，从而读取、篡改或删除后台数据，报道称该漏洞可能导致数据泄露。正因为各国机构部署的是同一套代码，一处缺陷便同时存在于上千个实例中，修补需要各部署方各自完成。

## 为什么重要

对正在运行 DIGIT 的机构和地方政府来说，这条披露把问题从“代码缺陷”变成了各自必须完成的运维动作：报道说有 1,000 多个在用部署需要打补丁，而 DIGIT 是免费、由各部署方自行托管的平台，修复速度取决于每个机构自己的响应，不会由某个厂商统一推送。SQL 注入能直接读取数据库内容，涉及税务、许可、市政服务等业务的实例一旦暴露在公网，存放在其中的公民数据就面临被读取的风险。因此最实际的优先项是先确认实例是否对外可达，再按上游修复方案更新，并检查数据库访问日志中是否存在异常查询。

## 后续看点

后续可核查的是 DIGIT 维护方是否发布补丁版本和修复公告，以及是否有安全机构确认该漏洞已被在野利用。

{% endraw %}
