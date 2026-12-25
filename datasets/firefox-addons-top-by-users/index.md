---
layout: default
title: Top 2,000 Firefox add-ons by daily users (Dec 2026)
description: The 2,000 Firefox extensions with the most average daily users on addons.mozilla.org (AMO) as of 26 December 2026, with downloads, ratings, Recommended status, license, permissions, version and compatibility data. Collected with the Firefox Add-ons Scraper Apify Actor from the public AMO A
permalink: /datasets/firefox-addons-top-by-users/
store_url: https://apify.com/best_celerytop/firefox-addons-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=dataset-firefox-addons-top-by-users
store_label: Build your own version on Apify
dataset:
  name: Top 2,000 Firefox add-ons by daily users (Dec 2026)
  description: The 2,000 Firefox extensions with the most average daily users on addons.mozilla.org (AMO) as of 26 December 2026, with downloads, ratings, Recommended status, license, permissions, version and compatibility data. Collected with the Firefox Add-ons Scraper Apify Actor from the public AMO API in one run (extensions only; themes, dictionaries and language packs excluded). User counts are Mozilla's average-daily-user telemetry figures; the cut-off at rank 2,000 is about 1,740 daily users. Developer names and contact details are not included.
  keywords:
  - Firefox
  - browser extensions
  - add-ons
  - Mozilla
  - AMO
  - daily users
  - ranking
  - privacy
  collected_at: '2026-12-26'
  source_url: https://addons.mozilla.org/en-US/firefox/search/?sort=users&type=extension
  column_names:
  - rank
  - id
  - slug
  - name
  - summary
  - categories
  - tags
  - averageDailyUsers
  - weeklyDownloads
  - ratingAverage
  - ratingCount
  - reviewCount
  - isRecommended
  - promoted
  - license
  - licenseSlug
  - hasPrivacyPolicy
  - requiresPayment
  - permissionsCount
  - permissions
  - hostPermissionsCount
  - latestVersion
  - latestVersionDate
  - fileSizeBytes
  - firefoxMinVersion
  - androidCompatible
  - createdAt
  - lastUpdatedAt
  - homepage
  - url
---

The 2,000 Firefox extensions with the most average daily users on addons.mozilla.org (AMO) as of 26 December 2026, with downloads, ratings, Recommended status, license, permissions, version and compatibility data. Collected with the Firefox Add-ons Scraper Apify Actor from the public AMO API in one run (extensions only; themes, dictionaries and language packs excluded). User counts are Mozilla's average-daily-user telemetry figures; the cut-off at rank 2,000 is about 1,740 daily users. Developer names and contact details are not included.

**Download:** [data.csv](data.csv) (2,000 rows, 30 columns, UTF-8, header row). License for this compiled table: CC BY 4.0; the underlying records belong to Firefox Add-ons (addons.mozilla.org, Mozilla) and keep their own terms. Collected on 2026-12-26 with the Apify Actor [best_celerytop/firefox-addons-scraper](https://apify.com/best_celerytop/firefox-addons-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=dataset-firefox-addons-top-by-users) in 38 seconds; run id `a1kflcxcgBj56m6vF`.

## Columns

| Column | Type | Meaning |
|---|---|---|
| `rank` | integer | Rank by average daily users |
| `id` | integer | AMO numeric add-on id |
| `slug` | string | AMO slug |
| `name` | string | Add-on name |
| `summary` | string | Short summary |
| `categories` | string | AMO categories, '; '-separated |
| `tags` | string | AMO tags |
| `averageDailyUsers` | integer | Average daily users |
| `weeklyDownloads` | integer | Downloads in the last week |
| `ratingAverage` | number | Average rating 0-5 |
| `ratingCount` | integer | Number of ratings |
| `reviewCount` | integer | Number of text reviews |
| `isRecommended` | boolean | Mozilla Recommended badge |
| `promoted` | string | Promotion categories (recommended, line, ...) |
| `license` | string | License name |
| `licenseSlug` | string | License identifier |
| `hasPrivacyPolicy` | boolean | Has a privacy policy |
| `requiresPayment` | boolean | Requires payment |
| `permissionsCount` | integer | Number of WebExtension API permissions |
| `permissions` | string | WebExtension API permissions |
| `hostPermissionsCount` | integer | Number of host permissions |
| `latestVersion` | string | Latest version |
| `latestVersionDate` | string | Latest version release date |
| `fileSizeBytes` | integer | Size of the latest XPI in bytes |
| `firefoxMinVersion` | string | Minimum Firefox version |
| `androidCompatible` | boolean | Compatible with Firefox for Android |
| `createdAt` | string | First published on AMO |
| `lastUpdatedAt` | string | Last update on AMO |
| `homepage` | string | Developer homepage |
| `url` | string | AMO listing page |

## How to refresh it

Open the Actor on Apify, keep the input below and run it; the dataset you get is the current version of this table. Schedule the run to keep a living copy.

```json
{}
```

Source: [Firefox Add-ons (addons.mozilla.org, Mozilla)](https://addons.mozilla.org/en-US/firefox/search/?sort=users&type=extension). Caveats: see the description above.
