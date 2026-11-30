---
layout: story
lang: en
date: 2026-11-30 06:26:11 -0500
issue: "2026-11-30"
story_id: "anthropic-mcp-update-bundles-skills-adds-background-agent-tasks-qbitai-1141"
permalink: "/2026/11/30/anthropic-mcp-update-bundles-skills-adds-background-agent-tasks-qbitai-1141/"
title: "Anthropic MCP update bundles Skills, adds background agent tasks, QbitAI reports"
dek: "QbitAI reports that Anthropic has updated MCP (Model Context Protocol) so an MCP server can bundle its own Agent Skills — packaged workflow instructions and reference files built around a SKILL.md file…"
description: "QbitAI reports that Anthropic has updated MCP (Model Context Protocol) so an MCP server can bundle its own Agent Skills — packaged workflow instructions and reference files built around a SKILL.md file…"
section: "ai-news"
rank: 5
edition: 0
section_rank: 5
score: 7.0
status: "Released"
source_name: "QbitAI (量子位)"
source_url: "https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&mid=2247950054&idx=3&sn=b8c5f23c9e3cc3c0bfced6eef606c8e7"
via: null
discussion_url: null
published_at: "2026-11-30T05:10:00+00:00"
tags: ["MCP", "Anthropic", "AI agents", "developer tools", "Skills"]
topics: ["mcp", "anthropic", "ai-agents", "developer-tools", "skills"]
order: "20261130-0-994"
image: "/assets/stories/2026-11-30/anthropic-mcp-update-bundles-skills-adds-background-agent-tasks-qbitai-1141-share.jpg"
art: "/assets/stories/2026-11-30/anthropic-mcp-update-bundles-skills-adds-background-agent-tasks-qbitai-1141.jpg"
thumb: "/assets/stories/2026-11-30/anthropic-mcp-update-bundles-skills-adds-background-agent-tasks-qbitai-1141-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gd7cad9aca2c87c37c8fe04427bd696ad2470e692b8ebcb7d1bda2f45db6f02fd7dd411cfa46cbd27963c9220d7f05a4740d7495fe528a60d4b756238966ae750_1280.jpg", "author": "blickpixel", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/drill-milling-milling-machine-tool-444510/", "provider": "Pixabay", "width": 5560, "height": 3752}
---

{% raw %}
<div class="story-lead" markdown="1">

QbitAI reports that Anthropic has updated MCP (Model Context Protocol) so an MCP server can bundle its own Agent Skills — packaged workflow instructions and reference files built around a SKILL.md file — and Claude or Claude Code can load them only when needed; connectors and Skills also now sit under one plugin entry point. The feature, Skills over MCP, is in public beta and on by default for Pro, Max and Ultra users, while Team accounts need an administrator to enable it and Enterprise support is promised later.

Anthropic also officially launched MCP Tasks, which lets a server run long-running or multi-step agent loops in the background and return results later, and Elicitation, which lets it pause and ask the user for information; both are available to Pro, Max and Ultra users and rolling out to Team and Enterprise. File Uploads for PDFs, spreadsheets and images is still upcoming, and two years after introducing MCP, Anthropic says the protocol's SDK downloads exceed 700 million a month with more than 10,000 Claude MCP connectors.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Anthropic's own announcement confirms Skills over MCP is in public beta in Claude, and that Tasks and Elicitation are now generally available in Claude and Claude Code for Pro, Max and Ultra plans, rolling out to Team and Enterprise organizations, with File Uploads still to come.
- **Not yet confirmed:** the finer details in QbitAI's report rest on the vendor's word and were not independently tested — the specific protocol endpoints (skills/list, skills/get, resources/directory/read), the claim that these features are enabled by default for Pro, Max and Ultra users, that Enterprise support will follow later, and that MCP servers can run an entire agent loop server-side. The figures cited (over 700 million monthly MCP SDK downloads, more than 10,000 Claude connectors) come from Anthropic's own statistics, and no independent benchmark or third-party measurement of Skills over MCP is available.

</div>

## Background

MCP (Model Context Protocol), which Anthropic first released in November 2024, standardizes how a model connects to external tools and data sources — for example, letting Claude read a GitHub repository, open issues, or submit pull requests. Skills address a different gap: they package procedural know-how (workflows, business rules, scripts, and reference files) around a SKILL.md file that the model loads only when a task calls for it, since tool names and parameter descriptions alone cannot convey how a job should be done. The two were previously configured separately, so when an MCP server changed its tool interface, the matching Skill could drift out of date, and users were not guaranteed to hold the current version.

## Why it matters

For developers who ship MCP servers, the practical gain is that a server's tool interface and its operating instructions can now be updated and delivered together, and one server can supply different Skills based on the user's account or organization. The underlying Agent Skills format is unchanged — SKILL.md remains the core file — so existing Skills can be reused rather than rewritten; the main gaps are that Enterprise Claude accounts are not yet covered and Team administrators must opt in.

## What to watch

Watch Anthropic's release notes for the end of the Skills over MCP public beta, the promised Enterprise support, and the release of File Uploads; the report gives no dates for any of them.

## Further reading

- [MCP servers can now ship skills , run tasks ... | Claude by Anthropic](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more)

{% endraw %}
