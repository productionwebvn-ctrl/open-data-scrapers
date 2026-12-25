---
layout: default
title: Top 2,000 VS Code Marketplace extensions by installs (Dec 2026)
description: The 2,000 most-installed extensions on the Visual Studio Code Marketplace as of 26 December 2026, with installs, downloads, ratings, categories, tags, publisher verification and release dates. Collected with the VS Code Extensions Scraper Apify Actor by running 25 broad Marketplace searche
permalink: /datasets/vscode-marketplace-top-extensions/
store_url: https://apify.com/best_celerytop/vscode-extensions-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=dataset-vscode-marketplace-top-extensions
store_label: Build your own version on Apify
dataset:
  name: Top 2,000 VS Code Marketplace extensions by installs (Dec 2026)
  description: The 2,000 most-installed extensions on the Visual Studio Code Marketplace as of 26 December 2026, with installs, downloads, ratings, categories, tags, publisher verification and release dates. Collected with the VS Code Extensions Scraper Apify Actor by running 25 broad Marketplace searches sorted by installs (6,000 unique extensions with 10,000+ installs retrieved) and keeping the top 2,000. Because the Marketplace has no unfiltered listing, an extension whose name, description and tags match none of the 25 search words could be missing; the cut-off at rank 2,000 is about 66,500 installs.
  keywords:
  - VS Code
  - extensions
  - Visual Studio Code Marketplace
  - developer tools
  - installs
  - ranking
  - software
  collected_at: '2026-12-26'
  source_url: https://marketplace.visualstudio.com/vscode
  column_names:
  - rank
  - extensionId
  - displayName
  - publisher
  - publisherDisplayName
  - publisherVerified
  - shortDescription
  - categories
  - tags
  - installs
  - downloads
  - averageRating
  - weightedRating
  - ratingCount
  - trendingMonthly
  - publishedAt
  - lastUpdatedAt
  - latestVersion
  - preRelease
  - vscodeEngine
  - webExtension
  - pricing
  - repository
  - url
---

The 2,000 most-installed extensions on the Visual Studio Code Marketplace as of 26 December 2026, with installs, downloads, ratings, categories, tags, publisher verification and release dates. Collected with the VS Code Extensions Scraper Apify Actor by running 25 broad Marketplace searches sorted by installs (6,000 unique extensions with 10,000+ installs retrieved) and keeping the top 2,000. Because the Marketplace has no unfiltered listing, an extension whose name, description and tags match none of the 25 search words could be missing; the cut-off at rank 2,000 is about 66,500 installs.

**Download:** [data.csv](data.csv) (2,000 rows, 24 columns, UTF-8, header row). License for this compiled table: CC BY 4.0; the underlying records belong to Visual Studio Code Marketplace (Microsoft) and keep their own terms. Collected on 2026-12-26 with the Apify Actor [best_celerytop/vscode-extensions-scraper](https://apify.com/best_celerytop/vscode-extensions-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=dataset-vscode-marketplace-top-extensions) in 74 seconds; run id `QOP5upgqDVySEfChr`.

## Columns

| Column | Type | Meaning |
|---|---|---|
| `rank` | integer | Rank by install count in this table |
| `extensionId` | string | Marketplace identifier publisher.name |
| `displayName` | string | Display name |
| `publisher` | string | Publisher ID |
| `publisherDisplayName` | string | Publisher display name |
| `publisherVerified` | boolean | Publisher verified by Microsoft |
| `shortDescription` | string | Short description |
| `categories` | string | Marketplace categories, '; '-separated |
| `tags` | string | Marketplace tags, '; '-separated |
| `installs` | integer | Total installs |
| `downloads` | integer | Total downloads (installs plus updates in the Marketplace statistic) |
| `averageRating` | number | Average rating 0-5 |
| `weightedRating` | number | Bayesian weighted rating |
| `ratingCount` | integer | Number of ratings |
| `trendingMonthly` | number | Marketplace monthly trending score |
| `publishedAt` | string | First published date |
| `lastUpdatedAt` | string | Last update date |
| `latestVersion` | string | Latest version |
| `preRelease` | boolean | Has a pre-release channel |
| `vscodeEngine` | string | Required VS Code engine version |
| `webExtension` | boolean | Runs in VS Code for the Web |
| `pricing` | string | Pricing label (Free, Trial...) |
| `repository` | string | Source repository URL |
| `url` | string | Marketplace page |

## How to refresh it

Open the Actor on Apify, keep the input below and run it; the dataset you get is the current version of this table. Schedule the run to keep a living copy.

```json
{}
```

Source: [Visual Studio Code Marketplace (Microsoft)](https://marketplace.visualstudio.com/vscode). Caveats: see the description above.
