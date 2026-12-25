---
layout: default
title: "Remote Jobs Aggregator: RemoteOK, WeWorkRemotely, Himalayas"
description: "Remote jobs aggregator: fresh remote jobs from RemoteOK, We Work Remotely, Himalayas, Remotive, Jobicy, Arbeitnow and Working Nomads in one clean format. Keyword, country and date filters, cross-board duplicate removal, salaries, an only-new mode for job alerts. Export JSON, CSV or Excel."
permalink: /remote-jobs-aggregator/
---

# Remote Jobs Aggregator: RemoteOK, WeWorkRemotely, Himalayas

Remote jobs aggregator: fresh remote jobs from RemoteOK, We Work Remotely, Himalayas, Remotive, Jobicy, Arbeitnow and Working Nomads in one clean format. Keyword, country and date filters, cross-board duplicate removal, salaries, an only-new mode for job alerts. Export JSON, CSV or Excel.

<p><a class="btn" href="https://apify.com/best_celerytop/remote-jobs-aggregator?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=remote-jobs-aggregator" rel="noopener">Open in Apify Store (free to run)</a></p>

Get fresh remote job postings from seven job boards and the Hacker News hiring thread in one run, in one consistent format. The Actor reads each board's own public job feed, merges the results, removes vacancies that appear on several boards, and can return only the jobs that are new since your last run.

No login, no browser, no proxies, no API keys.

## What you can do with it

- **Job alerts** – schedule a daily run with "Only new jobs" switched on and send the results to Slack, email or a sheet.
- **Job board or newsletter content** – collect remote vacancies by keyword and region. Read the "Source terms" section below first.
- **Hiring and market research** – see which companies hire remotely, for which roles and at what salaries.
- **Lead generation for recruiters and B2B sales** – find companies that are actively hiring.

## Input

| Field | Type | Description |
|---|---|---|
| `sources` | array | Boards to read. All eight by default. |
| `keywords` | array | Keep a job when any keyword appears in its title, company, category or tags. Empty means no keyword filter. |
| `searchInDescription` | boolean | Also look for keywords in the job description on every board. Boards without tags in their feed (We Work Remotely) are always searched by description. |
| `excludeKeywords` | array | Drop a job when any of these appears in its title. |
| `locations` | array | Countries or regions the job must be open to, e.g. `USA`, `Germany`, `Europe`, `LATAM`. Spellings such as US / USA / United States are understood, and a job open to Europe matches `Germany`. Jobs open worldwide or with no stated location are always kept. |
| `remoteOnly` | boolean | Drop on-site jobs. Only Arbeitnow lists on-site jobs. Default `true`. |
| `postedWithinDays` | integer | Keep jobs posted in the last N days. |
| `maxItems` | integer | Maximum number of jobs saved. Default `200`. |
| `dedupe` | boolean | Save a vacancy once when several boards list it (same company and title). Default `true`. |
| `onlyNew` | boolean | Skip jobs already returned by your earlier runs. Default `false`. |
| `descriptionFormat` | string | `text` (default), `html` or `none`. |

### Example input

Example input:

```json
{
    "keywords": ["python", "data engineer"],
    "excludeKeywords": ["intern"],
    "locations": ["europe", "germany"],
    "postedWithinDays": 7,
    "maxItems": 100,
    "onlyNew": true
}
```

## Example output

```json
{
    "id": "remoteok:1137703",
    "source": "remoteok",
    "sourceName": "Remote OK",
    "title": "Account Executive Enterprise",
    "company": "Harvey",
    "companyLogo": null,
    "location": null,
    "remote": true,
    "eligibleRegions": ["Worldwide"],
    "jobTypes": [],
    "category": null,
    "seniority": null,
    "tags": ["saas", "sales", "legal"],
    "salaryMin": 380000,
    "salaryMax": 420000,
    "salaryCurrency": "USD",
    "salaryPeriod": "year",
    "salaryText": null,
    "postedAt": "2026-11-08T00:00:03.000Z",
    "url": "https://remoteOK.com/remote-jobs/remote-account-executive-enterprise-harvey-1137703",
    "applyUrl": "https://remoteOK.com/remote-jobs/remote-account-executive-enterprise-harvey-1137703",
    "description": "Why Harvey\nAt Harvey, we’re transforming how legal and professional services operate...",
    "attribution": "Source: Remote OK (https://remoteok.com)",
    "scrapedAt": "2026-11-09T04:45:45.270Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Why is a board I know missing?**
Only boards with an openly documented public feed and clear usage terms are included. Boards that block automated access are not.

**Which countries can I filter by?**
Any country or region a board names. Put `USA`, `United Kingdom`, `Germany`, `Europe`, `LATAM`, `Canada` or `Asia` into `locations`; the Actor maps the boards' different spellings to the same places and treats a job open to a region as open to the countries in it.

**Works with n8n, Make and AI agents?**
Yes. The official Apify node for n8n runs this Actor and returns the jobs inside a workflow, Make and Zapier use the Apify integration, and AI agents call it as a tool through the Apify MCP server.

**Can I run it on a schedule?**
Yes. Use Apify Schedules, switch on `onlyNew`, and connect the dataset to your tool through an integration or webhook.

**How do I get remote job listings as structured data?**
Run the Actor with your keywords. Jobs from Remote OK, We Work Remotely, Himalayas, Remotive, Jobicy, Arbeitnow and Working Nomads arrive in one format with company, location, salary, tags and apply link, exportable to JSON, CSV or Excel.

**Does Remote OK have an API?**
Yes, Remote OK publishes a public job feed, and so do the other six boards (We Work Remotely as RSS, Himalayas as a JSON API). The Actor reads those feeds and keeps the attribution each board asks for.

**How do I set up remote job alerts?**
Schedule the Actor daily on Apify, switch on `onlyNew`, and connect the dataset to Slack, email or a sheet through an integration or webhook.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
