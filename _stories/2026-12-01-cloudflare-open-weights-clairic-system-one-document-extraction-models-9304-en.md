---
layout: story
lang: en
date: 2026-12-01 06:30:29 -0500
issue: "2026-12-01"
story_id: "cloudflare-open-weights-clairic-system-one-document-extraction-models-9304"
permalink: "/2026/12/01/cloudflare-open-weights-clairic-system-one-document-extraction-models-9304/"
title: "Cloudflare open-weights Clairic System One document extraction models"
dek: "Cloudflare has released its Clairic System One document extraction models as open-weight, turning what had been a hosted preview for OCR and structured extraction into something builders can run themselves."
description: "Cloudflare has released its Clairic System One document extraction models as open-weight, turning what had been a hosted preview for OCR and structured extraction into something builders can run themselves."
section: "ai-news"
rank: 3
edition: 0
section_rank: 3
score: 7.0
status: "Released"
source_name: "blog.cloudflare.com"
source_url: "https://blog.cloudflare.com/open-clairic/"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50710269"
published_at: "2026-12-01T03:08:58+00:00"
tags: ["open-weight models", "document extraction", "OCR", "Cloudflare", "AI tooling"]
topics: ["open-weight-models", "document-extraction", "ocr", "cloudflare", "ai-tooling"]
order: "20261201-0-996"
image: "/assets/stories/2026-12-01/cloudflare-open-weights-clairic-system-one-document-extraction-models-9304-share.jpg"
art: "/assets/stories/2026-12-01/cloudflare-open-weights-clairic-system-one-document-extraction-models-9304.jpg"
thumb: "/assets/stories/2026-12-01/cloudflare-open-weights-clairic-system-one-document-extraction-models-9304-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gdeae061af6b96cd59731d66fbf3cc0d08bd761fdc87c159b4f3fb4adfbe8e928862c2bb6f14e75fe62fbfd5a38035f60857db50ed5be41360ee96429c61c71e4_1280.jpg", "author": "stevepb", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/printer-desk-office-fax-scanner-790396/", "provider": "Pixabay", "width": 5472, "height": 3648}
---

{% raw %}
<div class="story-lead" markdown="1">

Cloudflare has released its Clairic System One document extraction models as open-weight, turning what had been a hosted preview for OCR and structured extraction into something builders can run themselves. A commenter reading the announcement calculated that a 1080×1920 px page bills as 2,042 input tokens at $0.24 per million tokens — about $0.00049 per receipt, or roughly $0.49 per 1,000 pages — which they said is about 8x cheaper than Mistral OCR 4.1 at $4 per 1,000 pages.

That same commenter, who had tried the earlier Clairic preview, said it was then meaningfully worse than Scaledown but is now "quite comparable," with both making very few errors, while Clairic's flash and full variants cost 2x and 5x more. Another builder reported that Clairic does not appear to support extracting an unknown number of objects, such as every line item on a receipt.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Cloudflare's own blog post announces that the Clairic System One document extraction models are being released as open-weight.
- **Not yet confirmed:** the license and whether the weights are downloadable now, independent accuracy benchmarks, and the per-page pricing, which rests on one commenter's reading of the announcement rather than a published price sheet. Whether Clairic can return a variable-length list of objects is also unresolved — one builder reports it cannot, and the report does not address it.

</div>

## Background

Clairic is Cloudflare's first "System One" extraction model: instead of generating free text, it pulls typed values out of a document — plain text or up to four images at a time — and returns them in a fixed schema. It first appeared as a preview on Cloudflare's Workers AI platform on October 19, 2026, with open weights described at the time as a future plan; this release delivers those weights for both Clairic and the faster Clairic-flash variant. Buyers of document-extraction models typically weigh OCR accuracy against per-page price, which is why the discussion around this release centres on cost relative to hosted alternatives.

## Why it matters

Teams extracting receipts, invoices and forms can now benchmark a self-hostable alternative against hosted OCR APIs, with a reported price near $0.49 per 1,000 pages to compare against Mistral OCR 4.1 at $4 per 1,000 pages. Builders whose targets are variable-length lists should test that case first, since one commenter reports Clairic cannot return an unknown number of objects.

## Further reading

- [Cloudflare Clairic API Pricing & Benchmarks | LMSpeed](https://lmspeed.net/model/clairic)
- [Cloudflare : Clairic - API Pricing & Capabilities](https://opper.ai/cloudflare/clairic)

<div class="community" markdown="1">

## Community discussion: opinion, not evidence

Commenters split between cost enthusiasm and capability doubts: one called the pricing surprisingly cheap and the benchmarks good, while another said their extraction work always involves an unknown number of objects, which Clairic does not seem to handle. A third, comparing against Scaledown, said Clairic has closed most of the accuracy gap since its preview but remains 2x to 5x more expensive on the flash and full variants.

</div>

{% endraw %}
