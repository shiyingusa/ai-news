---
layout: story
lang: zh
date: 2026-11-28 18:20:40 -0500
issue: "2026-11-28"
story_id: "code-driven-ai-illustrations-are-more-useful-for-editable-design-8b6b"
permalink: "/zh/2026/11/28/code-driven-ai-illustrations-are-more-useful-for-editable-design-8b6b/"
title: "代码驱动的 AI 插图更实用"
dek: "A concise, experience-based argument that code-generating LLMs often produce more editable and workflow-friendly…"
description: "A concise, experience-based argument that code-generating LLMs often produce more editable and workflow-friendly…"
section: "tech-blog"
rank: 204
edition: 2
section_rank: 1
score: 6.0
status: null
source_name: "Simon Willison"
source_url: "https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/"
via: null
discussion_url: null
published_at: "2026-11-28T17:45:40+00:00"
tags: ["code-generated SVG", "AI illustrations", "image generation models", "LLM design workflows", "editable assets"]
topics: ["code-generated-svg", "ai-illustrations", "image-generation-models", "llm-design-workflows", "editable-assets"]
order: "20261128-2-995"
image: "/assets/stories/2026-11-28/code-driven-ai-illustrations-are-more-useful-for-editable-design-8b6b-share.jpg"
art: "/assets/stories/2026-11-28/code-driven-ai-illustrations-are-more-useful-for-editable-design-8b6b.jpg"
thumb: "/assets/stories/2026-11-28/code-driven-ai-illustrations-are-more-useful-for-editable-design-8b6b-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g4b1aed78fe445bd7113f7a21a5395fbef574180f5b7206822152bb2d26d67bc9a9f79c9d212154c3fac066f0fb4d52d70dd2efabcda04c3b431359d99d847532_1280.jpg", "author": "Mollyroselee", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/bokeh-swirl-pattern-texture-shape-9580232/", "provider": "Pixabay", "width": 4220, "height": 3240}
---

{% raw %}
<div class="story-lead" markdown="1">

A concise, experience-based argument that code-generating LLMs often produce more editable and workflow-friendly visual assets than dedicated image models, illustrated mainly through one SVG poster example.

</div>

## 背景

2026 年下半年，前沿大模型的设计能力明显进步，Simon Willison 据此比较专用位图模型与代码生成的可编辑视觉素材。

## 方案

他以 Gemini 4 Neon 生成鸮鹦鹉保护项目的 SVG 海报为例：提示词要求先查资料、做得酷并采用 1970 年代风格；因 AI Studio 不渲染 SVG，模型看不到错误，他多轮反馈才修正鸮鹦鹉脸部和药丸形色块里溢出的文字，最终成品可用，联网查到的数字经核对无误。他强调关键在可编辑性：文字能直接在 SVG 中改，也能用 Inkscape、Illustrator 或 Boxy SVG 调整；接入编码智能体的模型还能执行代码，生成 HTML/CSS、Canvas、Blender 脚本、WebGPU 着色器或 PDF，乃至游戏用的 3D 模型、纹理和精灵图。相比 Stable Diffusion、DALL-E、Midjourney 及 Nano Banana、ChatGPT Images 等位图模型，代码生成避开了放大后的瑕疵、文本字形不一致和图层不可直接操控等问题；他补充 Ideogram 4.0 已声称能用结构化 JSON 做边界框布局控制。因此，照片级写实仍适合专用模型，而图表、可编辑海报、UI 组件和游戏素材，他更看好代码路线；这也修正了他早先认为 Anthropic 缺少图像模型是产品短板的判断，因为 Claude 已能靠代码产出演示文稿和网页设计。

## 启示

作者视之为“苦涩教训”的又一版本：通用文本模型持续变强，直到能靠写代码完成视觉设计；对许多工作流而言，可编辑、可复用、可集成的代码化产物比一次性位图更有长期价值。

{% endraw %}
