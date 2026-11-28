---
layout: story
lang: zh
date: 2026-11-28 18:20:40 -0500
issue: "2026-11-28"
story_id: "uk-ai-security-institute-study-questions-simulated-monitor-tests-the-3800"
permalink: "/zh/2026/11/28/uk-ai-security-institute-study-questions-simulated-monitor-tests-the-3800/"
title: "英国AI安全研究所称模拟测试低估AI监控漏检率"
dek: "英国AI安全研究所的一项新研究称，用模拟攻击评估AI监控系统，可能严重低估真实部署中的漏检风险。"
description: "英国AI安全研究所的一项新研究称，用模拟攻击评估AI监控系统，可能严重低估真实部署中的漏检风险。"
section: "ai-news"
rank: 201
edition: 2
section_rank: 1
score: 7.0
status: "Demonstrated"
source_name: "The Decoder"
source_url: "https://the-decoder.com/new-study-casts-doubt-on-how-ai-companies-test-the-safety-systems-meant-to-keep-their-agents-in-check/"
via: null
discussion_url: null
published_at: "2026-11-28T18:46:09+00:00"
tags: ["AI safety", "AI agents", "evaluation methodology", "UK AI Security Institute", "monitoring"]
topics: ["ai-safety", "ai-agents", "evaluation-methodology", "uk-ai-security-institute", "monitoring"]
order: "20261128-2-998"
image: "/assets/stories/2026-11-28/uk-ai-security-institute-study-questions-simulated-monitor-tests-the-3800-share.jpg"
art: "/assets/stories/2026-11-28/uk-ai-security-institute-study-questions-simulated-monitor-tests-the-3800.jpg"
thumb: "/assets/stories/2026-11-28/uk-ai-security-institute-study-questions-simulated-monitor-tests-the-3800-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gb0e80849f0dec5f76915866de536f19010e0ed9d75c7332f32b5069f07e53d186dd3d3076e228161e375bc7a5f592a171578568e3bfc649992a8c2900396df84_1280.jpg", "author": "cliff1126", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/control-center-internet-8004870/", "provider": "Pixabay", "width": 5824, "height": 3264}
---

{% raw %}
<div class="story-lead" markdown="1">

英国AI安全研究所的一项新研究称，用模拟攻击评估AI监控系统，可能严重低估真实部署中的漏检风险。研究显示，一个曾用于OpenAI、基于GPT-5.4的监控器在标准攻击下只漏掉0.2%至0.5%的有害操作，但在研究人员改用优化攻击方法后，漏检率接近23%。

研究据此得出结论：仅靠模拟测试，无法证明监控器在实时部署中仍然有效。The Decoder的报道没有直接链接到原始研究，上述数字来自该报道的转述。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 英国 AI 安全研究所（AISI）是英国政府设立、专门评估 AI 对国家安全与公共安全风险的机构（据该机构官网）；The Decoder 报道称，AISI 的一项新研究得出结论：仅凭模拟 sabotage 测试，无法证明 AI 监控器在真实部署中同样可靠。
- **尚未证实：** 报道中“基于 GPT-5.4 的（前 OpenAI）监控器在标准攻击下漏检 0.2%–0.5%、在优化攻击下漏检近 23%”的具体数字与模型版本，均只出自 The Decoder 的转述，文章未直接链接研究原文；测试样本规模、优化攻击的具体方法、是否经过同行评审，以及 AISI 是否已公开发表该研究，报道均未交代。

</div>

## 背景

AI 监控器（monitor）是智能体部署中常见的第二道防线：由另一个模型实时审阅智能体的每一步操作，标出可能有害的行为，再由规则或人工决定是否拦截。厂商评估这类监控器时，通常让它在模拟的破坏性任务（sabotage test）中抓“有害动作”，并用漏检率作为安全论据；这项研究的矛头正指向这种测试方法与真实攻击之间的差距。

## 为什么重要

如果这一结果成立，部署AI代理的团队就不应把模拟测试中的低漏检率当作上线依据，而应在更接近真实攻击的条件下做对抗性复测；否则监控层可能在滥用场景中给出虚假的安全感。

## 延伸阅读

- [The AI Security Institute (AISI)](https://www.aisi.gov.uk/)

{% endraw %}
