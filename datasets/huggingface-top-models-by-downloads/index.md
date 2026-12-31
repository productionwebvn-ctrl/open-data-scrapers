---
layout: default
title: Top 1,000 Hugging Face models by 30-day downloads (Dec 2026)
description: The 1,000 most-downloaded model repositories on the Hugging Face Hub as of 31 December 2026, ranked by downloads over the trailing 30 days (the Hub API returns at most 1,000 repositories per listing, hence the cut at rank 1,000), with likes, license, pipeline task, library, parameter count
permalink: /datasets/huggingface-top-models-by-downloads/
store_url: https://apify.com/best_celerytop/huggingface-hub-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=dataset-huggingface-top-models-by-downloads
store_label: Build your own version on Apify
dataset:
  name: Top 1,000 Hugging Face models by 30-day downloads (Dec 2026)
  description: The 1,000 most-downloaded model repositories on the Hugging Face Hub as of 31 December 2026, ranked by downloads over the trailing 30 days (the Hub API returns at most 1,000 repositories per listing, hence the cut at rank 1,000), with likes, license, pipeline task, library, parameter counts, architectures, base models, storage and tags. Collected with the Hugging Face Hub Scraper Apify Actor from the public Hub API (listing plus one detail request per model). Download counts are the Hub's rolling 30-day figures, not all-time totals; parameter counts come from safetensors metadata and are missing for GGUF-only or legacy repositories.
  keywords:
  - Hugging Face
  - machine learning models
  - LLM
  - downloads
  - open source AI
  - transformers
  - model hub
  - ranking
  collected_at: '2026-12-31'
  source_url: https://huggingface.co/models?sort=downloads
  column_names:
  - rank
  - id
  - author
  - name
  - pipeline
  - library
  - downloads30d
  - likes
  - license
  - languages
  - gated
  - parameters
  - parameterDtypes
  - modelType
  - architectures
  - baseModels
  - datasetsUsed
  - arxivIds
  - filesCount
  - usedStorageBytes
  - spacesUsingCount
  - tags
  - createdAt
  - lastModified
  - url
---

The 1,000 most-downloaded model repositories on the Hugging Face Hub as of 31 December 2026, ranked by downloads over the trailing 30 days (the Hub API returns at most 1,000 repositories per listing, hence the cut at rank 1,000), with likes, license, pipeline task, library, parameter counts, architectures, base models, storage and tags. Collected with the Hugging Face Hub Scraper Apify Actor from the public Hub API (listing plus one detail request per model). Download counts are the Hub's rolling 30-day figures, not all-time totals; parameter counts come from safetensors metadata and are missing for GGUF-only or legacy repositories.

**Download:** [data.csv](data.csv) (1,000 rows, 25 columns, UTF-8, header row). License for this compiled table: CC BY 4.0; the underlying records belong to Hugging Face Hub and keep their own terms. Collected on 2026-12-31 with the code of the Apify Actor [best_celerytop/huggingface-hub-scraper](https://apify.com/best_celerytop/huggingface-hub-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=dataset-huggingface-top-models-by-downloads) (first version: 2026-12-26).

**What changed since 26 December:** [changes-2026-12-26-to-2026-12-31.csv](changes-2026-12-26-to-2026-12-31.csv) (1,039 rows): every model that stayed in, entered or left the top 1,000, with rank, downloads and likes on both dates.

## Columns

| Column | Type | Meaning |
|---|---|---|
| `rank` | integer | Rank by 30-day downloads |
| `id` | string | Repository id author/name |
| `author` | string | User or organization |
| `name` | string | Model name |
| `pipeline` | string | Pipeline tag (task) |
| `library` | string | Primary library (transformers, diffusers, gguf...) |
| `downloads30d` | integer | Downloads in the last 30 days |
| `likes` | integer | Likes |
| `license` | string | License tag |
| `languages` | string | Language codes, '; '-separated |
| `gated` | boolean | Access requires accepting terms |
| `parameters` | integer | Total parameter count from safetensors metadata |
| `parameterDtypes` | string | Parameter dtypes |
| `modelType` | string | config.json model_type |
| `architectures` | string | Model architectures |
| `baseModels` | string | Base models this is derived from |
| `datasetsUsed` | string | Training datasets declared in the card |
| `arxivIds` | string | arXiv paper ids |
| `filesCount` | integer | Number of files in the repository |
| `usedStorageBytes` | integer | Storage used by the repository in bytes |
| `spacesUsingCount` | integer | Spaces using this model |
| `tags` | string | All Hub tags |
| `createdAt` | string | Repository creation date |
| `lastModified` | string | Last commit date |
| `url` | string | Hugging Face model page |

## How to refresh it

Open the Actor on Apify, keep the input below and run it; the dataset you get is the current version of this table. Schedule the run to keep a living copy.

```json
{}
```

Source: [Hugging Face Hub](https://huggingface.co/models?sort=downloads). Caveats: see the description above.
