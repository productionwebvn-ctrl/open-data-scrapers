---
layout: default
title: "Dev.to Scraper: DevTo Articles, Authors, Reactions & Comments"
description: "Dev.to (devto) articles scraper. Collect Dev.to posts by tag, author, top or rising feed, or by URL. One row per article: title, tags, reactions, comments count, reading time, author with Twitter, GitHub and website, optional full text, comments and author profile. Official Forem API, no key."
permalink: /devto-articles-scraper/
---

# Dev.to Scraper: DevTo Articles, Authors, Reactions & Comments

Dev.to (devto) articles scraper. Collect Dev.to posts by tag, author, top or rising feed, or by URL. One row per article: title, tags, reactions, comments count, reading time, author with Twitter, GitHub and website, optional full text, comments and author profile. Official Forem API, no key.

<p><a class="btn" href="https://apify.com/best_celerytop/devto-articles-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=devto-articles-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Collect articles from [Dev.to](https://dev.to), the developer community with over a million members, by tag, by author, from the top, rising, fresh or latest feed, or by direct link, and get one clean row per article: title, description, tags, reactions, number of comments, reading time, language, dates, cover image, AI-disclosure label, canonical URL, and the author with their Twitter, GitHub and website. Switch on the extras to add the full article text (Markdown and plain text), the comment thread, and the author's profile.

The Actor uses the official Dev.to (Forem) API. No login, no browser, no proxies, no API key.

## What you can do with it

- **Community and ecosystem research**: who writes about a technology, how often and with what reception, with the public profile links authors list on Dev.to.
- **Content research**: what gets reactions on a tag, how long the top posts are, which tags they combine.
- **Trend monitoring**: schedule a daily run of the rising or top feed for your tags and get only articles published after yesterday.
- **Brand and product monitoring**: every article by your team or your competitors, with reactions and comments over time.
- **AI training and summarisation**: full article text in Markdown, ready for RAG pipelines and assistants.

## Input

| Field | Type | Description |
|---|---|---|
| `tags` | array | Tags, one per line. Each tag is collected separately. |
| `usernames` | array | Authors, one per line. All their articles. |
| `feed` | string | `newest` (default), `top`, `rising`, `fresh` or `latest`. Applies to each tag or author; without a tag or author it is the site-wide feed. |
| `topDays` | integer | For `top`: last N days. Default `7`. |
| `articleUrls` | array | Specific articles as `https://dev.to/username/slug` links or numeric ids. |
| `minReactions` | integer | Skip articles with fewer public reactions. |
| `publishedAfter` | string | Skip articles published before this date (`YYYY-MM-DD`). |
| `includeContent` | boolean | Add `bodyMarkdown` and `bodyText`. Default `false`. |
| `includeComments` | boolean | Add the comment thread. Default `false`. |
| `maxComments` | integer | Cap on comments per article. Default `50`. |
| `includeAuthorProfile` | boolean | Add the author's bio, location, join date and badge count. Default `false`. |
| `maxItems` | integer | Maximum number of articles saved. Default `100`. |

### Example input

Example input:

```json
{
    "tags": ["python", "ai"],
    "feed": "top",
    "topDays": 30,
    "minReactions": 20,
    "includeContent": true,
    "maxItems": 200
}
```

## Example output

```json
{
    "id": 5024286,
    "title": "Long Live Rails",
    "description": "I managed to write this without referring to the common phrase...",
    "url": "https://dev.to/ben/long-live-rails-3p21",
    "canonicalUrl": "https://dev.to/ben/long-live-rails-3p21",
    "slug": "long-live-rails-3p21",
    "publishedAt": "2026-11-12T16:20:11Z",
    "createdAt": "2026-11-12T15:58:02Z",
    "editedAt": "2026-11-12T16:31:40Z",
    "crosspostedAt": null,
    "lastCommentAt": "2026-11-14T09:12:55Z",
    "readingTimeMinutes": 4,
    "language": "en",
    "tags": ["rails", "ruby", "rust", "ai"],
    "reactions": 122,
    "positiveReactions": 122,
    "commentsCount": 17,
    "coverImage": "https://media2.dev.to/dynamic/image/.../cover.png",
    "socialImage": "https://media2.dev.to/dynamic/image/.../social.png",
    "aiDisclosure": "not_disclosed",
    "collectionId": null,
    "author": {
        "username": "ben",
        "name": "Ben Halpern",
        "userId": 1,
        "twitter": "bendhalpern",
        "github": "benhalpern",
        "website": "http://benhalpern.com",
        "profileImage": "https://media2.dev.to/dynamic/image/.../profile.png"
    },
    "authorProfile": { "summary": "A Canadian software developer...", "location": "NY", "joinedAt": "Dec 27, 2015", "badgesCount": 77 },
    "bodyMarkdown": "There has been a lot of talk lately about...",
    "bodyText": "There has been a lot of talk lately about...",
    "comments": [
        { "id": "3l1ab", "parentId": null, "depth": 0, "createdAt": "2026-11-12T16:22:36Z", "body": "I managed to write this without...", "aiDisclosure": "not_disclosed", "author": "ben", "authorName": "Ben Halpern" }
    ],
    "scrapedAt": "2026-11-14T16:00:00.000Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I get all articles of a tag?**
Yes, set `feed` to `newest`, leave `publishedAfter` empty and raise `maxItems`.

**Does it work for other Forem sites?**
This Actor reads dev.to only.

**How do I scrape Dev.to articles by tag?**
Enter the tags, pick a feed such as top or newest, and run. Each article comes with reactions, comments count, reading time, tags and the author's GitHub and Twitter.

**Does Dev.to have a public API?**
Yes, the Forem API. Reading articles needs no key, and the Actor uses it directly.

**Can I export Dev.to posts to CSV?**
Yes. Download the run's dataset as CSV, Excel or JSON, or pull it through the Apify API.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
