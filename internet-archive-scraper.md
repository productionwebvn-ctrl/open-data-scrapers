---
layout: default
title: "Internet Archive & Wayback Machine Scraper: Books, Snapshots"
description: "Internet Archive and Wayback Machine scraper. Search archive.org for books, films, music, software and images with metadata and direct download links, or list Wayback Machine snapshots of any URL or domain through the CDX API with date filters. Public APIs, no login, no browser, no proxies."
permalink: /internet-archive-scraper/
---

# Internet Archive & Wayback Machine Scraper: Books, Snapshots

Internet Archive and Wayback Machine scraper. Search archive.org for books, films, music, software and images with metadata and direct download links, or list Wayback Machine snapshots of any URL or domain through the CDX API with date filters. Public APIs, no login, no browser, no proxies.

<p><a class="btn" href="https://apify.com/best_celerytop/internet-archive-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=internet-archive-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Two tools in one Actor, both reading the Internet Archive's own public APIs:

- **Library search** on [archive.org](https://archive.org): millions of free books, magazines, films, music recordings, software titles and images, returned as clean structured data with title, creators, year, subjects, description, license, download counts, and the full list of files with direct download links, formats and sizes.
- **Wayback Machine snapshots** on [web.archive.org](https://web.archive.org): every capture the Wayback Machine holds for a web page, a URL prefix, a host or a whole domain, with timestamps, HTTP status, content type, size and a content hash, read from the CDX index API. Filter by date range, keep only successful captures, or collapse the list to one row per archived URL to get every page of a site the archive ever saw.

No login, no browser, no proxies, no API key.

## What you can do with it

- **Build datasets** of public-domain books, old films, radio shows or concert recordings for research, machine learning or digital humanities.
- **Find files to download** in the format you need: every item comes with direct links to its PDF, EPUB, MP3, MP4, FLAC, ZIP and other files.
- **Monitor a collection** such as `prelinger`, `librivoxaudio` or `opensource_movies` and get the newest additions on a schedule.
- **See how a page changed over time**: list its Wayback Machine snapshots, spot the captures where the content hash changed, and open each one.
- **Recover a lost site**: list every archived URL of a domain, then fetch the snapshots you need.
- **Check what a page said on a date** for SEO history, competitor research, legal evidence or link reclamation.
- **Feed an app, an agent or a workflow**: the Actor runs in n8n through the official Apify node, and in Make, Zapier, LangChain or any tool that calls the Apify API.

## Input

### Internet Archive library

| Field | Type | Description |
|---|---|---|
| `queries` | array | Search terms, one search per line. Plain words search titles, descriptions and subjects. Lucene syntax works too: `subject:chess AND language:English`, `creator:"Orson Welles"`, `title:(jazz OR blues)`. |
| `mediaType` | string | `texts`, `movies`, `audio`, `software`, `image`, `data`, `etree` (live music), `web`, or empty for any. |
| `collection` | string | Only items from one archive.org collection, for example `prelinger`. Works alone, without queries. |
| `yearFrom`, `yearTo` | integer | Publication year range. |
| `sortBy` | string | `relevance` (default), `mostDownloaded`, `newestAdded`, `oldestAdded`, `newestPublished`, `oldestPublished`, `titleAZ`, `topRated`. |
| `identifiers` | array | Fetch specific items by identifier, the last part of an `archive.org/details/...` URL. |
| `includeFiles` | boolean | Add files with download links and the full metadata. Default `true`. |
| `fileFormats` | array | Keep only files of these formats or extensions, for example `pdf`, `epub`, `mp3`, `mp4`. Empty keeps all files. |
| `maxFilesPerItem` | integer | Cap on files listed per item. Default `50`. |

### Wayback Machine

| Field | Type | Description |
|---|---|---|
| `waybackUrls` | array | Pages or sites to list snapshots for: `https://example.com/pricing`, `example.com`, `example.com/blog/`. The scheme does not matter. |
| `waybackMatchType` | string | `exact` (default): that one URL. `prefix`: every archived URL starting with it. `host`: every archived URL on the host. `domain`: the host and all its subdomains. |
| `waybackFrom`, `waybackTo` | string | Date range of the captures: `2020`, `2020-06` or `2020-06-15`. |
| `waybackCollapse` | string | `none` (default): every capture. `digest`: only captures whose content changed. `url`: one row per archived URL, the way to list all pages of a site. `hour`, `day`, `month`, `year`: one capture per period. |
| `waybackOnlyOk` | boolean | Keep only HTTP 200 captures, dropping redirects and errors. Default `false`. |
| `waybackMimeType` | string | Keep only one content type, for example `text/html` or `application/pdf`. |

### Limits

| Field | Type | Description |
|---|---|---|
| `maxItems` | integer | Maximum number of rows saved in the run, library items and snapshots together. Default `100`. |

### Example: books as PDF and EPUB



### Example: history of one page



### Example: every archived page of a site

Example input:

```json
{
    "queries": ["chess openings"],
    "mediaType": "texts",
    "yearFrom": 1900,
    "sortBy": "mostDownloaded",
    "fileFormats": ["pdf", "epub"],
    "maxItems": 100
}
```

## Example output

```json
{
    "type": "archiveItem",
    "identifier": "kupdf.net_modern-chess-openings-15th-edition",
    "url": "https://archive.org/details/kupdf.net_modern-chess-openings-15th-edition",
    "title": "Modern Chess Openings 15th edition",
    "creators": [],
    "date": null,
    "year": null,
    "mediaType": "texts",
    "collections": ["folkscanomy_chess", "folkscanomy"],
    "subjects": ["chess", "chess-openings", "modern-chess-openings"],
    "description": "Essential to understanding chess openings!",
    "language": null,
    "publisher": null,
    "licenseUrl": null,
    "rights": null,
    "downloads": 145756,
    "rating": null,
    "reviewsCount": null,
    "itemSizeBytes": 666005376,
    "filesCount": 19,
    "addedAt": "2021-01-15T01:51:39.000Z",
    "thumbnailUrl": "https://archive.org/services/img/kupdf.net_modern-chess-openings-15th-edition",
    "downloadPageUrl": "https://archive.org/download/kupdf.net_modern-chess-openings-15th-edition",
    "files": [
        {
            "name": "kupdf.net_modern-chess-openings-15th-edition.epub",
            "format": "EPUB",
            "source": "derivative",
            "sizeBytes": 1026235,
            "durationSeconds": null,
            "width": null,
            "height": null,
            "md5": "65c50caf91c64be8c67d454e4ea40c42",
            "url": "https://archive.org/download/kupdf.net_modern-chess-openings-15th-edition/kupdf.net_modern-chess-openings-15th-edition.epub"
        }
    ],
    "scrapedAt": "2026-11-12T06:10:00.000Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I get Wayback Machine snapshots of a website?**
Yes. Put the page or site into `waybackUrls`. Use `waybackMatchType: "domain"` with `waybackCollapse: "url"` to list every archived page of a site, or leave the defaults to get the full capture history of one URL.

**Does it download the archived pages themselves?**
It returns the list of captures with a direct `rawSnapshotUrl` for each. Fetch those URLs with any download tool or a crawler.

**How do I find when a page changed?**
Set `waybackCollapse: "digest"` to keep only captures whose content hash changed, and look at `changedSinceLast`.

**Why are some items missing `creators` or `year`?**
Uploaders fill these in by hand and many leave them empty. The Actor returns exactly what the archive has.

**How do I download many files from archive.org at once?**
Run a search with `fileFormats` set to what you need. Every item lists its files with direct `url` links that any download tool can fetch.

**Does archive.org have a search API?**
Yes, the Internet Archive's scrape API, and the Wayback Machine has the CDX API. The Actor uses both, with no key or login.

**How do I list all items in an archive.org collection?**
Set `collection` to the collection name and leave `queries` empty.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
