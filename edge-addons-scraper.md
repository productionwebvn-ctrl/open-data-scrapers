---
layout: default
title: "Microsoft Edge Addons Scraper: Extension Installs & Ratings"
description: "Edge addons and extensions scraper. Search the Microsoft Edge Add-ons store by keyword, category or type, or look up extensions by link. One row per add-on: active installs, rating, developer, version, update date, manifest permissions, languages, privacy disclosures, Featured badge. No key."
permalink: /edge-addons-scraper/
---

# Microsoft Edge Addons Scraper: Extension Installs & Ratings

Edge addons and extensions scraper. Search the Microsoft Edge Add-ons store by keyword, category or type, or look up extensions by link. One row per add-on: active installs, rating, developer, version, update date, manifest permissions, languages, privacy disclosures, Featured badge. No key.

<p><a class="btn" href="https://apify.com/best_celerytop/edge-addons-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=edge-addons-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Search the [Microsoft Edge Add-ons store](https://microsoftedge.microsoft.com/addons) by keyword, category or type, or look up specific extensions by link, and get one clean row per add-on: active installs, average rating and number of ratings, developer and publisher website, Featured badge, version and last update date, manifest version and the permissions the extension asks for (including host and optional permissions), supported languages, privacy disclosures and data-usage declarations, category, logo and store link. Themes are covered too.

The Actor uses the store's own JSON endpoints, the same ones the website calls. No login, no browser, no proxies, no API key.

## What you can do with it

- **Browser extension market research**: who leads a category on Edge, how big the Edge audience of an extension is next to Chrome and Firefox.
- **Competitor tracking**: schedule a run for your competitors' ids and watch installs, ratings and releases over time.
- **Security and compliance review**: permissions and data-usage declarations of every add-on in a niche, Manifest V2 holdouts.
- **Ecosystem research**: who builds in a niche, with the websites the developers publish.
- **Catalogues and AI agents**: structured data for recommendation tools and assistants.

## Input

| Field | Type | Description |
|---|---|---|
| `queries` | array | Search terms, one search per line. Empty means browse the chosen category or type. |
| `addonType` | string | `all` (default), `extensions` or `themes`. |
| `category` | string | `Productivity`, `Accessibility`, `Entertainment`, `Photos`, `Developer-Tools`, `Search-Tools`, `Shopping`, `Social`, `Communication`, `News-And-Weather`, `Sports`, `Blogging`, or `Edge-Extensions` for any. |
| `sortBy` | string | `relevance` (default) or `rating`. |
| `featuredOnly` | boolean | Only add-ons with the Featured badge. |
| `minRating` | integer | Only add-ons rated at least this many stars. |
| `minInstalls` | integer | Skip add-ons with fewer active installs. |
| `includeDetails` | boolean | Load each add-on's page for installs, version, permissions and more. Default `true`. |
| `addonUrls` | array | Specific add-ons as store links or 32-letter ids. |
| `locale`, `market` | string | Store language and market, default `en-US` and `US`. |
| `maxItems` | integer | Maximum number of add-ons saved. Default `100`. |

### Example input

Example input:

```json
{
    "queries": ["password manager", "vpn"],
    "addonType": "extensions",
    "minInstalls": 10000,
    "maxItems": 200
}
```

## Example output

```json
{
    "crxId": "odfafepnkmbhccpbejgmiehpchacaeak",
    "storeProductId": "0RDCKGJ5KTD8",
    "name": "uBlock Origin",
    "shortDescription": "Finally, an efficient blocker. Easy on CPU and memory.",
    "url": "https://microsoftedge.microsoft.com/addons/detail/odfafepnkmbhccpbejgmiehpchacaeak",
    "addonType": "Extensions",
    "category": "Productivity",
    "developer": "Raymond Hill (gorhill)",
    "publisherId": "86404170",
    "publisherWebsite": "https://github.com/gorhill/uBlock",
    "privacyUrl": "https://github.com/gorhill/uBlock/wiki/Privacy-policy",
    "activeInstalls": 14678215,
    "averageRating": 4.5,
    "ratingCount": 2683,
    "isFeatured": false,
    "isMatureRated": false,
    "logoUrl": "https://store-images.s-microsoft.com/image/apps.13212....",
    "description": "Finally, an efficient blocker. Easy on CPU and memory. IMPORTANT: uBlock Origin is completely unrelated to the site \"ublock.org\"...",
    "version": "1.76.2",
    "lastUpdatedAt": "2026-11-13T23:31:45.765Z",
    "manifestVersion": 2,
    "permissions": ["alarms", "dns", "menus", "privacy", "storage", "tabs", "unlimitedStorage", "webNavigation", "webRequest", "webRequestBlocking", "<all_urls>"],
    "hostPermissions": [],
    "optionalPermissions": [],
    "minimumChromeVersion": null,
    "languages": ["ar-SA", "de-DE", "en-US", "en-GB", "es-ES", "fr-FR", "ja-JP", "ru-RU", "zh-CN"],
    "languagesCount": 56,
    "privacyPolicyRequired": false,
    "privacyDisclosures": ["NoSellingOrTransferringUserData", "NoUnrelatedPurposeUsage", "NoCreditworthinessOrLendingUsage"],
    "dataUsage": [],
    "screenshotsCount": 0,
    "videosCount": 0,
    "searchKeywords": [],
    "scrapedAt": "2026-11-15T10:00:00.000Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I get a theme's details?**
Yes, themes come with installs, rating, developer and update date; their permissions lists are empty.

**Can I read descriptions in another language?**
Set `locale`, for example `de-DE` or `ja-JP`; the store returns localized names and descriptions where the developer provided them.

**How many users does a Microsoft Edge extension have?**
Search for it or paste the store link. The row shows `activeInstalls`, rating and number of ratings.

**Does the Microsoft Edge Add-ons store have an API?**
Microsoft documents none, but the store website loads its data from JSON endpoints, and the Actor reads those.

**How do I check which permissions Edge extensions ask for?**
Every row lists `permissions`, `hostPermissions` and `optionalPermissions` from the extension manifest, plus its privacy disclosures.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
