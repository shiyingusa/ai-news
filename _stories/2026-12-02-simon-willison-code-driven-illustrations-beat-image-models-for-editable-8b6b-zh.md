---
layout: story
lang: zh
date: 2026-12-02 06:33:23 -0500
issue: "2026-12-02"
story_id: "simon-willison-code-driven-illustrations-beat-image-models-for-editable-8b6b"
permalink: "/zh/2026/12/02/simon-willison-code-driven-illustrations-beat-image-models-for-editable-8b6b/"
title: "Simon Willison：代码生成的 AI 插图比图像模型更实用"
dek: "Simon Willison 在 11 月底的博客文章中论证：让大模型写代码（SVG、HTML 等）来产出 AI 插图，比直接用图像模型出图更有用，因为前者给出的是可编辑、可参数化的源文件，而不是难以逐处修改的位图。"
description: "Simon Willison 在 11 月底的博客文章中论证：让大模型写代码（SVG、HTML 等）来产出 AI 插图，比直接用图像模型出图更有用，因为前者给出的是可编辑、可参数化的源文件，而不是难以逐处修改的位图。"
section: "ai-news"
rank: 1
edition: 0
section_rank: 1
score: 7.0
status: "Demonstrated"
source_name: "simonwillison.net"
source_url: "https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50724017"
published_at: "2026-12-02T01:56:11+00:00"
tags: ["AI illustrations", "code generation", "LLM tool use", "AI product strategy"]
topics: ["ai-illustrations", "code-generation", "llm-tool-use", "ai-product-strategy"]
order: "20261202-0-998"
image: "/assets/stories/2026-12-02/simon-willison-code-driven-illustrations-beat-image-models-for-editable-8b6b-share.jpg"
art: "/assets/stories/2026-12-02/simon-willison-code-driven-illustrations-beat-image-models-for-editable-8b6b.jpg"
thumb: "/assets/stories/2026-12-02/simon-willison-code-driven-illustrations-beat-image-models-for-editable-8b6b-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g7fa4d08ff536e01eabbca6665c3b9eef67d0f295d233de55f802be858c549cdd262a5f0f86f543da5a6acb476f79d747917d5bc6453e1dcd3fda11db97481736_1280.jpg", "author": "Mollyroselee", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/wallpaper-design-clip-art-leaves-7772764/", "provider": "Pixabay", "width": 3100, "height": 2450}
---

{% raw %}
<div class="story-lead" markdown="1">

Simon Willison 在 11 月底的博客文章中论证：让大模型写代码（SVG、HTML 等）来产出 AI 插图，比直接用图像模型出图更有用，因为前者给出的是可编辑、可参数化的源文件，而不是难以逐处修改的位图。他在讨论中补充，真正值得注意的一点是 Anthropic 至今没有提供文生图模型——尽管 OpenAI 的 ChatGPT Images 和 Google 的 Nano Banana 已取得市场成绩——但 Claude 靠写代码生成商业客户所需的视觉素材，业务并未因此吃亏。

这属于个人经验与主张而非独立测评：有做设计工具的开发者反驳说，可编辑不等于好看，LLM 在没有可验证目标时产出的设计往往平庸。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** Simon Willison 在其博客文章中提出「代码驱动的 AI 插图比图像模型产物更有用」，理由是代码产物可以被继续编辑和调整；他在评论区进一步说明，自己的核心论点是 Anthropic 未提供文生图模型却未因此受损。
- **尚未证实：** 这些插图的成品质量是否达到可商用水准——目前只有作者本人的判断和评论者的主观评价，没有独立评测、量化对比或客户案例；Anthropic 不做文生图模型的具体内部考量也没有公开说明。

</div>

## 背景

图像模型（如扩散模型）输出的是位图，改一个字的排版或挪动一个元素，往往只能整张重新生成，精确控制很难。Willison 的做法是让 Claude 这类大模型直接写 SVG、HTML/CSS 代码，插图因此变成可读、可逐处修改的文本文件：他在文中贴出的多轮对话就包括“这段文字放不进胶囊形状里，改一下”这类具体指令，并附上了从 AI Studio 导出的完整会话记录。

## 为什么重要

对做产品的团队来说，这条经验的实际含义是分工：图标、示意图、简单排版这类需要精确控制且要反复微调的设计资产，交给代码生成更划算，因为产物能进代码库、被审阅、按参数改动；而追求摄影质感或艺术风格的图像仍应走图像模型。选型时还要看格式兼容性——只有当设计工具和发布流程能直接接收 SVG、HTML 或脚本时，可编辑性才会真正变成优势，否则仍要人工转换。

## 延伸阅读

- [Code - driven AI illustrations are more useful than images from...](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

一位自称离开 Figma、正在做基于图像模型的 UI 设计工具的开发者（jjcm）承认代码产物确实可编辑，但质疑成品是否好看，并认为 LLM 缺少可验证目标时表现会明显下滑。另一位评论者（bambax）说结果看起来就像如今餐馆菜单上常见的 LLM 生成图，但用代码驱动 Blender、FreeCAD 做 3D 并直接调参的体验非常好。还有人（jillesvangurp）报告让 ChatGPT 操控 Darktable 完成修图、建蒙版和调滤镜，认为模型是在理解构图而非随机操作——这些都属于个人使用经验，不是受控评测。

</div>

{% endraw %}
