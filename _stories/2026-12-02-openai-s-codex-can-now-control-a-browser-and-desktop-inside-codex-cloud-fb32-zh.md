---
layout: story
lang: zh
date: 2026-12-02 06:33:23 -0500
issue: "2026-12-02"
story_id: "openai-s-codex-can-now-control-a-browser-and-desktop-inside-codex-cloud-fb32"
permalink: "/zh/2026/12/02/openai-s-codex-can-now-control-a-browser-and-desktop-inside-codex-cloud-fb32/"
title: "Codex 可在 Codex Cloud 内控制浏览器与桌面"
dek: "据 The Decoder 报道，OpenAI 的编程智能体 Codex 现在可以在 Codex Cloud 中控制浏览器和桌面，从而能自主构建并测试网页应用。"
description: "据 The Decoder 报道，OpenAI 的编程智能体 Codex 现在可以在 Codex Cloud 中控制浏览器和桌面，从而能自主构建并测试网页应用。"
section: "ai-news"
rank: 8
edition: 0
section_rank: 8
score: 7.0
status: "Released"
source_name: "The Decoder"
source_url: "https://the-decoder.com/codex-gains-browser-and-desktop-control-letting-it-build-and-test-web-apps-autonomously/"
via: null
discussion_url: null
published_at: "2026-12-01T12:28:12+00:00"
tags: ["OpenAI Codex", "AI coding agents", "browser automation", "desktop control", "Codex Cloud"]
topics: ["openai-codex", "ai-coding-agents", "browser-automation", "desktop-control", "codex-cloud"]
order: "20261202-0-991"
image: "/assets/stories/2026-12-02/openai-s-codex-can-now-control-a-browser-and-desktop-inside-codex-cloud-fb32-share.jpg"
art: "/assets/stories/2026-12-02/openai-s-codex-can-now-control-a-browser-and-desktop-inside-codex-cloud-fb32.jpg"
thumb: "/assets/stories/2026-12-02/openai-s-codex-can-now-control-a-browser-and-desktop-inside-codex-cloud-fb32-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g8b573e3c4be93ef829219b6fda88090c2cdf6e425a5a9fac8beca0448c4770218e803b535f242c1424e1fbd455bec4fa4cd0a0168585e697f921fcba50b60d62_1280.jpg", "author": "Tho-Ge", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/server-technology-computer-7014547/", "provider": "Pixabay", "width": 6000, "height": 4000}
---

{% raw %}
<div class="story-lead" markdown="1">

据 The Decoder 报道，OpenAI 的编程智能体 Codex 现在可以在 Codex Cloud 中控制浏览器和桌面，从而能自主构建并测试网页应用。报道把这一能力描述为对自主编程智能体范围的扩展，受益者是在 Codex Cloud 中工作的开发者。

该报道未给出模型或产品版本号、上线范围、价格，也没有说明该能力是否对所有用户开放；它属于转述而非 OpenAI 的一手说明。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据 The Decoder 报道并在文中注明 OpenAI 在 X 上发布的消息，Codex 现在可以在 Codex Cloud 内操控浏览器和桌面，任务在用户关闭笔记本电脑后仍继续在 OpenAI 的虚拟机上运行；WindowsForum 称，随公告发布的演示片段中，Codex 从零构建了一款 2D 格斗游戏并在手机尺寸的浏览器视口中测试，还依照客户构建与支持工单的复现步骤自主定位并修补了一个 UI 缺陷。
- **尚未证实：** OpenAI 未通过官方博客或文档给出该能力的具体可用范围与开放时间，第三方博客 explainx 提到的 Plus、Pro、Business 订阅层级使用路径、私有 HTTPS 预览和 SSH 进入虚拟机等细节均未获 OpenAI 确认；目前也没有独立测评验证其在真实项目中的成功率、延迟或计费方式。

</div>

## 背景

Codex 是 OpenAI 的编程智能体（coding agent）：开发者把任务交给它，它便读写代码、运行命令和测试。Codex Cloud 是它在云端沙箱中执行任务的形态。此前这类智能体主要通过命令行验证代码——运行测试、查看日志——却看不到网页实际渲染出来的样子，因此界面类问题只能靠人眼确认。据 OpenAI 自己的 Codex Cloud 更新说明，现在 Codex 可以在云端的浏览器和桌面环境中操作，用来构建和测试功能，或复现缺陷（bug）。

## 为什么重要

如果该能力按描述可用，开发者可以把“改代码—在浏览器里跑起来—看结果—再改”的循环交给 Codex Cloud 自己完成，而不必人工在本地启动应用并逐页点击验证。实际使用前需要留意：报道没有说明该能力是否默认开启、是否限制可访问的网站与桌面环境，也没有给出任何独立测试结果。

## 后续看点

值得关注 OpenAI 官方文档是否给出该能力的具体版本、开放范围和权限限制，以及第三方开发者对其网页测试效果的独立复现。

## 延伸阅读

- [Codex | AI Coding Partner from OpenAI | OpenAI](https://openai.com/codex/)
- [Codex Cloud Updates - YouTube](https://www.youtube.com/watch?v=LmvFi7__9fc)
- [Codex gains browser and desktop control, letting it build and ...](https://the-decoder.com/codex-gains-browser-and-desktop-control-letting-it-build-and-test-web-apps-autonomously/)
- [OpenAI Codex Cloud Adds Browser and Desktop Control for UI ...](https://windowsforum.com/news/openai-codex-cloud-adds-browser-and-desktop-control-for-ui-testing-raises-hipaa-questions.454936/)
- [Codex Cloud Browser Use: Test Apps Without Playwright ...](https://explainx.ai/blog/openai-codex-cloud-browser-desktop-computer-use-december-2026)

{% endraw %}
