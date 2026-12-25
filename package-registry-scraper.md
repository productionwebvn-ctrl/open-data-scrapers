---
layout: default
title: "npm & PyPI Scraper: Package Downloads, Stats & Dependencies"
description: "npm and PyPI package scraper. Look up npm or PyPI packages by name or search npm by keyword. One row per package: latest version, license, weekly and monthly download stats, dependencies, maintainers with emails, repository, deprecation, size, types, release dates. Official registry APIs, no key."
permalink: /package-registry-scraper/
---

# npm & PyPI Scraper: Package Downloads, Stats & Dependencies

npm and PyPI package scraper. Look up npm or PyPI packages by name or search npm by keyword. One row per package: latest version, license, weekly and monthly download stats, dependencies, maintainers with emails, repository, deprecation, size, types, release dates. Official registry APIs, no key.

<p><a class="btn" href="https://apify.com/best_celerytop/package-registry-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=package-registry-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Look up packages on [npm](https://www.npmjs.com) (JavaScript, 3M+ packages) and [PyPI](https://pypi.org) (Python, 600K+ projects) by name, or search npm by keyword, and get one clean row per package: latest version, number of versions, license, homepage and repository, weekly and monthly downloads, dependencies with version ranges, maintainers with public emails, author, deprecation notice, unpacked size, TypeScript types, Python version requirement, release dates and quality scores.

The Actor uses the official registry APIs and download statistics. No login, no browser, no proxies, no API key.

## What you can do with it

- **Dependency audits and compliance**: licenses, deprecated packages, maintainer counts and last publish dates for every package your projects use.
- **Technology research**: all npm packages for a topic ranked by downloads, quality or maintenance; who maintains them and how fast they move.
- **Community and ecosystem research**: package popularity, maintainer activity and technology adoption across a niche, with the public maintainer details npm shows on every package page.
- **Monitoring**: schedule a run for a list of packages to track versions and download trends over time.
- **Security review**: unusual publishers, packages with no repository, abandoned packages still pulling downloads.

## Input

| Field | Type | Description |
|---|---|---|
| `ecosystem` | string | `npm` (default) or `pypi`. |
| `packages` | array | Package names to look up, one per line. Works for both registries. |
| `queries` | array | npm only: keyword searches, one per line. PyPI has no search API. |
| `sortBy` | string | npm search ranking: `relevance` (default), `popularity`, `quality`, `maintenance`. |
| `minWeeklyDownloads` | integer | Skip packages with fewer downloads in the last week. |
| `includeDependencies` | boolean | Add full dependency lists. Default `true`. |
| `includeMaintainers` | boolean | npm: add maintainer names and emails. Default `true`. |
| `includeReadme` | boolean | Add the README text. Default `false`. |
| `maxItems` | integer | Maximum number of packages saved. Default `100`. |

### Example input

Example input:

```json
{
    "ecosystem": "npm",
    "queries": ["http client"],
    "sortBy": "popularity",
    "minWeeklyDownloads": 10000,
    "maxItems": 200
}
```

## Example output

```json
{
    "ecosystem": "npm",
    "name": "axios",
    "url": "https://www.npmjs.com/package/axios",
    "description": "Promise based HTTP client for the browser and node.js",
    "latestVersion": "1.21.1",
    "versionsCount": 148,
    "license": "MIT",
    "homepage": "https://axios-http.com",
    "repository": "https://github.com/axios/axios",
    "bugsUrl": "https://github.com/axios/axios/issues",
    "keywords": ["xhr", "http", "ajax", "promise", "node", "browser", "fetch", "rest", "api"],
    "author": { "name": "Matt Zabriskie", "email": null },
    "publisher": { "name": "GitHub Actions", "email": "npm-oidc-no-reply@github.com" },
    "maintainers": [{ "name": "jasonsaayman", "email": "jasonsaayman@gmail.com" }],
    "maintainersCount": 1,
    "createdAt": "2014-08-29T23:08:36.810Z",
    "lastPublishedAt": "2026-11-09T16:17:55.824Z",
    "weeklyDownloads": 142159537,
    "monthlyDownloads": 598213002,
    "dependentsCount": 143000,
    "scoreFinal": 0.93,
    "scoreQuality": 0.96,
    "scorePopularity": 0.98,
    "scoreMaintenance": 0.85,
    "dependenciesCount": 4,
    "peerDependenciesCount": 0,
    "devDependenciesCount": 55,
    "dependencies": ["form-data@^4.0.6", "proxy-from-env@^2.1.0", "follow-redirects@^1.16.2", "https-proxy-agent@^7.0.6"],
    "peerDependencies": [],
    "hasTypes": true,
    "deprecated": null,
    "engines": null,
    "unpackedSizeBytes": 2347152,
    "fileCount": 85,
    "tarballUrl": "https://registry.npmjs.org/axios/-/axios-1.21.1.tgz",
    "scrapedAt": "2026-11-14T09:00:00.000Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I search PyPI by keyword?**
Not through this Actor: PyPI retired its search API. Give package names instead, for example from a `requirements.txt`.

**Do the dependencies include transitive ones?**
No, only the direct runtime and peer dependencies of the latest version.

**How do I get npm download statistics for many packages at once?**
List the package names and run. Weekly and monthly downloads come from npm's official download API, up to 128 packages per request.

**How can I find the maintainers of an npm package?**
Each npm row lists the maintainers with the public emails shown on npmjs.com, plus the publisher of the latest version.

**Can I get PyPI download statistics?**
Yes. Choose the PyPI registry and list the packages; daily, weekly and monthly downloads come from pypistats.org.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
