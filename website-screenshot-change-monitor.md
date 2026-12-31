---
layout: default
title: "Website Screenshot & Change Monitor: Full Page, Element, Diff"
description: "Screenshots of many URLs in one run: full page or one element by CSS selector; PNG, JPEG, WebP or PDF; desktop, tablet, phone or several devices per run; locale and time zone; cookie banners hidden. Each page is compared with its previous capture: change in percent plus a red diff image."
permalink: /website-screenshot-change-monitor/
store_url: https://apify.com/best_celerytop/website-screenshot-change-monitor?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=website-screenshot-change-monitor
related:
  - title: "Google News Monitor: Brand Alerts, Publisher Links & Text"
    url: /google-news-keyword-monitor/
  - title: "Travel Affiliate Link Checker: Booking, GYG, Viator, Klook IDs"
    url: /travel-affiliate-link-checker/
  - title: "Company Research Report by Domain: Jobs, Contacts, News, Apps"
    url: /company-research-report/
---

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

## Page health (optional)

Turn on **Check page health** (`checkHealth`) and every page also gets a technical check, read from the same tab that takes the screenshot:

| Checked | Reported as a problem when |
| --- | --- |
| HTTP status, redirect target | the page answers with an error, or its domain does not exist (high) |
| SSL certificate, days left | the browser refuses it (high), fewer than 14 days left (medium) |
| `noindex` in the robots meta tag or the `X-Robots-Tag` header | present (high) |
| Texts and links you require (`mustContain`) | missing (high) |
| Links and images on the page | they answer 404, 410 or a server error twice, or the domain does not exist (medium) |
| Canonical | it names another address (medium) |
| Title, meta description, H1 | missing (title medium, the others low) |

New fields in the row:

- `healthStatus`: `ok`, `problems` or `could not check`.
- `healthProblems`: type, severity, message, address, `suggestedFix`, and `status`: `baseline` (first run), `new`, `still there` or `fixed`, with `firstSeenAt` and `fixedAt`. `newProblems` is the number of new ones.
- `healthChanges`: what changed since the previous run in HTTP status, final address, title, description, H1, canonical and noindex, with the old and the new value.
- `health`: all values, the counts and the lists of broken links and images.

`SUMMARY.health` has the totals and the pages with problems or changes, ready for an e-mail or Slack step.

**Must contain** takes one text or link address per line; `*` stands for anything. `booking.com/*aid=1234567` keeps an eye on an affiliate link, `Add to cart` on a button. Put part of the page address in front to limit a line to some pages: `/hanoi-guide => partner_id=ABC123`.

Good to know:

- Links and images are requested once per run, at most two at a time per site, by a checker that names itself `WebsiteChangeMonitor`. By default at most 50 links per page and 50 images the browser had not loaded itself (`maxHealthLinks`, up to 300); the rest is counted as `overLimit`. These requests do not go through the proxy. Links such as log-out, unsubscribe or add-to-cart are left alone.
- 401, 403, 429 and other refusals, 503 and timeouts are "could not check", never "broken". The same goes for the page itself: when it refuses the visit or does not load in time, earlier problems keep their state.
- "Fixed" needs proof: the page was read and the link answered. If five or more links vanish at once, the next run confirms it first.
- With several devices the check runs once per page, with the first device of the list; the other rows do not have the health fields.
- Health is always compared with the previous run, also when the screenshots are compared with the first capture. With **Compare with the previous capture** off, only the current problems are listed.
- It is part of normal runs only, not of the server interface, and does not apply to your own HTML.

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server. Programmatic access uses your own Apify API token; the data sources themselves need no keys.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

