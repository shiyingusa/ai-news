---
layout: story
lang: en
date: 2026-11-29 18:21:36 -0500
issue: "2026-11-29"
story_id: "expressvpn-research-reports-nearly-2b-credentials-in-a-public-database-cdbe"
permalink: "/2026/11/29/expressvpn-research-reports-nearly-2b-credentials-in-a-public-database-cdbe/"
title: "ExpressVPN research reports nearly 2B credentials in a public database"
dek: "ExpressVPN's research team says it found a publicly accessible database exposing nearly two billion credentials, and published the finding in its own research post."
description: "ExpressVPN's research team says it found a publicly accessible database exposing nearly two billion credentials, and published the finding in its own research post."
section: "tech-industry"
rank: 204
edition: 2
section_rank: 1
score: 7.0
status: "Released"
source_name: "expressvpn.com"
source_url: "https://www.expressvpn.com/research/2billion-credentials-exposed"
via: "Hacker News"
discussion_url: "https://news.ycombinator.com/item?id=50690043"
published_at: "2026-11-29T17:26:09+00:00"
tags: ["data breach", "credential exposure", "cybersecurity", "privacy", "ExpressVPN"]
topics: ["data-breach", "credential-exposure", "cybersecurity", "privacy", "expressvpn"]
order: "20261129-2-995"
image: "/assets/stories/2026-11-29/expressvpn-research-reports-nearly-2b-credentials-in-a-public-database-cdbe-share.jpg"
art: "/assets/stories/2026-11-29/expressvpn-research-reports-nearly-2b-credentials-in-a-public-database-cdbe.jpg"
thumb: "/assets/stories/2026-11-29/expressvpn-research-reports-nearly-2b-credentials-in-a-public-database-cdbe-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/gc14755f9e0fcf2a2afac3402b0b4d30964d50e679d1bd00ec9d7056391aabb1d56012d7116784d84a7e8df0cce2679d3f46497e26739fa1bf8661d0d28db1d85_1280.jpg", "author": "ColossusCloud", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/server-cloud-development-business-1235959/", "provider": "Pixabay", "width": 1980, "height": 1320}
---

{% raw %}
<div class="story-lead" markdown="1">

ExpressVPN's research team says it found a publicly accessible database exposing nearly two billion credentials, and published the finding in its own research post. That post does not identify who operated the database, which sites or services the credentials belong to, whether the records are newly captured or repackaged from older breaches, or what remediation has followed, and no independent party is reported to have confirmed the figure.

The practical risk for users is credential stuffing — attackers replaying leaked username-and-password pairs against unrelated services where people reused them.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** Security researcher Jeremiah Fowler found a publicly accessible database with no password protection or encryption holding roughly 2 billion credential records across 8,471 folders in plaintext, findings he shared with ExpressVPN (ExpressVPN research; Cybernews and How-To Geek independently reported the same folder count and scale).
- **Not yet confirmed:** Who operated the database and what it was for — ExpressVPN's write-up describes it as apparently an illicit underground marketplace or possibly a legitimate research dataset — as well as whether the credentials are newly stolen or aggregated from earlier breaches, which services and how many distinct users are affected, and whether anyone was notified or the data secured. The research is vendor-published rather than an independent audit, and no source gives a confirmed disclosure date.

</div>

## Background

Exposed storage buckets and unauthenticated databases are routinely found by researchers scanning the public internet; this one was discovered by cybersecurity researcher Jeremiah Fowler, who shared his findings with ExpressVPN. According to reporting on the findings, the repository held 8,471 folders containing an estimated 2 billion credential records with no password protection or encryption, including more than 608 million Gmail-related records. Large collections like this are usually compilation dumps rather than the output of a single intrusion, which makes it hard to tell which credentials are new.

## Why it matters

Because the report names no affected services, readers cannot target a cleanup at one account; the defensive response is generic — check whether an address appears in a breach-notification service such as Have I Been Pwned, replace reused passwords with unique ones stored in a password manager, and turn on phishing-resistant second factors such as passkeys or hardware keys where offered.

## What to watch

Whether the dataset is added to Have I Been Pwned's searchable index, the check commenters asked about, would let individuals test their own addresses; no such indexing has been reported so far.

## Further reading

- [Massive Password Leak Exposes Nearly 2 Billion Login Records...](https://wccftech.com/massive-password-leak-exposes-nearly-2-billion-login-records-including-amazon-google-netflix-and-paypal-credentials-even-2fa-may-not-be-enough/)
- [2 billion passwords are exposed , and multiple malware strains are...](https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/)
- [2 Billion Credentials Exposed in Massive Database Leak](https://www.expressvpn.com/research/2billion-credentials-exposed)
- [2 Billion Records Exposed in Massive Credential Leak | Cybernews](https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/)
- [2 billion passwords are exposed, and multiple malware strains ...](https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/)

<div class="community" markdown="1">

## Community discussion: opinion, not evidence

Commenters treated the dataset as something to defend against rather than a story to verify: one asked whether it has been or can be indexed by Have I Been Pwned so people can check their own exposure, and another asked how to load it into a local database for that purpose. A separate comment recommended Syncthing plus KeePass — self-hosted sync with a local password manager — as the tooling for handling credentials.

</div>

{% endraw %}
