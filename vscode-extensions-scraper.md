---
layout: default
title: "VSCode Extensions Scraper: Marketplace Installs & Ratings"
description: "VSCode extension scraper for the Visual Studio Marketplace. Search VS Code extensions by keyword, publisher, category or tag. One row per extension: installs, downloads, ratings, trending, latest version, platforms, dependencies, repository, publisher, VSIX link. Official gallery API, no key."
permalink: /vscode-extensions-scraper/
---

# VSCode Extensions Scraper: Marketplace Installs & Ratings

VSCode extension scraper for the Visual Studio Marketplace. Search VS Code extensions by keyword, publisher, category or tag. One row per extension: installs, downloads, ratings, trending, latest version, platforms, dependencies, repository, publisher, VSIX link. Official gallery API, no key.

<p><a class="btn" href="https://apify.com/best_celerytop/vscode-extensions-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=vscode-extensions-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

The Actor uses the official Marketplace gallery API, the same one the VS Code extensions view calls. No login, no browser, no proxies, no API key.

## What you can do with it

- **Developer-tool market research**: the most installed extensions in a category, how fast they grow (trending scores), who publishes them.
- **Competitor tracking**: schedule a run for your competitors' publisher names and watch installs, ratings and release dates over time.
- **Due diligence and security**: unverified publishers, extensions that execute code, dependencies and extension packs, last update dates.
- **Partner and vendor research**: publishers in a niche with their verified domains.
- **Catalogues and AI agents**: structured data for recommendation tools and assistants.

## Input

| Field | Type | Description |
|---|---|---|
| `queries` | array | Search terms, one search per line. Empty means browse by the filters. |
| `publisher` | string | Publisher name, for example `ms-python`, `GitHub`. |
| `category` | string | Marketplace category, for example `Themes`, `Linters`, `AI`. |
| `tags` | array | Marketplace tags; all must match. |
| `sortBy` | string | `installs` (default), `relevance`, `rating`, `weightedRating`, `lastUpdated`, `publishedDate`, `title`. |
| `minInstalls` | integer | Skip extensions with fewer installs. |
| `extensionIds` | array | Specific extensions as `publisher.name`. |
| `maxItems` | integer | Maximum number of extensions saved. Default `100`. |

### Example input

Example input:

```json
{
    "category": "AI",
    "sortBy": "installs",
    "minInstalls": 10000,
    "maxItems": 500
}
```

## Example output

```json
{
    "extensionId": "ms-python.python",
    "uuid": "f1f59ae4-9318-4f3c-a9b5-81b2eaa5f8a5",
    "name": "python",
    "displayName": "Python",
    "url": "https://marketplace.visualstudio.com/items?itemName=ms-python.python",
    "shortDescription": "Python language support with extension access points for IntelliSense (Pylance), Debugging (Python Debugger), linting, formatting, refactoring, unit tests, and more.",
    "publisher": "ms-python",
    "publisherDisplayName": "Microsoft",
    "publisherVerified": true,
    "publisherDomain": "https://microsoft.com",
    "publisherDomainVerified": true,
    "categories": ["Programming Languages", "Debuggers", "Data Science", "Machine Learning"],
    "tags": ["debuggers", "django", "linters", "python", "unittest"],
    "installs": 245431510,
    "downloads": 3560479,
    "updateCount": 1240002275,
    "averageRating": 4.21,
    "weightedRating": 4.21,
    "ratingCount": 632,
    "trendingDaily": 0.0008,
    "trendingWeekly": 0.34,
    "trendingMonthly": 1.64,
    "publishedAt": "2016-01-19T15:03:11.337+00:00",
    "releasedAt": "2016-01-19T15:03:11.337+00:00",
    "lastUpdatedAt": "2026-11-06T14:02:26.26+00:00",
    "latestVersion": "2026.11.2026110601",
    "latestVersionDate": "2026-11-06T14:02:26.257Z",
    "targetPlatforms": ["darwin-x64", "linux-x64", "win32-x64", "web"],
    "preRelease": true,
    "vscodeEngine": "^1.95.0",
    "extensionKind": ["workspace", "web"],
    "webExtension": true,
    "executesCode": true,
    "pricing": "Free",
    "dependencies": [],
    "extensionPack": ["ms-python.vscode-pylance", "ms-python.debugpy", "ms-python.vscode-python-envs"],
    "localizedLanguages": [],
    "repository": "https://github.com/Microsoft/vscode-python",
    "homepage": "https://github.com/Microsoft/vscode-python",
    "supportUrl": "https://github.com/Microsoft/vscode-python/issues",
    "qnaUrl": "https://github.com/microsoft/vscode-python/discussions/categories/q-a",
    "iconUrl": "https://ms-python.gallerycdn.vsassets.io/extensions/ms-python/python/2026.11.2026110601/.../Microsoft.VisualStudio.Services.Icons.Default",
    "readmeUrl": "https://ms-python.gallerycdn.vsassets.io/.../Microsoft.VisualStudio.Services.Content.Details",
    "changelogUrl": "https://ms-python.gallerycdn.vsassets.io/.../Microsoft.VisualStudio.Services.Content.Changelog",
    "licenseUrl": "https://ms-python.gallerycdn.vsassets.io/.../Microsoft.VisualStudio.Services.Content.License",
  ...
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I download an extension?**
Yes, `vsixUrl` is the direct VSIX package link for the latest version.

**Why does a search return fewer results than the website?**
The website mixes in several result lists; the Actor returns the gallery's own search results for VS Code only, without Visual Studio or Azure DevOps extensions.

**How do I find the number of installs of a VS Code extension?**
Search by name or pass the `publisher.name` identifier. Every row has `installs`, `downloads`, ratings and trending scores from the Marketplace.

**Does the Visual Studio Marketplace have an API?**
Yes, the gallery API that VS Code itself calls. The Actor uses it without a key, login or browser.

**How do I download a VSIX file of an extension?**
Every row has `vsixUrl`, the direct link to the latest VSIX package.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
