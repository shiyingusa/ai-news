---
layout: story
lang: en
date: 2026-12-01 18:27:29 -0500
issue: "2026-12-01"
story_id: "aws-plans-to-move-its-analytics-stack-to-duckdb-starting-with-athena-a2ef"
permalink: "/2026/12/01/aws-plans-to-move-its-analytics-stack-to-duckdb-starting-with-athena-a2ef/"
title: "AWS plans to move its analytics stack to DuckDB, starting with Athena"
dek: "Amazon Web Services has announced a plan to rebuild its analytics portfolio around DuckDB, an open-source analytical database, beginning with Amazon Athena, according to The New Stack's Paul Sawers."
description: "Amazon Web Services has announced a plan to rebuild its analytics portfolio around DuckDB, an open-source analytical database, beginning with Amazon Athena, according to The New Stack's Paul Sawers."
section: "tech-industry"
rank: 221
edition: 2
section_rank: 1
score: 7.0
status: "Announced"
source_name: "The New Stack"
source_url: "https://thenewstack.io/aws-duckdb-athena-redshift-emr/"
via: "Techmeme"
discussion_url: null
published_at: "2026-12-01T22:20:00+00:00"
tags: ["AWS", "DuckDB", "cloud analytics", "open source", "databases"]
topics: ["aws", "duckdb", "cloud-analytics", "open-source", "databases"]
order: "20261201-2-978"
image: "/assets/stories/2026-12-01/aws-plans-to-move-its-analytics-stack-to-duckdb-starting-with-athena-a2ef-share.jpg"
art: "/assets/stories/2026-12-01/aws-plans-to-move-its-analytics-stack-to-duckdb-starting-with-athena-a2ef.jpg"
thumb: "/assets/stories/2026-12-01/aws-plans-to-move-its-analytics-stack-to-duckdb-starting-with-athena-a2ef-640.jpg"
photo_credit: {"url": "https://pixabay.com/get/g650bf03ad7fe7bf151ce46873bd7643b392e5d3162dc1c91505c19d850c46faa43c7a91c77a98cc0b5775e116c26ec6f4b97c00893204efa51793931c2b81637_1280.jpg", "author": "ColossusCloud", "licence": "Pixabay Content License", "licence_url": "https://pixabay.com/service/license-summary/", "source_url": "https://pixabay.com/photos/server-cloud-development-business-1235959/", "provider": "Pixabay", "width": 1980, "height": 1320}
---

{% raw %}
<div class="story-lead" markdown="1">

Amazon Web Services has announced a plan to rebuild its analytics portfolio around DuckDB, an open-source analytical database, beginning with Amazon Athena, according to The New Stack's Paul Sawers. The report frames the overhaul as a bet on the rise of AI agents as consumers of analytical queries, and comes roughly three months after AWS acquired DuckLabs, the company behind DuckDB.

The report does not specify a migration timeline, which Athena engine versions are affected, or whether existing Athena and Redshift customers will need to change SQL or tooling. AWS has announced the direction rather than shipped it: no general availability date or customer-facing migration path has been described.

</div>

<div class="fact-check" markdown="1">

## Verified and unconfirmed

- **Verified:** The New Stack's Paul Sawers reported that AWS announced a major overhaul of its analytics portfolio that will move it onto the open-source DuckDB database, beginning with Amazon Athena. AWS' own weekly roundup confirmed that the DuckLabs team, the company behind DuckDB, had joined AWS following the acquisition announced in late August 2026.
- **Not yet confirmed:** The available reporting is an aggregator summary linking to The New Stack rather than an AWS primary announcement, so there is no confirmed timeline, no list of services affected beyond Athena, and no detail on whether DuckDB becomes a default engine or an optional one, nor on pricing or performance impact. Earlier commentary that DuckLabs technology would reach S3 or Glue was explicitly speculative.

</div>

## Background

DuckDB is an open-source analytical database that runs in-process, embedded inside an application rather than as a separate server, and is commonly used to query columnar data such as Parquet files quickly; it is often described as a SQLite for analytics. Amazon Athena is AWS's serverless query service for data held in S3, and it is the first product named in the planned migration. The move comes roughly three months after AWS acquired DuckLabs, the company that develops DuckDB, according to the report.

## Why it matters

Teams running Athena queries would be executing them on a different engine, so the practical question for them is compatibility: DuckDB's SQL dialect, functions and extension model differ from Athena's current Presto/Trino-based engine, and the report gives no detail on how AWS intends to bridge that gap. Until AWS publishes its own technical documentation, teams with production Athena workloads should treat existing query behavior and connector integrations as unverified and avoid planning migrations on the basis of this report alone.

## What to watch

Watch for AWS's own announcement or technical documentation naming the first Athena workloads to move, the migration timeline, and whether Redshift and EMR follow as the report suggests. Independent confirmation from AWS matters here because the current account rests on a single press summary rather than a primary AWS post.

## Further reading

- [AWS Weekly Roundup: Welcome DuckLabs to the team, Agentic...](https://techsurvey.info/aws-weekly-roundup-welcome-ducklabs-to-the-team-agentic-resource-discovery-ard-and-more-august-31-2026-amazon-web-services/)
- [AWS to acquire DuckLabs , the Amsterdam-based company behind...](https://www.linkedin.com/posts/brian-mullins-808a0546_aws-to-acquire-ducklabs-the-amsterdam-based-activity-7498474219521916929-EG0J)
- [AWS Weekly Roundup: Welcome DuckLabs to the team... | Tech Bytes](https://techbytes.app/posts/aws-weekly-roundup-welcome-ducklabs-to-the-team-agentic-resource-discovery-ard-a/)

{% endraw %}
