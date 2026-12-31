---
layout: default
title: "Google News Monitor: Brand Alerts, Publisher Links & Text"
description: "Monitors Google News for your keywords, brands, competitors and topics via its public RSS feeds. One row per article with the publisher's own link and, optionally, the full article text. Deduplicated across queries, only-new mode for scheduled alerts and webhooks. Any language and country."
permalink: /google-news-keyword-monitor/
store_url: https://apify.com/best_celerytop/google-news-keyword-monitor?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=google-news-keyword-monitor
related:
  - title: "Company Research Report by Domain: Jobs, Contacts, News, Apps"
    url: /company-research-report/
  - title: "Website Screenshot & Change Monitor: Full Page, Element, Diff"
    url: /website-screenshot-change-monitor/
  - title: "Dev.to Scraper: DevTo Articles, Authors, Reactions & Comments"
    url: /devto-articles-scraper/
shot: /assets/img/shots/google-news-keyword-monitor.png
shot_caption: "Output of a scheduled run for the query 'Apify': every row carries the publisher's own URL, not a Google redirect."
---

Monitors Google News for your keywords — a brand, a competitor, a product, a person, an industry term — and returns one row per article: title, publisher, publication date, the publisher's own link and, if you want, the full article text. It reads the **public Google News RSS feeds** (search feeds, topic headline feeds, and `site:` feeds for a single publication) in any language and country edition. Results are deduplicated across queries, and the **only-new mode** turns a schedule into an alert: every run returns just the articles that were not there before.

Typical uses: brand and competitor monitoring, PR and media coverage tracking, market and industry research, a daily newsletter or Slack digest, feeding full articles to an LLM for summaries or sentiment.

## What you can do with it

One row per article in the dataset:

| Field | Meaning |
| --- | --- |
| `query` | the query that found the article, or `topic:TECHNOLOGY` for topic feeds |
| `title` | headline (Google's ` - Publisher` suffix removed) |
| `link` | the publisher's own article URL (default), or Google's redirect link when resolving is off or failed |
| `googleNewsLink`, `linkResolved`, `resolveMethod` | the Google link as found in the feed, whether `link` was resolved, and how (`decoded`, `redirect`, `google-decoder`) |
| `source`, `sourceUrl` | publisher name and the publisher's site |
| `publishedAt` | publication time (ISO 8601, UTC) |
| `description` | Google's snippet as plain text: headline and publisher, for top stories the related headlines (not the article body) |
| `articleText`, `articleHeadline`, `articleAuthor`, `articlePublishedAt`, `articleImage`, `articleWordCount`, `articleNote` | with **Fetch article text** on: the article body as plain text with its metadata from the publisher page, or `articleNote` saying why there is none |
| `storyId`, `storySize`, `storyPublishers`, `isMainArticle` | only with **Group articles about the same story**: which story the article belongs to, how many articles and different publishers of this run cover it, and whether this row is the story's earliest article |
| `guid` | Google's article id, the key used for deduplication |
| `language`, `country` | the edition the article came from |
| `firstSeen` | `true` in only-new mode (every returned row is new); `null` otherwise |
| `fetchedAt`, `note` | when the feed was read; anything worth knowing (e.g. why a link stayed a Google link) |

The key-value store record `SUMMARY` lists, per query: feed URL, HTTP status, articles in the feed, returned, new, duplicates, time — handy for a webhook step or a health check.

## Input

- For every query the Actor reads `https://news.google.com/rss/search?q=…` for the chosen edition (`hl`, `gl`, `ceid` from **Language** and **Country**); topics use the `rss/headlines/section/topic/<TOPIC>` feed. Plain HTTPS requests with a normal browser User-Agent, at most 3 feeds at a time, 300 ms apart, 15 s limit per feed. Nothing is logged in, no cookies, no proxies, nothing is bypassed: if Google answers 429 or 403, that query is reported in `SUMMARY` and the run moves on.
- **Google News search operators** work in the queries: `"exact phrase"`, `apple OR microsoft`, `-word` to exclude, `site:reuters.com` for one publication, `intitle:recall`, `when:24h` / `when:7d` for a time window (or use the **Time window** option, which appends `when:` for you). Example: `"Acme Corp" OR "Acme Inc" -jobs when:7d`.
- **Topics**: BUSINESS, TECHNOLOGY, SCIENCE, HEALTH, SPORTS, ENTERTAINMENT, WORLD, NATION — the edition's headline sections. They have no server-side time window, so the Actor filters them by `publishedAt` when a window is set.
- **Deduplication**: the same story found by two queries is returned once (by Google's article id, then by link).
- **Only new**: with `onlyNew` on, the ids of all returned articles are kept in a named key-value store in your account (`news-monitor-seen` by default; choose another name per monitor). The first run returns everything; every later run returns only articles not returned before. An article cut off by **Max articles per query** is not marked as seen, so it can still come in a later run.
- **Resolve publisher links** (on by default): Google's article links are redirect links on news.google.com. Legacy ids carry the publisher URL inside and are decoded locally. Current ids are resolved the way Google's own article page does it: the Actor reads that page (it carries a signature for the id) and asks Google's decoder endpoint for the URL, one request every 1.5 s. This is the same exchange a reader's browser makes when opening the link; nothing is bypassed, but it is an undocumented interface that Google can change at any time, so a row whose link could not be resolved keeps the Google link with `linkResolved = false` and a `note`. Google rate-limits these requests: after an HTTP 429 the Actor pauses 45 s and retries once, and after three refusals it stops resolving for the run. The publisher's domain is always in `sourceUrl`.
- **Fetch article text** (off by default): reads every resolved publisher page with a plain HTTP request and takes the article from the page's schema.org markup (`NewsArticle` / `Article` JSON-LD) or, failing that, from its paragraphs. Publishers that refuse automated readers (HTTP 403), paywalled pages and script-rendered pages give `articleNote` instead of text; in practice about half of the publisher pages yield the text (the rest refuse automated readers or render the article with scripts). No browser, no proxies, no paywall tricks.

Example input:

```json
{
    "queries": ["\"Acme Corp\" OR \"Acme Inc\" -jobs", "site:techcrunch.com Acme"],
    "topics": ["TECHNOLOGY"],
    "language": "en",
    "country": "US",
    "timeWindow": "24h",
    "maxItemsPerQuery": 100,
    "onlyNew": true,
    "stateStoreName": "acme-news-seen",
    "includeDescription": true,
    "resolveLinks": true,
    "fetchArticleText": true,
    "groupSimilar": true
}
```

## Stories and digest

**Group articles about the same story** (`groupSimilar`, off by default): the headlines of all articles in the run are compared and the ones about the same story get the same `storyId`. No row is dropped. The run also writes a digest to the key-value store, `DIGEST.html` (a page to read or e-mail) and `DIGEST` (JSON), with the stories that most publishers wrote about on top. `storyWindowHours` (default 72) limits how long after its first article a story can grow. Switch on **Save only the main article of each story** (`onlyMainArticle`) to get one row per story, its earliest article; the others are listed in the digest, with Google links.

Story grouping compares words in headlines; it does not understand them. The same event under very different headlines can stay split in two stories, and template headlines ("Stock X on Monday", "Stock X on Tuesday") can be joined. It works within one language and within one run: a story continued tomorrow gets a new group unless its first article is in that run as well.

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server. Programmatic access uses your own Apify API token; the data sources themselves need no keys.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

