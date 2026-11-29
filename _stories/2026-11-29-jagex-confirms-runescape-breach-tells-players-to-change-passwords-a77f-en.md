---
layout: story
lang: en
date: 2026-11-29 18:21:40 -0500
issue: "2026-11-29"
story_id: "jagex-confirms-runescape-breach-tells-players-to-change-passwords-a77f"
permalink: "/2026/11/29/jagex-confirms-runescape-breach-tells-players-to-change-passwords-a77f/"
title: "Jagex confirms RuneScape breach, tells players to change passwords"
dek: "RuneScape and Old School RuneScape went offline on Saturday after developer Jagex detected unauthorized access to its systems…"
description: "RuneScape and Old School RuneScape went offline on Saturday after developer Jagex detected unauthorized access to its systems…"
section: "tech-industry"
rank: 205
edition: 2
section_rank: 2
score: 7.0
status: null
source_name: "The Verge"
source_url: "https://www.theverge.com/tech/1045947/runescape-breach"
via: null
discussion_url: null
published_at: "2026-11-29T20:02:26+00:00"
tags: ["cybersecurity", "data breach", "gaming", "Jagex", "RuneScape"]
topics: ["cybersecurity", "data-breach", "gaming", "jagex", "runescape"]
order: "20261129-2-994"
image: "/assets/stories/2026-11-29/jagex-confirms-runescape-breach-tells-players-to-change-passwords-a77f-share.jpg"
art: "/assets/stories/2026-11-29/jagex-confirms-runescape-breach-tells-players-to-change-passwords-a77f.jpg"
thumb: "/assets/stories/2026-11-29/jagex-confirms-runescape-breach-tells-players-to-change-passwords-a77f-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gced7fd8e0a60a72b39f68dbc0fd4422791b8a16135401bd6e421639c9052fb35bb0966fa446d1a73dd3acd04fe7a7caaba3a2d6b8d8035841eba09a3ecb69e99_1280.jpg", "author": "AidanHowe", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/dice-chips-online-gambling-5012425/", "provider": "Pixabay", "width": 3840, "height": 2160}
---

{% raw %}
<div class="story-lead" markdown="1">

RuneScape and Old School RuneScape went offline on Saturday after developer Jagex detected unauthorized access to its systems, and Jagex has since confirmed a breach that exposed millions of player email addresses along with potentially hashed passwords and authenticator information. Service has been restored, and Jagex is telling all players to change their passwords immediately; it notes that decrypting a hashed password is very difficult but that precautions are still warranted.

Authenticator-app two-factor authentication has been temporarily disabled, so affected players must sign in using email authentication until it is switched back on.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Jagex itself confirmed the unauthorized access and the resulting downtime, says service has been restored, advises all players to change their passwords, and states that authenticator-app two-factor has been temporarily disabled in favor of email authentication.
- **Not yet confirmed:** the scope of what was actually taken — hashed passwords and authenticator data are described as potentially exposed, not confirmed — and the "millions" figure for affected email addresses comes from press reporting rather than a number given in Jagex's advisory; the source also does not say how the intrusion occurred.

</div>

## What the exposed data means

Account passwords are normally stored as hashes — one-way cryptographic digests rather than the plain text — so an attacker holding a hash must guess passwords offline and check each guess against it, which is slow for strong passwords but practical for weak or reused ones. An authenticator app adds a second login factor: a rotating code generated on the player's own device. Jagex said app-based authentication has been temporarily disabled, so sign-in currently falls back to email authentication instead.

## Why it matters

Anyone with a RuneScape or Old School RuneScape account should change that password now, and change it anywhere else it was reused, since exposed email addresses make credential-stuffing attempts against other services easier. Until Jagex re-enables authenticator apps, players relying on app-based two-factor are down to email authentication, which is worth confirming is set up correctly on their account.

## What to watch

Jagex's follow-up advisories for the return of authenticator-app two-factor and for the results of its investigation into how the intrusion happened and which account data was actually taken.

{% endraw %}
