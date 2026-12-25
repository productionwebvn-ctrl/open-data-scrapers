---
layout: default
title: "Company Research Report by Domain: Jobs, Contacts, News, Apps"
description: "One report per company website from open sources only: open jobs and hiring signals, contacts from the site, domain age and mail setup, news of the last 30 days, the company's apps with recent reviews, its Shopify or WooCommerce catalog, and a homepage screenshot. No LinkedIn, no people data."
permalink: /company-research-report/
store_url: https://apify.com/best_celerytop/company-research-report?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=company-research-report
related:
  - title: "Website Contact Finder & Email Extractor: Phones, Socials"
    url: /website-contact-finder/
  - title: "Career Site Jobs Scraper: Workday, Greenhouse, Lever, Ashby"
    url: /company-jobs-tracker/
  - title: "Domain Availability Checker, WHOIS & DNS: Age, Expiry, DKIM"
    url: /domain-whois-dns-lookup/
  - title: "Google News Monitor: Brand Alerts, Publisher Links & Text"
    url: /google-news-keyword-monitor/
  - title: "App Store & Google Play Scraper: Reviews, Charts, Search"
    url: /app-store-google-play-reviews-scraper/
  - title: "Shopify & WooCommerce Products Scraper with Price Tracking"
    url: /shopify-woocommerce-products-scraper/
  - title: "Website Screenshot & Change Monitor: Full Page, Element, Diff"
    url: /website-screenshot-change-monitor/
shot: /assets/img/shots/company-research-report.jpg
shot_caption: "The HTML report the Actor saved for ramp.com on 25 December 2026: at-a-glance numbers, hiring by department and location, contacts, domain, news and apps."
---

Give it company websites and get **one research report per company**, assembled from open sources only:

| Section | What it answers | Source |
| --- | --- | --- |
| **Hiring** | How many jobs are open, in which departments and locations, how many were posted in the last 30 days, remote share, which hiring system they use | the company's own career page (Greenhouse, Lever, Ashby, Workable, Recruitee, SmartRecruiters, Teamtailor, Breezy, Rippling, Workday, SAP SuccessFactors, Oracle Cloud HCM, Personio) |
| **Contacts** | General email and phone, address, social profiles, contact page | the company website |
| **Domain** | Registration date and age, registrar, expiry, mail provider, DMARC/DKIM | public domain records (RDAP/WHOIS, DNS) |
| **News** | Articles of the last 30 days that mention the company, by source, with the publisher's own links and, on request, the article text | Google News RSS and the publishers' pages |
| **Apps** | The company's apps in the App Store and Google Play, store ratings, the newest reviews and the worst of them | the two app stores' public feeds |
| **Shop** | Whether the site is a Shopify or WooCommerce store, how many products, price range, what sells | the shop's public catalog |
| **Homepage** | A screenshot and the page title | the website |

Every row also carries a ready **Markdown report** (`reportMarkdown`) you can paste into a document or feed to an AI, a link to the same report as a **standalone HTML page** (`reportHtmlUrl`, saved in the run's key-value store: open it, print it, attach it), and links to the underlying runs so you can drill into the full data.

## Input

The Actor reads the homepage itself (name, description, platform), then runs our specialised Actors for the selected sections **in your account, in parallel**, waits for them, and boils their rows down to one report:

`company-jobs-tracker` · `website-contact-finder` · `domain-whois-dns-lookup` · `google-news-keyword-monitor` · `app-store-google-play-reviews-scraper` · `shopify-woocommerce-products-scraper` · `website-screenshot-change-monitor`

The shop section runs only when the homepage shows Shopify or WooCommerce (switch **Always check for a shop** on to force it). A section that fails or times out is listed under `errors`; the report is still assembled from the rest.

Example input:

```json
{
    "websites": ["https://www.allbirds.com", "ramp.com", "notion.so"],
    "sections": ["jobs", "contacts", "domain", "news", "apps", "shop", "screenshot"],
    "maxJobs": 50,
    "maxNews": 20,
    "newsFullText": false,
    "maxReviews": 20,
    "maxProducts": 30,
    "country": "us",
    "language": "en"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server. Programmatic access uses your own Apify API token; the data sources themselves need no keys.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

