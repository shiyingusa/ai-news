---
layout: story
lang: zh
date: 2026-12-03 06:28:33 -0500
issue: "2026-12-03"
story_id: "finding-faster-quantum-algorithms-with-agents-and-formal-verification-9ddd"
permalink: "/zh/2026/12/03/finding-faster-quantum-algorithms-with-agents-and-formal-verification-9ddd/"
title: "DeepMind 用智能体与形式化验证寻找更快量子算法"
dek: "DeepMind 发布博客介绍一项研究：让 AI 智能体提出量子算法候选，并用 Lean（一种证明助手）进行形式化验证以检查其正确性，从而搜索更快的量子算法。"
description: "DeepMind 发布博客介绍一项研究：让 AI 智能体提出量子算法候选，并用 Lean（一种证明助手）进行形式化验证以检查其正确性，从而搜索更快的量子算法。"
section: "ai-news"
rank: 2
edition: 0
section_rank: 2
score: 7.0
status: "Demonstrated"
source_name: "Google DeepMind"
source_url: "https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50731215"
published_at: "2026-12-02T16:20:23+00:00"
tags: ["AI agents", "formal verification", "quantum computing", "DeepMind", "AI for science"]
topics: ["ai-agents", "formal-verification", "quantum-computing", "deepmind", "ai-for-science"]
order: "20261203-0-997"
image: "/assets/stories/2026-12-03/finding-faster-quantum-algorithms-with-agents-and-formal-verification-9ddd-share.jpg"
art: "/assets/stories/2026-12-03/finding-faster-quantum-algorithms-with-agents-and-formal-verification-9ddd.jpg"
thumb: "/assets/stories/2026-12-03/finding-faster-quantum-algorithms-with-agents-and-formal-verification-9ddd-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g6f1c147e7026d7a6fa6710d2fe4ba51924a1d57d3addad15bb5a9c133e9a93ce882f737eff8cbfa5994afc480bce40db49321e3bc1f68e034b74404f45dbeced_1280.jpg", "author": "TheDigitalArtist", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/quantum-computer-processor-computer-3679893/", "provider": "Pixabay", "width": 3500, "height": 1969}
---

{% raw %}
<div class="story-lead" markdown="1">

DeepMind 发布博客介绍一项研究：让 AI 智能体提出量子算法候选，并用 Lean（一种证明助手）进行形式化验证以检查其正确性，从而搜索更快的量子算法。对构建智能体研究流程的开发者而言，关键点是把模型生成的代码交给证明助手验证，而不是直接信任输出。

该博客介绍的是研究结果，未说明已作为工具发布；具体加速幅度、适用算法范围和复现细节在可用材料中缺失。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** DeepMind 在其博客中介绍了用 AI 智能体结合 Lean 形式化验证来搜索更快量子算法的研究工作。
- **尚未证实：** 评论中提到的 arcsin 约 290 倍、聚变模拟近 12 倍加速，以及该方法相对既有算法的普遍优势，未在可用原始博客文本中看到，也未见独立复现或工具发布信息。

</div>

## 技术背景

形式化验证（formal verification）是用机器可检查的数学证明来确认程序满足规格，而不是只靠测试；Lean 是常用的交互式定理证明器。DeepMind 的论文称，其团队在 Lean 中搭建量子程序库，让 Gemini 4 智能体按形式化的问题规格生成新程序，并核验正确性与成本。论文还称，这套流程可用来设计现有经典计算机和量子计算机都还无法直接测试的算法。

## 延伸阅读

- [[2611.09822] Discovering formally verified quantum programs ...](https://arxiv.org/abs/2611.09822)
- [Discovering formally verified quantum programs with AI](https://arxiv.org/pdf/2611.09822)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

评论区对结果的反应不一：一位评论者称赞 Gemini 智能体与 Lean 形式化验证的组合，并引用 arcsin 约 290 倍、聚变模拟近 12 倍的提升；另一位则批评博客大量使用“可能/或许”的措辞，认为尚未展示实际有用的结果。还有评论者提出，若传统计算机上的超级智能先实现，量子计算机的必要性会受到挑战。

</div>

{% endraw %}
