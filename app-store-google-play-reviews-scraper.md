---
layout: default
title: "App Store & Google Play Scraper: Reviews, Charts, Search"
description: "Apple App Store and Google Play in one run: reviews (rating, title, text, version, developer replies, no reviewer names, only-new mode), app details, top free / paid / grossing charts by category and country, and search results with ranks. Give URLs, ids, package names or app names."
permalink: /app-store-google-play-reviews-scraper/
store_url: https://apify.com/best_celerytop/app-store-google-play-reviews-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=app-store-google-play-reviews-scraper
related:
  - title: "Company Research Report by Domain: Jobs, Contacts, News, Apps"
    url: /company-research-report/
  - title: "Shopify & WooCommerce Products Scraper with Price Tracking"
    url: /shopify-woocommerce-products-scraper/
---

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

## Analysis report

Switch on **Write an analysis report** (`analyzeReviews`) and the run also writes a report to its key-value store. The dataset rows do not change.

| Record | Content |
| --- | --- |
| `REVIEW_ANALYSIS.html` | readable page with a comparison of the apps and a section per app |
| `REVIEW_ANALYSIS` | the comparison as JSON, the rules used, and the names of the reports per app |
| `REVIEW_REPORT-<store>-<app id>` and the same name with `.html` | the full report of one app |

Each report has:

- **Stars**: distribution, average and share of 1–3 star reviews, by month and by country.
- **Versions**: average per app version. A version is flagged as worse only when it and the previous version with enough reviews both have **at least 30 reviews**, its average is at least 0.5 stars lower, and the difference exceeds two standard errors. This shows that the ratings fell at that time, not why.
- **Complaint themes** in 1–3 star reviews: crashes and bugs, login, payments and subscriptions, ads, speed and battery, updates, support, missing features, usability, lost data and notifications, content quality, privacy and spam. Each comes with its share, the words that matched and up to 3 short quotes.
- **Feature requests**: phrases such as "please add", "I wish it had" or "would be nice if".
- **Not covered**: the share of reviews that no rule matched.

What to know before you rely on it:

- Themes are **keyword rules, not an AI reading the text**. The patterns are listed in the JSON. Irony and unusual wording are missed, and a word can match in the wrong sense. In our test runs on large apps, 40 to 80% of the low-star reviews matched no theme, often because they were very short ("bad app").
- The rules cover **English only**. Reviews in other languages count in the ratings, but almost none of them match a theme. The report estimates how many there are.
- The report uses all reviews read in this run, not every review of the app. **Posted after** applies; the star filters, **Only new reviews** and the row limit do not, so the star distribution stays complete. For popular apps 500 newest reviews may cover only a few days: raise **Max reviews per app and country** for a trend over months (the App Store ends at 500).
- An app read in several countries gets one report. Google Play often returns the same reviews for several countries; duplicates are counted once.
- Quotes carry no reviewer names. E-mail addresses, links, @handles and long numbers inside a quote are masked; a name that someone typed into the review text is not recognised.

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server. Programmatic access uses your own Apify API token; the data sources themselves need no keys.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

