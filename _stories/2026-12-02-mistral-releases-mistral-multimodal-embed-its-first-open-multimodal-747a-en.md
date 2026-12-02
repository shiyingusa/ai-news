---
layout: story
lang: en
date: 2026-12-02 06:31:30 -0500
issue: "2026-12-02"
story_id: "mistral-releases-mistral-multimodal-embed-its-first-open-multimodal-747a"
permalink: "/2026/12/02/mistral-releases-mistral-multimodal-embed-its-first-open-multimodal-747a/"
title: "Mistral releases Mistral Multimodal Embed, its first open multimodal embedding model"
dek: "Mistral has released Mistral Multimodal Embed, an open embedding model it refers to internally as Clipstral, which maps images, video and text into a single shared vector space so the different formats can be compared and searched together."
description: "Mistral has released Mistral Multimodal Embed, an open embedding model it refers to internally as Clipstral, which maps images, video and text into a single shared vector space so the different formats can be compared and searched together."
section: "ai-news"
rank: 7
edition: 0
section_rank: 7
score: 7.0
status: "Released"
source_name: "The Decoder"
source_url: "https://the-decoder.com/mistral-releases-its-first-open-multimodal-embedding-model-and-it-rivals-systems-six-times-its-size/"
via: null
discussion_url: null
published_at: "2026-12-01T21:12:55+00:00"
tags: ["Mistral AI", "multimodal embeddings", "open-source AI", "vector search", "model release"]
topics: ["mistral-ai", "multimodal-embeddings", "open-source-ai", "vector-search", "model-release"]
order: "20261202-0-992"
image: "/assets/stories/2026-12-02/mistral-releases-mistral-multimodal-embed-its-first-open-multimodal-747a-share.jpg"
art: "/assets/stories/2026-12-02/mistral-releases-mistral-multimodal-embed-its-first-open-multimodal-747a.jpg"
thumb: "/assets/stories/2026-12-02/mistral-releases-mistral-multimodal-embed-its-first-open-multimodal-747a-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g7c386a35d031a69d7e432b0899675d8cce27e5f71275a3e7a11ef18d5b05a3c53452a084d276eab720caea96b1a0313d69ac0b4e85bdd37ca8ce89980d2c1c1e_1280.jpg", "author": "ColossusCloud", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/server-cloud-development-business-1235959/", "provider": "Pixabay", "width": 1980, "height": 1320}
---

{% raw %}
<div class="story-lead" markdown="1">

Mistral has released Mistral Multimodal Embed, an open embedding model it refers to internally as Clipstral, which maps images, video and text into a single shared vector space so the different formats can be compared and searched together. The Decoder reports that Mistral presents the model as competitive with systems roughly six times its size.

The report does not give a parameter count, the licence terms, where the weights can be downloaded, or the benchmark numbers behind the size comparison, and no independent evaluation of the model is cited.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Mistral's own announcement states it has released Mistral Multimodal Embed, also called Clipstral, an open-weight model that embeds images, video and multilingual text into a single shared embedding space.
- **Not yet confirmed:** The claim that it rivals systems roughly six times its size rests on Mistral's published comparisons rather than any independent evaluation, and The Decoder's report adds no benchmark numbers of its own; the model's parameter count, license terms, pricing, and general availability outside the initial release were not specified in the material reviewed.

</div>

## Background

Embedding models convert inputs into numeric vectors so that semantically similar content lands close together, which is the mechanism behind semantic search and retrieval over large document or media collections. Multimodal embedding models extend this beyond text: Mistral's model card describes Clipstral as a dual encoder that places images, videos and multilingual text in one shared 1,024-dimensional space, so the same vectors serve both text-to-image and text-to-video search. The Decoder describes this as Mistral's first open multimodal embedding model, meaning its weights are published rather than offered only through a hosted API.

## What to watch

Watch for Mistral's model card and technical report to see the retrieval benchmark figures behind the "six times its size" comparison, and for independent evaluations on image-text and video-text search tasks.

## Further reading

- [Mistral Multimodal Embed, aka Clipstral | Mistral](https://mistral.ai/news/mistral-multimodal-embed/)
- [mistralai/Mistral-Multimodal-Embed-1B · Hugging Face](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)
- [Clipstral | Mistral documentation](https://docs.mistral.ai/models/mistral-multimodal-embed)
- [Mistral Multimodal Embed , aka Clipstral | Mistral](https://mistral.ai/news/mistral-multimodal-embed/)

{% endraw %}
