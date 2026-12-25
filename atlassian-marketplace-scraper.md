---
layout: default
title: "Atlassian Marketplace Scraper: Jira & Confluence Apps"
description: "Search the Atlassian Marketplace, 8,900+ apps and plugins for Jira, Confluence, Bitbucket and Compass, by keyword, product, hosting, price or category. One row per app: installs, downloads, rating, reviews, pricing tiers, vendor, Cloud Fortified, versions, links. Official REST API, no key."
permalink: /atlassian-marketplace-scraper/
---

# Atlassian Marketplace Scraper: Jira & Confluence Apps

Search the Atlassian Marketplace, 8,900+ apps and plugins for Jira, Confluence, Bitbucket and Compass, by keyword, product, hosting, price or category. One row per app: installs, downloads, rating, reviews, pricing tiers, vendor, Cloud Fortified, versions, links. Official REST API, no key.

<p><a class="btn" href="https://apify.com/best_celerytop/atlassian-marketplace-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=atlassian-marketplace-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

The Actor uses the official Marketplace REST API, the same one the website calls. No login, no browser, no proxies, no API key.

## What you can do with it

- **Competitive research for app vendors**: installs, ratings and prices of every app in your category, who is trending, who just launched.
- **Buying decisions and procurement**: compare apps by installs, rating, Cloud Fortified status, data handling and hosting before you install.
- **Partner and vendor lists**: Marketplace vendors in a niche with their Top Vendor status and links.
- **Monitoring**: schedule a run for your own and competitors' apps and watch installs, ratings, releases and prices over time.

## Input

| Field | Type | Description |
|---|---|---|
| `queries` | array | Search terms, one search per line. Empty means browse by the filters. |
| `applications` | array | `jira`, `jira-software`, `confluence`, `bitbucket`, `compass`, `bamboo`, `crowd`, `rovo`. Default `["jira"]`; empty means any. |
| `hostings` | array | `cloud`, `datacenter`, `server`. Default `["cloud"]`. Pricing is read for the first one listed. |
| `cost` | string | `any` (default), `free` or `paid`. |
| `filter` | string | `default`, `popular`, `trending`, `new`, `highest-rated`, `top-vendor`. |
| `categories` | array | Category names as on the site, for example `Time tracking`, `Reports`, `Testing & QA`. |
| `cloudFortifiedOnly` | boolean | Only Cloud Fortified apps. |
| `minInstalls`, `minRating` | number | Skip apps below these thresholds. |
| `includeDetails` | boolean | Programs, flags, links, release summary and description. Default `true`. |
| `includePricing` | boolean | Live price list with tiers. Default `true`. |
| `includeReviews`, `maxReviewsPerApp` | boolean, integer | Recent reviews in each row. Default off, 10 reviews. |
| `appUrls` | array | Specific apps as Marketplace links, numeric ids or app keys. |
| `maxItems` | integer | Maximum number of apps saved. Default `100`. |

### Example input

Example input:

```json
{
    "queries": ["time tracking"],
    "applications": ["jira"],
    "hostings": ["cloud"],
    "cost": "paid",
    "minInstalls": 500,
    "maxItems": 100
}
```

## Example output

```json
{
    "appId": "1219004",
    "key": "com.soldevelo.apps.worklogs",
    "name": "Worklogs - Time Tracking, Time Reports & Timesheets",
    "url": "https://marketplace.atlassian.com/apps/1219004/worklogs-time-tracking-time-reports-timesheets",
    "tagLine": "Time reports and time tracking for members of your team done in an easy and flexible way.",
    "summary": "Track time, build timesheets and reports for your Jira projects.",
    "status": "public",
    "applications": ["jira"],
    "hostings": ["cloud"],
    "categories": ["Time tracking", "Dashboard gadgets", "Reports", "Project management"],
    "installs": 5244,
    "downloads": 26301,
    "activeUsers": null,
    "bundled": false,
    "averageRating": 4.51,
    "reviewCount": 105,
    "paymentModel": "atlassian",
    "latestVersion": "7.12.0",
    "latestVersionDate": "2026-11-06",
    "latestVersionBeta": false,
    "latestVersionSupported": true,
    "deployment": { "cloud": true, "dataCenter": false, "server": false, "connect": false },
    "lastModifiedAt": "2026-11-14T07:28:47.479Z",
    "vendorId": "1215650",
    "vendorName": "SolDevelo",
    "vendorUrl": "https://marketplace.atlassian.com/vendors/1215650/soldevelo",
    "vendorTopVendor": false,
    "logoUrl": "https://marketplace.atlassian.com/product-listing/files/0018b2a8-0960-4e26-a3d1-08a29294838e?width=144&height=144",
    "cloudFortified": true,
    "bugBountyParticipant": true,
    "storesPersonalData": false,
    "keywords": ["Time tracking", "Timesheets", "Reports"],
    "communityEnabled": false,
    "documentationUrl": "https://apps-docs.soldevelo.com/worklogs-time-tracking-time-reports-timesheets-documentation",
    "supportUrl": "https://soldevelo.atlassian.net/servicedesk/customer/portal/2",
    "issueTrackerUrl": "https://soldevelo.atlassian.net/servicedesk/customer/portal/2",
    "privacyUrl": "https://soldevelo.com/products/soldevelo-apps-for-atlassian-products-privacy-policy",
    "eulaUrl": "https://apps-docs.soldevelo.com/soldevelo-products-service-and-compliance/eula-worklogs-time-tracking-time-reports-timesheets",
    "statusPageUrl": "https://soldevelo.statuspage.io/",
    "youtubeId": "p5kfyDSv5ew",
    "releaseSummary": "Minor version update",
    "description": "Easy, cost effective, flexible time tracking for your project and team. …",
    "pricingTiers": [
        { "edition": "10 users", "users": 10, "months": 12, "priceUsd": 0, "renewalUsd": 0, "licenseType": "COMMERCIAL" },
  ...
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I get all reviews of an app?**
Up to 50 most recent reviews per app in this version; the full history is on the app's Reviews tab.

**Does it include private or hidden apps?**
No, only publicly listed apps.

**How do I see how many installs a Jira app has?**
Search for the app or paste its Marketplace link. Every row has `installs`, `downloads`, rating and number of reviews.

**Does the Atlassian Marketplace have an API?**
Yes, the public Marketplace REST API. The Actor uses it with no key or login.


**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
