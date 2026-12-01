---
layout: story
lang: en
date: 2026-12-01 06:31:19 -0500
issue: "2026-12-01"
story_id: "mit-s-sogrand-decoder-cuts-simulated-quantum-errors-more-than-100-fold-ed62"
permalink: "/2026/12/01/mit-s-sogrand-decoder-cuts-simulated-quantum-errors-more-than-100-fold-ed62/"
title: "MIT's SOGRAND decoder cuts simulated quantum errors more than 100-fold"
dek: "Researchers at MIT and Northeastern University have adapted SOGRAND — a decoder originally built for wireless communication…"
description: "Researchers at MIT and Northeastern University have adapted SOGRAND — a decoder originally built for wireless communication…"
section: "chips-compute"
rank: 22
edition: 0
section_rank: 4
score: 7.0
status: "Demonstrated"
source_name: "MIT News"
source_url: "https://news.mit.edu/2026/new-study-improves-error-correction-in-quantum-systems-1201"
via: null
discussion_url: null
published_at: "2026-12-01T05:00:00+00:00"
tags: ["quantum error correction", "quantum computing", "decoders", "MIT research", "scalability"]
topics: ["quantum-error-correction", "quantum-computing", "decoders", "mit-research", "scalability"]
order: "20261201-0-977"
image: "/assets/stories/2026-12-01/mit-s-sogrand-decoder-cuts-simulated-quantum-errors-more-than-100-fold-ed62-share.jpg"
art: "/assets/stories/2026-12-01/mit-s-sogrand-decoder-cuts-simulated-quantum-errors-more-than-100-fold-ed62.jpg"
thumb: "/assets/stories/2026-12-01/mit-s-sogrand-decoder-cuts-simulated-quantum-errors-more-than-100-fold-ed62-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gbc2f3aa78cd95b24f8af8280a4adb37e1998b5b7d2348f0074f14711a8cbee075da095bd6e2fe5def1c904a73062691aed4bf71022826f211454497522fe58ca_1280.jpg", "author": "Simon", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/keyboard-computer-keys-white-886462/", "provider": "Pixabay", "width": 4608, "height": 2592}
---

{% raw %}
<div class="story-lead" markdown="1">

Researchers at MIT and Northeastern University have adapted SOGRAND — a decoder originally built for wireless communication — to quantum error correction, reporting in Physical Review A that simulations on quantum Tanner codes cut unfixable errors by more than two orders of magnitude versus standard baselines. The decoder works on larger blocks of encoded qubits at once and passes probability estimates, or “soft” information, between them instead of committing to a yes/no error decision, which the authors say avoids trapping sets and speeds convergence.

Combining SOGRAND with ordered statistics decoding reduced the simulated error rate by a further order of magnitude. The results are from simulations, not qubit hardware; the authors describe a SOGRAND chip and tests on other code families as future work.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** MIT News reports that a paper by Muriel Médard, lead author Lukas Rapp (MIT EECS), Eugene Tang and Ken R. Duffy (Northeastern) appeared in Physical Review A, describing a decoder adapted from their SOGRAND algorithm for quantum Tanner codes; in the researchers' simulations it reduced unfixable (logical) errors by more than two orders of magnitude versus standard baselines, and adding ordered statistics decoding cut the error rate by a further order of magnitude.
- **Not yet confirmed:** All performance figures come from the team's own simulations rather than an independent benchmark or a hardware demonstration — the release describes the benefits as something that "could someday" improve quantum computers, and says a SOGRAND chip is a future goal. The release gives no qubit counts, code sizes, noise-model parameters or measured speed-up numbers, and does not state whether the ordered statistics decoding it says is no longer needed was still used to obtain the headline two-orders-of-magnitude result.

</div>

## Background

Quantum error correction works by spreading one logical qubit across many physical qubits using codes such as quantum Tanner codes, then reading indirect "syndrome" signals, since measuring the qubits directly would destroy the information they hold. A decoder must infer from those syndromes which error most likely occurred, and conventional decoders walk the qubit grid sequentially, making hard yes/no calls that can stall in mathematical loops known as trapping sets, while near-identical error patterns often force a costly cleanup step called ordered statistics decoding. The MIT and Northeastern team's method adapts SOGRAND (Soft-Output Guessing Random Additive Noise Decoding), a universal decoder the same researchers previously built for wireless communication, where a receiver ranks the likeliest noise patterns that could have corrupted a signal.

## Why it matters

For groups building decoders for quantum Tanner codes, the reported advantage is practical: SOGRAND can work on larger component codes and, in the baseline comparison, removes the need for ordered statistics decoding, a costly cleanup step. The open compatibility question is hardware — the paper's gains come from simulations, so latency, resource use and behavior on real syndrome data from a control chip remain untested.

## What to watch

The authors say their next steps are to build a SOGRAND chip for quantum error correction and test the decoder on other quantum code families; no timeline or hardware performance target is given.

{% endraw %}
