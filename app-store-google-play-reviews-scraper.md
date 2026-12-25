---
layout: default
title: "App Store & Google Play Scraper: Reviews, Charts, Search"
description: "Apple App Store and Google Play in one run: reviews (rating, title, text, version, developer replies, no reviewer names, only-new mode), app details, top free / paid / grossing charts by category and country, and search results with ranks. Give URLs, ids, package names or app names."
permalink: /app-store-google-play-reviews-scraper/
---

# App Store & Google Play Scraper: Reviews, Charts, Search

Apple App Store and Google Play in one run: reviews (rating, title, text, version, developer replies, no reviewer names, only-new mode), app details, top free / paid / grossing charts by category and country, and search results with ranks. Give URLs, ids, package names or app names.

<p><a class="btn" href="https://apify.com/best_celerytop/app-store-google-play-reviews-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=app-store-google-play-reviews-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Reviews from the **Apple App Store** and **Google Play** in one run. Give it app links, ids, package names or just app names, choose countries and filters, and get one clean row per review: stars, title, text, date, app version, helpful votes and the developer's reply. Reviewer names and avatars are never collected.

Three more modes, selected with **What to collect**: **app details** (one row per app and country with rating, rating count, price, version, developer, installs), **top charts** (top free, top paid or top grossing, optionally one category, up to 200 apps per store and country, with rank) and **search** (the apps each store returns for a term, with rank and a name-match flag). Charts and search cost the same per row as reviews.

Typical uses: watch what users say about your app or a competitor's, pull all 1–3 star complaints for a product team, feed reviews into an AI summariser, track new reviews daily with the only-new mode.

## What you can do with it

One dataset row per review:

| Field | Meaning |
| --- | --- |
| `store` | `appstore` or `googleplay` |
| `appId`, `appTitle`, `appUrl`, `developer` | the app (Apple numeric id or Android package name) |
| `country`, `language` | which storefront the review comes from (language applies to Google Play) |
| `reviewId`, `rating`, `title`, `text`, `publishedAt` | the review; `title` exists only in the App Store |
| `appVersion` | the version the user reviewed, when the store gives it |
| `helpfulCount` | helpful / thumbs-up votes |
| `developerReply`, `developerReplyAt` | the developer's public answer (Google Play only; Apple does not publish replies in its public feed) |
| `appAverageRating`, `appRatingCount` | the app's overall rating and number of ratings in that country |
| `firstSeen` | in only-new mode: `true` for every returned review |

The `SUMMARY` record lists every app and country read, with the app details, how many reviews were read, saved, filtered out or seen before, and any error.

## Input

- **Sort**: newest or most helpful. **Max reviews per app and country**: the App Store exposes at most 500 reviews per app and country (10 pages of 50); Google Play paginates further.
- **Only new reviews** keeps the ids already returned in a named key-value store in your account and returns only the rest. Schedule the Actor daily and connect a webhook, Slack or e-mail integration: every run is a feed of new reviews.
- **Language** sets the language of Google Play reviews (`en`, `de`, `pt`…). App Store reviews come in whatever language they were written.

Example input:

```json
{
    "apps": ["https://apps.apple.com/us/app/whatsapp-messenger/id310633997", "com.whatsapp", "Notion"],
    "countries": ["us", "gb", "de"],
    "sort": "newest",
    "maxReviewsPerApp": 500,
    "minRating": 1,
    "maxRating": 3,
    "onlyNew": true
}
```


## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.


---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
