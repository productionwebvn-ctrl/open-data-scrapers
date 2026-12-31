---
layout: default
title: "Company Research Report by Domain: Jobs, Contacts, News, Apps"
description: "One report per company website from open sources only: open jobs and hiring signals, contacts from the site, domain age and mail setup, news of the last 30 days, the company's apps with recent reviews, its Shopify or WooCommerce catalog, and a homepage screenshot. No LinkedIn, no people data."
permalink: /company-research-report/
store_url: https://apify.com/best_celerytop/company-research-report?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=company-research-report
related:
  - title: "Website Contact Finder & Email Extractor: Phones, Socials"
    url: /website-contact-finder/
  - title: "Career Site Jobs Scraper: Visa Sponsorship and H1B Jobs"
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
| **News** | Articles of the last 30 days about this company and not about a namesake, by source, with the publisher's own links and, on request, the article text | Google News RSS and the publishers' pages |
| **Apps** | The company's app in the App Store and Google Play, checked against its website, store ratings, the newest reviews and the worst of them | the two app stores' public feeds |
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

## Is it really this company?

Square, Target, Clay or Front are ordinary words: a search by name brings Times Square, obituaries and front offices. So news and apps are checked before they are counted.

- **Apps** are taken from the store links on the company's homepage. Without links, the stores are searched and an app counts only if its developer gives the company's website, or carries the company's distinctive name.
- **News**: when the name is an ordinary English word (looked up in Wiktionary), the search also uses words from the company's homepage, and every article is checked: published by the company, names its website, or has the name in the headline together with the company's field or a business context. "Times Square" or "ramp up" is dropped. For such names up to 100 search results are read, and the links stay Google News links unless `newsFullText` is on.
- Every article and app carries `match` (`confirmed` = tied to the company's website, `likely` = fits by name and context) and `matchReason`.
- What could not be settled is not lost: up to 10 such articles are in `sections.news.uncertainItems` with the total in `uncertainCount`, apps with a similar name in `sections.apps.similarNames`. They are not in `newsLast30d`, `appsFound`, `appRating`, change tracking or the comparison.

## What changed since the previous report

Switch on **Track changes** (`trackChanges`), schedule the run, and every row also says what is different since the previous report of that company:

| In `changes` | What is reported |
| --- | --- |
| `jobs` | jobs opened, closed and edited, and the balance per department |
| `news` | articles not seen before and published since the previous report |
| `shop` | products added and removed, price changes with percent, sold out, back in stock |
| `apps` | store rating and number of ratings, before and after |
| `contacts`, `technologies` | general email addresses, phones, social profiles, address, and the software the website is built with |
| `registration`, `dns` | registrar, expiry date, nameservers; mail provider, MX, SPF, DMARC, DKIM |
| `notCompared` | sections that could not be compared this time, and why |

`changeType` is `baseline` (first report), `changed`, `unchanged` or `not compared`; `changeSummary` puts it in one line, for example `Jobs: 3 opened, 1 closed (Engineering +2/-1) | Shop: 2 price changes`. The Markdown and HTML reports get a "What changed" chapter.

How it avoids false alarms:

- **A section that failed is not compared**, and its earlier state is kept. A blocked career page never means "all jobs closed".
- **Lists cut by a limit** (`maxJobs`, `maxNews`, `maxProducts`) never report removals, and an unknown item counts as new only if its date is later than the previous report. For complete job and product tracking, set the limits above the size of the lists; the defaults of 50 jobs and 30 products are too low for larger companies.
- A contact, a technology or a domain record that disappears is reported when two reports in a row lack it. The same goes for jobs on Workday, SmartRecruiters, SAP SuccessFactors and Oracle, and whenever more than half of a list (five items or more) vanishes at once.
- If the company name read from the homepage changes, news and apps start afresh, because they are searched by that name.
- A company whose last open job closed may look the same as one whose job board cannot be found. This is reported as `not compared`, not as closed jobs.

Tracking starts no additional runs: it compares the rows the sections return anyway. The history is kept in the key-value store `company-report-changes` in your account. Use one `trackingName` per schedule. Email addresses that look like a person's are not stored in it.

## Comparing and selecting companies

- **Comparison table** (`compareCompanies`): `COMPARISON.html` and `COMPARISON` (JSON) in the key-value store show all companies of the run side by side. A section that failed is marked "not read", never shown as zero.
- **Filters**: keep only companies with at least `filterMinOpenJobs` open jobs, with one of `filterJobKeywords` in a job title, or with a Shopify or WooCommerce shop (`filterHasShop`). A company has to meet all criteria you set. Companies left out are listed with the reason in `SUMMARY`. If a criterion could not be checked because its section failed, the company is kept with `filterResult: "could not check"`. The sections still have to run to check the job filters, so a filter by jobs does not make the run cheaper; the shop filter does, because the homepage alone often settles it.

## How far you can trust each section

Every row has `dataQuality` with one entry per section:

```json
"dataQuality": {
    "jobs": { "status": "partial", "reason": "the job list was cut at 50 (\"Max jobs per company\")", "checkedAt": "2026-12-31T08:00:12.000Z", "source": "Greenhouse (public job board)", "itemsRead": 50 },
    "shop": { "status": "not found", "reason": "the homepage shows neither Shopify nor WooCommerce", "checkedAt": "2026-12-31T08:00:40.000Z", "source": "homepage of example.com", "itemsRead": 0 }
}
```

`ok`: read completely. `partial`: usable, but the list was cut or part of the source did not answer. `not found`: the source was read and has nothing. `failed`: the section could not be read, so an empty value means "unknown", not "none".

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server. Programmatic access uses your own Apify API token; the data sources themselves need no keys.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

