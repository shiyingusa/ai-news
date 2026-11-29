---
layout: story
lang: en
date: 2026-11-29 06:23:43 -0500
issue: "2026-11-29"
story_id: "digit-e-government-platform-has-critical-sql-injection-bug-over-1-000-94eb"
permalink: "/2026/11/29/digit-e-government-platform-has-critical-sql-injection-bug-over-1-000-94eb/"
title: "DIGIT e-government platform has critical SQL injection bug, over 1,000 deployments affected"
dek: "India's free e-government platform DIGIT (Digital Infrastructure for Governance Impact and Transformation) contains a critical SQL injection flaw, according to The Register's Simon Sharwood."
description: "India's free e-government platform DIGIT (Digital Infrastructure for Governance Impact and Transformation) contains a critical SQL injection flaw, according to The Register's Simon Sharwood."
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

India's free e-government platform DIGIT (Digital Infrastructure for Governance Impact and Transformation) contains a critical SQL injection flaw, according to The Register's Simon Sharwood. The bug can leak data from installations of the platform, which the report says is used across 10 countries and serves up to 2 billion people, and more than 1,000 live deployments are said to need patching.

SQL injection is a class of defect in which attacker-supplied input is interpreted as database commands, letting an intruder read or alter stored records. The report describes the exposure and the need to patch; it does not document exploitation in the wild or a released fix, and no CVE identifier or patch version is given.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** The Register's Simon Sharwood reported that DIGIT — India's free Digital Infrastructure for Governance Impact and Transformation platform, described as serving up to 2 billion people across 10 countries — contains a critical SQL injection flaw, and that more than 1,000 live deployments need to patch. The report states the bug can leak data.
- **Not yet confirmed:** The report as summarized gives no CVE identifier, no CVSS score, no affected version numbers or patch release, and no statement from the DIGIT maintainers or the Indian government. There is no indication that the flaw has been exploited in the wild, and the figures of 1,000+ deployments, 10 countries and 2 billion people are the report's characterization rather than an independently audited count; readers should treat exploitation status and fix availability as open questions.

</div>

## Background

DIGIT — Digital Infrastructure for Governance Impact and Transformation — is a free e-government software platform that countries and municipalities deploy to run public services; The Register reports it is in use across 10 countries in deployments reaching up to 2 billion people, with more than 1,000 live installations. A SQL injection flaw is a class of bug in which text a user supplies to a web form or API is passed into a database query without proper sanitization, so crafted input can make the database return or alter records it should not. Because a platform like DIGIT sits under many separate government deployments, a single flaw in the shared code has to be fixed by every operator running it, not just by the original publisher.

## Why it matters

More than 1,000 live DIGIT deployments across 10 countries now have to locate and patch the affected code, since the flaw can expose the citizen data those systems hold. Because DIGIT is distributed free and run by individual municipal and state bodies rather than a single operator, patching depends on each deployment team acting — and The Register's report documents no exploitation in the wild, so there is no confirmed evidence yet of data actually being taken.

## What to watch

Watch for a CVE identifier and patched DIGIT release from the platform's maintainers, and for any confirmed reports of the flaw being exploited in live deployments.

{% endraw %}
