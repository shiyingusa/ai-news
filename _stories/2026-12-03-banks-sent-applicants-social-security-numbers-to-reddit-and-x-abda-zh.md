---
layout: story
lang: zh
date: 2026-12-03 18:23:29 -0500
issue: "2026-12-03"
story_id: "banks-sent-applicants-social-security-numbers-to-reddit-and-x-abda"
permalink: "/zh/2026/12/03/banks-sent-applicants-social-security-numbers-to-reddit-and-x-abda/"
title: "美国银行被指将社保号共享给 Reddit 和 X 等广告平台"
dek: "TechCrunch 12月3日报道，研究人员发现，美国银行账户申请人的社会安全号码（SSN）和个人信息被传输给包括 Reddit 和 X 在内的科技与广告公司，至少一家银行在发现问题后移除了收集数据的代码。"
description: "TechCrunch 12月3日报道，研究人员发现，美国银行账户申请人的社会安全号码（SSN）和个人信息被传输给包括 Reddit 和 X 在内的科技与广告公司，至少一家银行在发现问题后移除了收集数据的代码。"
section: "tech-industry"
rank: 209
edition: 2
section_rank: 1
score: 8.0
status: "Demonstrated"
source_name: "TechCrunch"
source_url: "https://techcrunch.com/2026/12/03/us-banks-are-sharing-social-security-numbers-with-advertising-giants-reddit-and-x/"
via: null
discussion_url: null
published_at: "2026-12-03T22:10:01+00:00"
tags: ["privacy", "security incident", "ad tech", "banking", "data sharing"]
topics: ["privacy", "security-incident", "ad-tech", "banking", "data-sharing"]
order: "20261203-2-990"
image: "/assets/stories/2026-12-03/banks-sent-applicants-social-security-numbers-to-reddit-and-x-abda-share.jpg"
art: "/assets/stories/2026-12-03/banks-sent-applicants-social-security-numbers-to-reddit-and-x-abda.jpg"
thumb: "/assets/stories/2026-12-03/banks-sent-applicants-social-security-numbers-to-reddit-and-x-abda-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gfa7af86fff12ec87f3829376c3143053573ff8fd789dcb37209aea9009cdf58868558211d50ee73aa7f4f736463be778319a86c4aa5cf5801f54db40ef0f68c1_1280.jpg", "author": "TheDigitalArtist", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/cyber-security-internet-network-4610993/", "provider": "Pixabay", "width": 3000, "height": 2000}
---

{% raw %}
<div class="story-lead" markdown="1">

TechCrunch 12月3日报道，研究人员发现，美国银行账户申请人的社会安全号码（SSN）和个人信息被传输给包括 Reddit 和 X 在内的科技与广告公司，至少一家银行在发现问题后移除了收集数据的代码。报道没有点名涉事银行，也未说明受影响人数、数据传输持续了多久，或是否已通知监管机构和申请人。

银行开户页面通常会嵌入第三方分析或广告跟踪代码；如果这些代码读取表单字段，用户输入的敏感信息就可能被发往第三方服务器。上述细节主要来自 TechCrunch 的报道，目前尚无银行、平台或监管机构的独立确认。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据 TechCrunch 报道，研究人员发现，银行开户申请人的社会安全号码（SSN，美国用于税务、就业和开户等的九位个人识别号）及个人信息被数据采集代码传输给包括 Reddit 和 X 在内的科技与广告公司；至少一家银行在得知后移除了这段代码。
- **尚未证实：** 报道未点名是哪家银行、涉及多少申请人、是否有其他银行存在同样的代码，也没有说明 Reddit 和 X 是否知情接收这些数据；事件发生时间、监管机构是否介入，以及银行和广告平台方面的回应，均未获独立信源证实。

</div>

## 背景

美国银行的开户申请页面通常嵌入第三方广告与营销脚本（即“追踪像素”，一段在用户浏览器里运行的代码），用于统计广告投放效果。这类脚本在申请人填写表单时直接读取输入内容，理论上可以把社保号等字段一并回传给广告平台。据研究人员发现并由 TechCrunch 报道，超过六家美国银行在在线开户过程中实时向 Reddit、X 等第三方发送申请人的邮箱、电话乃至社保号。

## 为什么重要

对申请开户的人来说，SSN 一旦被发送到广告平台的数据管线，就无法靠改密码或销户收回，只能依赖银行和平台删除数据并监控滥用；对银行和开发者来说，上线任何第三方标签前都应审计它能读取哪些表单字段，并在传输层屏蔽敏感输入。报道只确认至少一家银行移除了代码，其他银行是否仍在共享并未说明。

## 后续看点

接下来可核查的是：是否有银行或监管机构公开涉事机构名称、受影响人数，以及 Reddit 和 X 是否确认收到或处理过这些数据。

## 延伸阅读

- [US banks are sharing Social Security numbers with advertising ...](https://techcrunch.com/2026/12/03/us-banks-are-sharing-social-security-numbers-with-advertising-giants-reddit-and-x/)
- [US banks shared applicant data with Reddit and X — TechCrunch](https://ua.news/en/dovkolo-svitu/banki-ssha-peredavali-dani-zaiavnikiv-platformam-reddit-i-x-za-danimi-doslidnikiv-techcrunch)
- [Researchers allege US banks share SSNs with Reddit and X ...](https://tldr.tech/story/22f04b9f-941c-497f-9188-1c40cd523fb6)

{% endraw %}
