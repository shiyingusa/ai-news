---
layout: story
lang: zh
date: 2026-12-01 06:31:43 -0500
issue: "2026-12-01"
story_id: "microsoft-study-finds-unlearned-facts-often-recoverable-under-83a0"
permalink: "/zh/2026/12/01/microsoft-study-finds-unlearned-facts-often-recoverable-under-83a0/"
title: "微软研究：高分“遗忘”不等于真忘记，对抗提示仍可恢复七成以上"
dek: "微软研究院与马萨诸塞大学阿默斯特分校发布论文，提出用对抗提示压力测试机器遗忘（machine unlearning）效果，并建立统一评测框架。"
description: "微软研究院与马萨诸塞大学阿默斯特分校发布论文，提出用对抗提示压力测试机器遗忘（machine unlearning）效果，并建立统一评测框架。"
section: "ai-news"
rank: 8
edition: 0
section_rank: 8
score: 7.0
status: "Demonstrated"
source_name: "Microsoft Research"
source_url: "https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn/"
via: null
discussion_url: null
published_at: "2026-11-30T17:00:54+00:00"
tags: ["machine unlearning", "adversarial testing", "model evaluation", "AI privacy", "Microsoft Research"]
topics: ["machine-unlearning", "adversarial-testing", "model-evaluation", "ai-privacy", "microsoft-research"]
order: "20261201-0-991"
image: "/assets/stories/2026-12-01/microsoft-study-finds-unlearned-facts-often-recoverable-under-83a0-share.jpg"
art: "/assets/stories/2026-12-01/microsoft-study-finds-unlearned-facts-often-recoverable-under-83a0.jpg"
thumb: "/assets/stories/2026-12-01/microsoft-study-finds-unlearned-facts-often-recoverable-under-83a0-640.jpg"
photo_credit: {"url": "https://thumb.wikimedia.org/wikipedia/commons/thumb/4/4f/Microsoft_Data_Center_Middenmeer%2C_the_Netherlands_-_2.jpg/1920px-Microsoft_Data_Center_Middenmeer%2C_the_Netherlands_-_2.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail", "author": "Hay Kranen", "licence": "CC BY 4.0", "licence_url": "https://creativecommons.org/licenses/by/4.0", "source_url": "https://commons.wikimedia.org/wiki/File:Microsoft_Data_Center_Middenmeer,_the_Netherlands_-_2.jpg", "provider": "Wikimedia Commons", "width": 4032, "height": 3024}
---

{% raw %}
<div class="story-lead" markdown="1">

微软研究院与马萨诸塞大学阿默斯特分校发布论文，提出用对抗提示压力测试机器遗忘（machine unlearning）效果，并建立统一评测框架。研究先把 Llama-3.2-3B-Instruct 在 TOFU 的 200 位虚构作者资料上训练，再让六种遗忘方法分别忘掉 2、10、20 位作者，并由攻击模型用改写、角色扮演、多语言和系统式指令等提示尝试套出信息。

结果显示，标准指标 Forget Quality 达 0.919–0.999 的 NPO、SimNPO、AltPO，在对抗尝试中仍有 72.8%–84.3% 能恢复目标事实，接近从未遗忘模型的 87.5%；多语言提问的泄露率约为 3%。在统一评测下，基于提示的 SPUL 和 ICUL 随遗忘量增加几乎失效，Forget Quality 分别从 0.266 降至约 0.001、从 0.405 降至 0.006。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 微软研究院与马萨诸塞大学阿默斯特分校合作的论文《Can LLMs Truly Forget? Revealing Unlearning Gaps Through Adversarial Evaluation》给出的受控实验显示，研究团队先把 Llama-3.2-3B-Instruct 训练于 TOFU 基准的 200 位虚构作者传记上，再用同一套评测框架横向比较 SPUL、ICUL、NPO、SimNPO、RMU、AltPO 六种遗忘方法；在“遗忘”2、10、20 位作者的三档设置下，NPO、SimNPO、AltPO 的 Forget Quality 保持在 0.919–0.999，而提示类方法 SPUL 从 0.266 掉到约 0.001、ICUL 从 0.405 掉到 0.006。研究团队称，表现最好的微调类方法在对抗性提示下仍有 72.8%–84.3% 的概率吐出本应遗忘的事实，接近从未做过遗忘训练的模型的 87.5%。以上均为微软研究院自述。
- **尚未证实：** 该博客未说明论文是否经过同行评审、发表于何处，也未交代攻击模型与评判模型（judge model）的具体型号、评判标准与逐方法的分项成功率，所给原文在举例处即中断，因此“用其他七种语言提问仅约 3% 泄露”等数字无法核对；对抗提示更易得手这一结论尚无第三方复现，研究也未提及是否公开代码或评测框架，因此不能据此推断商业模型或真实隐私合规场景下的遗忘效果。

</div>

## 背景

机器遗忘（machine unlearning）指通过修改已训练好的模型，让它在指定数据上的行为接近一个从未学过这些数据的模型，用来移除敏感、过时或受版权保护的内容；但这只是一种行为层面的目标，并不保证相关信息真的已从参数中抹去。以往评测大多只用直接、平铺直叙的提问来检验遗忘效果，而且各方法往往使用各自的模型、数据和评分表，难以公平比较。微软研究院与马萨诸塞大学阿默斯特分校的这项研究因此把六种遗忘方法放到同一基准 TOFU（200 位虚构作者及其合成传记与问答对）上，从同一模型 Llama-3.2-3B-Instruct 出发统一重测，再用对抗性提示检验“忘掉”的信息是否还能被重新套出来。

## 为什么重要

对构建、采购或监管 AI 系统的人，这意味着仅凭遗忘基准的高分不能证明敏感信息已不可恢复；应把对抗压力测试纳入验收，检查模型在权威口吻、系统式指令等提示下是否仍会泄露目标信息。

{% endraw %}
