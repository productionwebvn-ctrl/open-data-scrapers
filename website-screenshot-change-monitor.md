---
layout: default
title: "Website Screenshot & Change Monitor: Full Page, Element, Diff"
description: "Screenshots of many URLs in one run: full page or one element by CSS selector; PNG, JPEG, WebP or PDF; desktop, tablet, phone or several devices per run; locale and time zone; cookie banners hidden. Each page is compared with its previous capture: change in percent plus a red diff image."
permalink: /website-screenshot-change-monitor/
---

# Website Screenshot & Change Monitor: Full Page, Element, Diff

Screenshots of many URLs in one run: full page or one element by CSS selector; PNG, JPEG, WebP or PDF; desktop, tablet, phone or several devices per run; locale and time zone; cookie banners hidden. Each page is compared with its previous capture: change in percent plus a red diff image.

<p><a class="btn" href="https://apify.com/best_celerytop/website-screenshot-change-monitor?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=website-screenshot-change-monitor" rel="noopener">Open in Apify Store (free to run)</a></p>

Screenshots of many web pages in one run — full page or first screen, PNG, JPEG, WebP or PDF, as seen on a desktop, tablet or phone — and a pixel comparison of every page with its previous capture. Schedule it daily and you get, for each page, **how much of it changed** and a **diff image** with the changes marked in red.

## What you can do with it

One row per page in the dataset, the files in the run's key-value store:

| Field | Meaning |
| --- | --- |
| `url`, `finalUrl`, `httpStatus`, `title` | the page, where it landed after redirects, its status and title |
| `status` | `ok` or `failed` (a failed page costs nothing) |
| `screenshotUrl` | the capture (PNG / JPEG / WebP / PDF) |
| `changed`, `changedPercent`, `changedPixels` | result of the comparison with the previous capture; `null` on the first capture |
| `diffUrl` | PNG with the changed pixels in red (only for changed pages) |
| `previousCapturedAt`, `previousScreenshotUrl`, `sizeChanged` | what it was compared with, and whether the page grew or shrank |
| `device`, `viewportWidth`, `viewportHeight`, `deviceScaleFactor`, `fullPage`, `selector`, `format`, `imageWidth`, `imageHeight`, `fileBytes` | how the capture was made (`selector` when one element was captured instead of the page) |
| `truncated` | `true` when the page was taller than 16 384 px and was cut there (Chromium's limit) |
| `notes`, `error` | anything worth knowing: network never went quiet, element not found, first capture, why a page failed |

The key-value store record `SUMMARY` lists the changed pages with links, handy for a webhook or an e-mail step.

## Input

- **Device**: Desktop 1366×768, Desktop HD 1920×1080, Laptop 1280×800, Tablet (iPad, 2×), Phone (iPhone, 3×, mobile user agent and touch), or a custom size with pixel density 1–3. **Several devices per run**: list them in `devices` and every page is captured once per device (desktop + phone in one run); each capture is one event and has its own baseline.
- **Locale and time zone**: `locale` (e.g. `de-DE`) sets the Accept-Language header and the browser locale, so sites that choose a language from them show that version; `timezoneId` (e.g. `Europe/Berlin`) sets the page's clock.
- **Full page** scrolls through the page first so lazy-loaded images render, then captures everything up to 16 384 px. **Unstick fixed headers** shows fixed and sticky elements once at their place instead of repeating them in every screen.
- **Hide cookie banners** hides the common consent pop-ups (OneTrust, Cookiebot, Quantcast, Usercentrics, Didomi, Sourcepoint, CookieYes, Iubenda, Osano, Termly, Borlabs and generic cookie bars) and unlocks page scrolling. Nothing is clicked and no consent is given on your behalf.
- **Capture when**: `Network quiet` waits (at most 15 s more) until the page stops loading data; `Page loaded` is faster. Add **Wait for element** for pages that render the important part late, and an **Extra delay** for animations.
- **Dark mode** asks the page for its dark colour scheme.
- **PDF** is an A4 document with the page background kept, rendered with screen styles.
- **Proxy** is off by default — most sites serve the page without one. Switch Apify Proxy on and pick a country to see a page as visitors from that country see it, or when a site refuses datacenter visitors.
- **Time limit per page**: a page that is not captured in time is reported as failed and the run moves on; one broken site never stalls the run. **Pages at a time** is automatic (one per 1 GB of run memory, at most 8); give the run more memory for big batches.

Example input:

```json
{
    "startUrls": ["https://example.com/pricing", "https://competitor.example/pricing"],
    "device": "desktop",
    "fullPage": true,
    "format": "png",
    "hideSelectors": [".chat-widget", "#newsletter-popup"],
    "compareWithPrevious": true,
    "changeThresholdPercent": 0.5
}
```


## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.


---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
