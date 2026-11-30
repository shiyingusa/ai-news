---
layout: story
lang: zh
date: 2026-11-30 06:27:48 -0500
issue: "2026-11-30"
story_id: "anthropic-mcp-update-bundles-skills-adds-background-agent-tasks-qbitai-1141"
permalink: "/zh/2026/11/30/anthropic-mcp-update-bundles-skills-adds-background-agent-tasks-qbitai-1141/"
title: "MCP两周年更新：服务器自带Skills，Tasks可跑Agent循环"
dek: "Anthropic 在 MCP（Model Context Protocol，让模型连接外部工具和数据的协议）发布两周年之际宣布，MCP 服务器现在可以直接携带 Skills：Claude 接入后按需加载对应内容…"
description: "Anthropic 在 MCP（Model Context Protocol，让模型连接外部工具和数据的协议）发布两周年之际宣布，MCP 服务器现在可以直接携带 Skills：Claude 接入后按需加载对应内容…"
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

Anthropic 在 MCP（Model Context Protocol，让模型连接外部工具和数据的协议）发布两周年之际宣布，MCP 服务器现在可以直接携带 Skills：Claude 接入后按需加载对应内容，开发者更新服务器时 Skills 也随之更新，不必再分头寻找配套版本。该功能名为 Skills over MCP，已在 Claude 和 Claude Code 中开启公开 Beta，Pro、Max、Ultra 用户默认开启，Team 用户需管理员启用，Enterprise 版本将在后续支持。

协议为此新增 skills/list、skills/get 和可选的 resources/directory/read 接口，Skill 文件本身仍通过原有的 resources/read 读取，沿用 Agent Skills 的 SKILL.md 规范，无需重新设计文件格式。同期，MCP Tasks（把耗时任务交给服务器在后台执行，服务器可运行完整的 Agent 循环）与 Elicitation（任务中途向用户索取输入或确认）已在 Claude 和 Claude Code 正式上线，面向 Pro、Max、Ultra 开放并逐步推向 Team 和 Enterprise；文件上传（File Uploads）则尚未上线。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** Anthropic 官方文章称，Skills over MCP 已在 Claude 进入公开 Beta；Tasks 和 Elicitation 已在 Claude 与 Claude Code 面向 Pro、Max、Ultra 正式开放，并正在向 Team 和 Enterprise 推广；File Uploads 仍属即将推出（tool-2-1）。
- **尚未证实：** Skills over MCP 对 Pro、Max、Ultra 默认开启、Team 需管理员启用、Enterprise 后续支持等具体安排仅来自量子位的报道，Anthropic 官方摘要未逐项说明；MCP 服务器可自行运行完整 Agent 循环、按账号或组织下发不同 Skill，以及 MCP SDK 月下载量超 7 亿次、Claude 的 MCP 连接器超 1 万个，均无独立验证（tool-2-1、tool-2-2）。

</div>

## 背景

MCP 由 Anthropic 于 2024 年 11 月首次发布，解决的是让模型连接外部工具和数据源的问题，例如接入 GitHub 后读取仓库、创建 Issue。它并不负责「怎么把工具用好」——业务流程、操作规范和参考资料原本由另一套 Agent Skills 规范承载，核心是记录技能名称、描述和指令的 SKILL.md 文件以及随附脚本。在此之前，MCP 服务器和配套 Skill 往往要分别配置，服务器更新工具接口后，用户手里的 Skill 版本也不一定同步。

## 为什么重要

对同时维护 MCP 服务器和配套 Skill 的开发者来说，此前工具接口一改、Skill 里的操作流程就得跟着改，用户手里的版本还未必最新，这种版本不一致问题现在由服务器端统一分发解决；Shopify、HubSpot、Atlassian 已用上该能力，Carta 准备加入。实际落地仍有条件：Team 需管理员开启、Enterprise 尚未支持，且 Claude 只在需要时加载单个 Skill，不会把服务器里所有工作指南一次性塞进上下文。

## 后续看点

关注 File Uploads 的具体上线时间，以及 Enterprise 版本何时获得 Skills over MCP、Tasks 与 Elicitation 支持——Anthropic 目前只给出“近期”和“后续”的说法，没有确切日期。

## 延伸阅读

- [MCP servers can now ship skills , run tasks ... | Claude by Anthropic](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more)
- [Anthropic Lets MCP Servers Ship Skills as the... - SimpMusic Blog](https://www.simpmusic.org/blogs/anthropic-mcp-skills-tasks-protocol-turns-two)

{% endraw %}
