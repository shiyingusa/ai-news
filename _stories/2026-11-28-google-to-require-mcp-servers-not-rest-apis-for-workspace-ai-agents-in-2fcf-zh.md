---
layout: story
lang: zh
date: 2026-11-28 18:20:40 -0500
issue: "2026-11-28"
story_id: "google-to-require-mcp-servers-not-rest-apis-for-workspace-ai-agents-in-2fcf"
permalink: "/zh/2026/11/28/google-to-require-mcp-servers-not-rest-apis-for-workspace-ai-agents-in-2fcf/"
title: "谷歌据报要求 AI 智能体明年 2 月起经 MCP 服务器访问 Workspace"
dek: "据 The Information 报道，谷歌将自明年 2 月起要求 AI 智能体通过 MCP（Model Context Protocol，模型上下文协议）服务器访问 Gmail 及其他 Google 生产力应用…"
description: "据 The Information 报道，谷歌将自明年 2 月起要求 AI 智能体通过 MCP（Model Context Protocol，模型上下文协议）服务器访问 Gmail 及其他 Google 生产力应用…"
section: "ai-news"
rank: 202
edition: 2
section_rank: 2
score: 7.0
status: "Announced"
source_name: "The Information"
source_url: "https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps"
via: "Techmeme"
discussion_url: null
published_at: "2026-11-28T19:30:01+00:00"
tags: ["Google Workspace", "MCP", "AI agents", "developer tools", "API access"]
topics: ["google-workspace", "mcp", "ai-agents", "developer-tools", "api-access"]
order: "20261128-2-997"
image: "/assets/stories/2026-11-28/google-to-require-mcp-servers-not-rest-apis-for-workspace-ai-agents-in-2fcf-share.jpg"
art: "/assets/stories/2026-11-28/google-to-require-mcp-servers-not-rest-apis-for-workspace-ai-agents-in-2fcf.jpg"
thumb: "/assets/stories/2026-11-28/google-to-require-mcp-servers-not-rest-apis-for-workspace-ai-agents-in-2fcf-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g135a5df6a16aed238cbf5f534c43f8943d21b37272ce67e80a74cd52e779fc4799465700b553696cd14f76b92772114b1d92ed8fd71e97469f72a5d6f01eeedf_1280.jpg", "author": "Akela999", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/data-center-engine-room-2476790/", "provider": "Pixabay", "width": 4096, "height": 2160}
---

{% raw %}
<div class="story-lead" markdown="1">

据 The Information 报道，谷歌将自明年 2 月起要求 AI 智能体通过 MCP（Model Context Protocol，模型上下文协议）服务器访问 Gmail 及其他 Google 生产力应用，而不再允许直接走 REST API。受影响的是为 Workspace 构建助手和自动化的开发者：现有的 REST 接入方式需要改为经 MCP 服务器中转。

报道称这一调整在开发者中引发反弹，但没有披露具体的生效日、受限应用清单、迁移过渡期或谷歌的公开回应。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** Google Workspace 官方博客宣布 Workspace MCP 服务器与 CLI 于 2026 年 11 月 24 日正式可用，并明确要求构建 AI 智能体的开发者改用 MCP 服务器或 Workspace CLI 访问 Workspace 应用，2027 年 2 月 1 日起开始技术强制执行；官方称免费 Standard 层级覆盖 99% 以上的活跃开发者。
- **尚未证实：** 报道所称的“开发者强烈反对”目前仅出自 The Information 一家，未说明反对者的具体诉求与规模；对于 REST API 的最终去向，各报道说法不一——有报道称届时 Workspace REST 访问将被停用，另有报道称 REST 只是被划入标准配额、2027 年 4 月起按层级计费，Google 的公开表述未在可核实范围内澄清；管理员 API 管控时间表等细节也只来自二手技术博客。

</div>

## 背景

MCP（Model Context Protocol）是一套开放协议，让 AI 代理通过标准化的“服务器”调用外部工具与数据源，而不必为每个服务单独编写对接代码。在此之前，开发者要让代理读写 Gmail、日历、Drive 等 Workspace 应用中的用户数据，通常走的是各应用自己的 REST API 加 OAuth 授权，这条路径已积累了大量现有集成；Google 现在要做的，是把代理的接入方式从这条路径改到 MCP 服务器上。

## 为什么重要

对正在 Google Workspace 上构建 agent 的开发者来说，这次调整意味着现有基于 REST API 的 Gmail、日历等集成需要在二月前改用 MCP 服务器，属于强制迁移而非可选项。Google 在 11 月已把 Workspace MCP 服务器与官方 Workspace CLI 转为正式可用（GA），并配套了标准化的用量层级，因此迁移前应先核对现有 agent 的调用量是否落在新的层级范围内、以及 MCP 服务器授予的权限范围是否与原 REST 集成一致。

## 后续看点

关注 2 月该要求正式生效前后，谷歌是否发布正式的迁移文档和受限应用清单，以及是否因开发者反馈调整范围或时间表。

## 延伸阅读

- [Google Workspace Updates: Simplifying agent access while ...](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html)
- [Workspace Agents on REST Get Standard Quotas, Google Says](https://www.beri.net/article/google-workspace-mcp-servers-ga-agents-must-use-mcp-february-1-2027-rest-api-standard-tier-quotas-scaled-tier-billing-april-2027-admin-api-controls)
- [Google Workspace MCP Goes GA, REST APIs Sunset Feb 2027](https://emergent.sh/news/google-workspace-mcp-goes-ga-rest-apis-sunset)
- [Google Workspace Updates: Simplifying agent access while ...](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html)
- [Configure the Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers)

{% endraw %}
