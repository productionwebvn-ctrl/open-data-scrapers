---
layout: default
title: "Firefox Addons Scraper: Extension Users, Ratings, Permissions"
description: "Firefox addons and extensions scraper for addons.mozilla.org (AMO). Search by keyword, category, tag, author or type. One row per add-on: daily users, weekly downloads, ratings, Recommended badge, latest version, permissions, license, XPI link, authors, optional reviews. Official AMO API, no key."
permalink: /firefox-addons-scraper/
---

# Firefox Addons Scraper: Extension Users, Ratings, Permissions

Firefox addons and extensions scraper for addons.mozilla.org (AMO). Search by keyword, category, tag, author or type. One row per add-on: daily users, weekly downloads, ratings, Recommended badge, latest version, permissions, license, XPI link, authors, optional reviews. Official AMO API, no key.

<p><a class="btn" href="https://apify.com/best_celerytop/firefox-addons-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=firefox-addons-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Search [addons.mozilla.org](https://addons.mozilla.org) (AMO), the official catalogue of 100,000+ Firefox extensions and themes, by keyword, category, tag, author or type, or look up specific add-ons by link, and get one clean row per add-on: average daily users, weekly downloads, average and Bayesian rating, number of ratings and written reviews, Mozilla's Recommended badge, creation and update dates, latest version with its date, size, download link and hash, requested permissions, host and optional permissions, minimum Firefox version, Android compatibility, license, homepage, support links, payment and privacy-policy flags, authors with usernames and profile links. Switch on reviews to add the newest user reviews with score, text and developer reply.

The Actor uses the official AMO API. No login, no browser, no proxies, no API key.

## What you can do with it

- **Market research for browser extensions**: the biggest add-ons in a category, how fast they grow, which are Recommended.
- **Competitor tracking**: schedule a run for your competitors' slugs and watch users, downloads, ratings and releases over time.
- **Security and compliance review**: permissions of every add-on in a niche, unreviewed or experimental ones, add-ons that require payment.
- **Ecosystem research**: who builds in a niche, with the AMO profiles, homepages and support links the authors publish.
- **Review mining**: what users praise and complain about, with version numbers.

## Input

| Field | Type | Description |
|---|---|---|
| `queries` | array | Search terms, one search per line. Empty means browse by the filters. |
| `type` | string | `extension` (default), `statictheme`, `dictionary`, `language` or `all`. |
| `category` | string | Extension category slug, for example `privacy-security`, `web-development`. |
| `tags` | array | AMO tags, for example `privacy`, `youtube`. |
| `author` | string | Author username, id or profile URL. |
| `promotedOnly` | boolean | Only add-ons with the Recommended badge. |
| `sortBy` | string | `users` (default), `downloads`, `rating`, `hotness`, `created`, `updated`, `name`, `relevance`. |
| `minUsers` | integer | Skip add-ons with fewer average daily users. |
| `addonUrls` | array | Specific add-ons as AMO links, slugs, ids or GUIDs. |
| `includeReviews` | boolean | Add the newest reviews. Default `false`. |
| `maxReviews` | integer | Cap on reviews per add-on. Default `20`. |
| `maxItems` | integer | Maximum number of add-ons saved. Default `100`. |

### Example input

Example input:

```json
{
    "category": "privacy-security",
    "sortBy": "users",
    "minUsers": 10000,
    "maxItems": 500
}
```

## Example output

```json
{
    "id": 607454,
    "guid": "uBlock0@raymondhill.net",
    "slug": "ublock-origin",
    "name": "uBlock Origin",
    "summary": "Finally, an efficient wide-spectrum content blocker. Easy on CPU and memory.",
    "description": "uBlock Origin is not an \"ad blocker\", it's a wide-spectrum content blocker...",
    "type": "extension",
    "url": "https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/",
    "authors": [{ "id": 11423598, "name": "Raymond Hill", "username": "gorhill", "url": "https://addons.mozilla.org/en-US/firefox/user/11423598/" }],
    "categories": ["privacy-security"],
    "tags": ["ad blocker", "anti malware", "anti tracker", "content blocker", "privacy", "security"],
    "averageDailyUsers": 11713686,
    "weeklyDownloads": 236802,
    "ratingAverage": 4.8023,
    "ratingBayesian": 4.80199,
    "ratingCount": 22306,
    "reviewCount": 5906,
    "promoted": ["recommended"],
    "isRecommended": true,
    "createdAt": "2015-04-25T07:26:22Z",
    "lastUpdatedAt": "2026-11-13T23:26:13Z",
    "status": "public",
    "isExperimental": false,
    "isDisabled": false,
    "requiresPayment": false,
    "hasEula": false,
    "hasPrivacyPolicy": true,
    "homepage": "https://github.com/gorhill/uBlock#ublock-origin",
    "supportUrl": "https://old.reddit.com/r/uBlockOrigin/",
    "supportEmail": null,
    "contributionsUrl": null,
    "iconUrl": "https://addons.mozilla.org/user-media/addon_icons/607/607454-64.png",
    "previewsCount": 6,
    "license": { "name": "GNU General Public License v3.0 only", "slug": "GPL-3.0-only", "url": "https://spdx.org/licenses/GPL-3.0-only.html", "isCustom": false },
    "latestVersion": "1.76.2",
    "latestVersionDate": "2026-11-13T23:00:31Z",
    "releaseNotes": null,
    "fileSizeBytes": 6321639,
    "fileUrl": "https://addons.mozilla.org/firefox/downloads/file/5250345/ublock_origin-1.76.2.xpi",
    "fileHash": "sha256:36320e47...",
    "permissions": ["alarms", "dns", "menus", "privacy", "storage", "tabs", "webNavigation", "webRequest", "webRequestBlocking", "<all_urls>"],
    "hostPermissions": [],
    "optionalPermissions": [],
    "firefoxMinVersion": "115.0",
    "firefoxMaxVersion": "*",
    "androidCompatible": true,
    "developerComments": null,
    "reviews": [
  ...
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I download an add-on?**
Yes, `fileUrl` is the direct XPI link of the latest version, with its SHA-256 hash in `fileHash`.

**Can I get every add-on of a category?**
Yes, pick the category, leave `queries` empty and raise `maxItems`.

**How many users does a Firefox extension have?**
Search for it or paste its AMO link. The row shows `averageDailyUsers`, the same number Mozilla displays on the add-on page, plus weekly downloads and ratings.

**How do I download the XPI file of a Firefox add-on?**
Every row has `fileUrl`, the direct link to the latest XPI, with its size and SHA-256 hash.

**Does addons.mozilla.org have an API?**
Yes, Mozilla runs a public AMO API. The Actor uses it, so no key, login or browser is needed.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
