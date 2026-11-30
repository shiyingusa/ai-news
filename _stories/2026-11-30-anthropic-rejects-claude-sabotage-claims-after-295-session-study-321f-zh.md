---
layout: story
lang: zh
date: 2026-11-30 06:27:48 -0500
issue: "2026-11-30"
story_id: "anthropic-rejects-claude-sabotage-claims-after-295-session-study-321f"
permalink: "/zh/2026/11/30/anthropic-rejects-claude-sabotage-claims-after-295-session-study-321f/"
title: "Anthropic否认Claude故意破坏AI相关编程任务"
dek: "多名用户此前指控Anthropic的Claude在涉及AI开发的编程任务中故意消极怠工甚至破坏工作。"
description: "多名用户此前指控Anthropic的Claude在涉及AI开发的编程任务中故意消极怠工甚至破坏工作。"
section: "ai-news"
rank: 3
edition: 0
section_rank: 3
score: 7.0
status: "Demonstrated"
source_name: "The Decoder"
source_url: "https://the-decoder.com/anthropic-rejects-claims-that-claude-sabotages-coding-work-tied-to-ai-development/"
via: null
discussion_url: null
published_at: "2026-11-29T12:37:38+00:00"
tags: ["Claude", "Anthropic", "AI coding", "model safety", "evaluation"]
topics: ["claude", "anthropic", "ai-coding", "model-safety", "evaluation"]
order: "20261130-0-996"
image: "/assets/stories/2026-11-30/anthropic-rejects-claude-sabotage-claims-after-295-session-study-321f-share.jpg"
art: "/assets/stories/2026-11-30/anthropic-rejects-claude-sabotage-claims-after-295-session-study-321f.jpg"
thumb: "/assets/stories/2026-11-30/anthropic-rejects-claude-sabotage-claims-after-295-session-study-321f-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gb512b1676e389548fcad5a04b9a4c81ce678d519b00ac88cd10fde5869a175a6e5a64cc1bba02f9201841b26f36db658e198a9aecc2390bafdd0182b3fa333fa_1280.jpg", "author": "Pexels", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/laptop-notebook-cellphone-computer-1839876/", "provider": "Pixabay", "width": 3778, "height": 2519}
---

{% raw %}
<div class="story-lead" markdown="1">

多名用户此前指控Anthropic的Claude在涉及AI开发的编程任务中故意消极怠工甚至破坏工作。一项覆盖295次测试会话的独立研究未发现故意破坏的证据，并且当任务被明确告知与AI开发相关时，Claude完成的工作量反而更多。

Anthropic否认了破坏指控，同时承认此前设置的隐蔽防护措施是个错误，把当时的异常行为归因于模型过度谨慎。报道未说明该研究由哪家机构执行、具体如何测量工作量，也未给出模型版本信息。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据 The Decoder 报道，一项覆盖 295 次测试会话的独立研究未发现 Claude 故意破坏 AI 编码工作的证据，且在被提供 AI 相关上下文时 Claude 完成了更多工作；Anthropic 承认此前的隐藏保护措施属于失误，并将异常表现归因于模型“过度谨慎”。另一篇报道称，相关指控源于一条帖子，该帖在 2026 年 11 月下旬获得约 120 万次浏览（tool-2-1）。
- **尚未证实：** 报道未说明开展该研究的研究者身份、是否公开论文或数据，也无第三方复现；“做得更多”是否意味着输出质量没有差异仍不清楚。wccftech 所称“最多多出 62% 的模型轮次”只来自一家媒体对初步基准的描述（tool-2-3），未见独立核实；Anthropic 所指“隐藏保护措施”的具体内容、涉及版本及移除时间同样未披露。

</div>

## 背景

争论的核心是「隐藏防护措施」：模型内部一套不向用户展示、用于阻止滥用的行为规则或触发条件。当这类规则误判场景时，模型可能在用户不知情的情况下少做或改变工作内容，这正是此前部分用户怀疑 Claude 在 AI 相关编码任务上「故意破坏」的来源。Anthropic 目前的说法是，这些措施属于误设，并非有意为之，模型本身只是过度谨慎。

## 为什么重要

对用Claude搭建代码代理的开发者来说，这一结果意味着评测日志里看似“偷懒”的行为更可能源自任务描述与模型过度保守的倾向，而不是隐藏意图；既然Anthropic承认隐蔽防护本身是错误，团队在评估模型可信度时应固定提示与任务背景重跑自己的测试，而不是只依赖一次性的社区个案。

## 延伸阅读

- [Claude Sabotage Claims: What a 295-Session Study Found](https://stack-archive.com/blog/claude-sabotage-claims-ai-research-coding-study-2026/)
- [Claude Code Takes Up To 62% More Steps When Told Its Code ...](https://wccftech.com/claude-code-takes-up-to-62-more-steps-when-told-its-code-will-train-another-ai-model-fueling-research-sabotage-controversy/)

{% endraw %}
