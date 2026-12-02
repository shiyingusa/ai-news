---
layout: story
lang: en
date: 2026-12-02 06:31:11 -0500
issue: "2026-12-02"
story_id: "simon-willison-code-driven-illustrations-beat-image-models-for-editable-8b6b"
permalink: "/2026/12/02/simon-willison-code-driven-illustrations-beat-image-models-for-editable-8b6b/"
title: "Simon Willison: code-driven illustrations beat image models for editable design"
dek: "Simon Willison argues in a November 28 blog post that having a large language model write code — SVG, HTML or scripts — produces more useful illustrations than prompting a text-to-image model, because the result stays editable."
description: "Simon Willison argues in a November 28 blog post that having a large language model write code — SVG, HTML or scripts — produces more useful illustrations than prompting a text-to-image model, because the result stays editable."
section: "ai-news"
rank: 1
edition: 0
section_rank: 1
score: 7.0
status: null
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

Simon Willison argues in a November 28 blog post that having a large language model write code — SVG, HTML or scripts — produces more useful illustrations than prompting a text-to-image model, because the result stays editable. In the Hacker News thread he sharpened the point: Anthropic has never shipped a text-to-image model, unlike OpenAI's ChatGPT Images and Gemini's Nano Banana, and that has not hurt it, because regular Claude is good enough at generating the visual design assets business customers need.

The case rests on examples in the post rather than a benchmark, and commenters dispute whether the output actually looks good as opposed to merely being editable.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Willison published the post arguing that code-generating LLMs yield more useful, editable illustrations, and wrote in the discussion thread that Anthropic offers no text-to-image model while OpenAI's ChatGPT Images and Gemini's Nano Banana exist — both are his own statements.
- **Not yet confirmed:** that code-driven results are better looking as well as more editable; a commenter who builds a UI design tool on image models argues editability does not make the output good, and another says the illustrations look like typical LLM output. No independent quality comparison or benchmark is offered.

</div>

## Background

Text-to-image models return a finished raster image, so when a label overflows its container or a layout reads badly, the usual remedy is to re-prompt and compare a fresh batch of pictures. Code-driven illustration instead keeps the design as editable source — SVG, HTML/CSS or a script — letting the same model make targeted corrections to specific elements, which is the distinction the argument rests on.

## Why it matters

For teams producing design assets, the practical test shifts from whether a model can render an image to whether the asset can be handed to a designer and adjusted: commenters note that LLM-written Python for Blender or FreeCAD carries parameters that can be re-tuned without understanding the code, and that an agent can drive existing tools such as Darktable directly. The counter-argument from an image-model tool builder is that LLMs need a verifiable target, so quality — not editability — is the open risk.

## Further reading

- [Code - driven AI illustrations are more useful than images from...](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)

<div class="community" markdown="1">

## Community discussion: opinion, not evidence

A commenter who left Figma to build a UI design tool on image models concedes the output is editable but disputes that it is good, arguing LLMs excel at implementation and fall flat without a verifiable target. Another says the results look indistinguishable from typical LLM imagery, while finding code generation genuinely valuable for 3D work in Blender and FreeCAD where parameters can be tweaked directly; a third reports watching ChatGPT make reasoned, mask-building edits through Darktable.

</div>

{% endraw %}
