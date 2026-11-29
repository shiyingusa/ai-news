---
layout: story
lang: zh
date: 2026-11-29 06:24:53 -0500
issue: "2026-11-29"
story_id: "malicious-gguf-models-on-hugging-face-reportedly-reached-2-400-victims-6756"
permalink: "/zh/2026/11/29/malicious-gguf-models-on-hugging-face-reportedly-reached-2-400-victims-6756/"
title: "Hugging Face 上的恶意 GGUF 模型据报波及 2400 名用户"
dek: "据安全博客 Malspark 报道，Hugging Face 上分发的一批恶意 GGUF 模型已波及约 2400 名下载者。"
description: "据安全博客 Malspark 报道，Hugging Face 上分发的一批恶意 GGUF 模型已波及约 2400 名下载者。"
section: "ai-news"
rank: 1
edition: 0
section_rank: 1
score: 7.0
status: "Available"
source_name: "malspark.com"
source_url: "https://malspark.com/blog/malicious-gguf-models-hugging-face/"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50676752"
published_at: "2026-11-28T11:57:04+00:00"
tags: ["AI security", "Hugging Face", "GGUF", "malware", "open-weight models"]
topics: ["ai-security", "hugging-face", "gguf", "malware", "open-weight-models"]
order: "20261129-0-998"
image: "/assets/stories/2026-11-29/malicious-gguf-models-on-hugging-face-reportedly-reached-2-400-victims-6756-share.jpg"
art: "/assets/stories/2026-11-29/malicious-gguf-models-on-hugging-face-reportedly-reached-2-400-victims-6756.jpg"
thumb: "/assets/stories/2026-11-29/malicious-gguf-models-on-hugging-face-reportedly-reached-2-400-victims-6756-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g2184b75dde42f359f91300a38abea9f0f8d01de55fb6eaaec03d0744de7466333ca2ee4a3a25680657b59925eba02c6a36d19e404162ca279e4f13d87f6ae482_1280.jpg", "author": "cookieone", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/internet-information-service-system-8097838/", "provider": "Pixabay", "width": 6000, "height": 4000}
---

{% raw %}
<div class="story-lead" markdown="1">

据安全博客 Malspark 报道，Hugging Face 上分发的一批恶意 GGUF 模型已波及约 2400 名下载者。GGUF 是 llama.cpp 等本地推理工具使用的模型文件格式，用户下载后通常直接在自己的机器上加载运行，因此模型文件及其附带配置会一同进入执行路径。

报道将此定性为模型共享与执行环节的安全事件；评论者则讨论认为，此次利用的更可能是随模型分发的聊天模板等元数据中夹带的隐藏指令，而非权重被投毒，但这一说法尚未得到独立验证。

</div>

<div class="fact-check" markdown="1">

## 已证实与未证实

- **已证实：** 据 Malspark 的扫描报告（ExplainX、Let's Data Science 等转载），2026 年 11 月 26 日对 Hugging Face 全部 3,273,389 个公开模型仓库的扫描发现 5 个恶意 GGUF 模型，截至 11 月 27 日累计下载 2,428 次，涉及两个不同的发布者。其中规模较大的 Mir2k 将名为 ollie 的 Windows 远程访问木马（RAT，可远程控制受害机器）附加在两个模型文件的末尾，并改写聊天模板，使模型输出解包该木马的命令。
- **尚未证实：** 2,428 次下载并不等于 2,400 名受害者，标题中的“受害人数”只是对下载量的推断；目前没有证据说明这些下载中有多少真正被执行、感染发生在哪些机器上。Hugging Face 官方尚未公开确认这批模型、是否已下架，也没有独立第三方复现扫描结果；另一个发布者 timdedid 的聊天模板投毒细节仅有 Malspark 一家之说。

</div>

## 背景：GGUF 是什么

GGUF 是 llama.cpp 等本地推理工具常用的模型文件格式，一个文件里除权重外还打包了 chat template（对话模板，用于把用户输入拼成模型能读的提示词）等元数据，加载模型时这些内容会被读取使用；而 Hugging Face 上的这类文件基本由用户自行上传，并非经过审核的官方制品。据 dev.to 上的一篇分析统计，Hugging Face 约 327 万个公开模型仓库中有约 22.6 万个 GGUF 仓库、合计约 2.56 PB，正是这次扫描所覆盖的范围。

## 为什么重要

对从公开模型库下载 GGUF 文件的用户而言，可用的判断依据基本只有发布者身份和文件内容，而权重即使公开也无法逐项审计，这意味着“下载一个模型”在效果上等同于运行陌生发布者的程序。评论者给出的具体做法是：把推理进程放进隔离虚拟机或容器、限制其网络出口，并只从可核实的发布者处获取模型文件。

## 后续看点

可留意 Hugging Face 是否就这批模型发布下架或扫描结果说明，以及 2400 名受害者这一数字能否得到平台或第三方安全厂商的独立确认。

## 延伸阅读

- [GGUF Malware: 5 Models, 2,428 HF Downloads (Nov 2026 ...](https://explainx.ai/blog/gguf-malware-hugging-face-chat-template-gguf-radar-november-2026)
- [Hidden Malware in GGUF Models on Hugging Face Reached 2,400 ...](https://productwatch.io/stories/hidden-malware-in-gguf-models-on-hugging-face-reached-2-400-downloads)
- [Scan finds five malicious GGUF models on Hugging Face](https://letsdatascience.com/news/scan-finds-five-malicious-gguf-models-on-hugging-face-d8fb12c9)
- [Malware Inside Hugging Face GGUF Models (2,428 Downloads ...](https://dev.to/tomtoptomtop/malware-inside-hugging-face-gguf-models-2428-downloads-how-trailing-byte-rats-poisoned-chat-2h3d)
- [Malicious GGUF Models on Hugging Face: How to Check Yours](https://aitoolranked.com/news/hugging-face-malicious-gguf-models-malware-chat-template-how-to-check)

<div class="community" markdown="1">

## 社区讨论（观点，不是证据）

有评论者表示自己只把 llama.cpp 跑在与外界单向连通的虚拟机里，并提醒“伪装成普通量化的恶意模型”同样是被忽视的风险。mrob 认为，这次事件并未利用推理引擎漏洞或尝试逃逸沙箱，因此被攻陷的系统本身已不安全，且同样的隐藏指令也能直接编码进权重，除非模型真正开源而非仅开放权重，唯一有效的防御是把代理沙箱隔离到无法造成实际损害的程度。catlifeonmars 则追问：恶意内容是否只存在于注入隐藏提示的元数据文件中、而非权重被投毒，如果是这样是否成本更低也更容易检测——这些均为评论者的判断与疑问，未经证实。

</div>

{% endraw %}
