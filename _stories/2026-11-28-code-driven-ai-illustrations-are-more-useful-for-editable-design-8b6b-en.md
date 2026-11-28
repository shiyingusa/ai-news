---
layout: story
lang: en
date: 2026-11-28 18:20:40 -0500
issue: "2026-11-28"
story_id: "code-driven-ai-illustrations-are-more-useful-for-editable-design-8b6b"
permalink: "/2026/11/28/code-driven-ai-illustrations-are-more-useful-for-editable-design-8b6b/"
title: "Code-Driven AI Illustrations Are More Useful for Editable Design"
dek: "A concise, experience-based argument that code-generating LLMs often produce more editable and workflow-friendly visual assets than dedicated image models, illustrated mainly through one SVG poster example."
description: "A concise, experience-based argument that code-generating LLMs often produce more editable and workflow-friendly visual assets than dedicated image models, illustrated mainly through one SVG poster example."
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

## Background

Simon Willison argues that frontier text-output LLMs released in the second half of 2026 have become much better at visual reasoning and design, making code a practical way to produce illustrations. The advantage is not just aesthetics: code-defined images remain editable, unlike bitmap outputs from dedicated image models.

## Solution

He illustrates this with a Gemini 4 Neon-generated SVG poster for the Kakapo recovery project, prompted for a 1970s graphic-design look and researched numbers. After iterative fixes—making the parrot's face more realistic and correcting text that overflowed a pill—the SVG stayed directly editable as text or in Inkscape, Illustrator, or Boxy SVG, and Willison says the web-searched figures checked out. He stresses that SVG is only one option: a model with a coding-agent environment can generate image files, HTML/CSS, Canvas elements, Blender scripts, WebGPU shaders, PDFs, and game assets, so tweaking and remixing become further code edits. Dedicated bitmap models—Stable Diffusion, DALL-E, Midjourney, and newer LLM-driven tools such as Nano Banana and ChatGPT Images—can edit images and preserve details across turns, but Willison says they still show zoomed-in glitches, render text as model-drawn shapes rather than real fonts, and lack direct layer or element control; he cites Ideogram 4.0's claimed bounding-box JSON control as an exception. He still prefers dedicated image models for photorealism, but for diagrams, editable posters, UI components, visualizations, and game assets he considers code-driven images the better bet, seeing Anthropic's code-based Claude design tools as support for that view.

## Takeaway

The broader point is that general text-output LLMs, improved by coding agents, can absorb design work that once seemed to require specialist image models—what Willison calls another variant of the 'bitter lesson.' For him, the decisive advantage is workflow: generated code yields assets that can be inspected, edited, and reused rather than merely regenerated.

{% endraw %}
