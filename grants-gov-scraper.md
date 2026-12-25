---
layout: default
title: "Grants.gov Scraper: Federal Grant Opportunities, Deadlines"
description: "Grants.gov scraper for US federal grant opportunities. Search by keyword, agency, category, eligibility, ALN and status. One row per funding opportunity: deadline, award ceiling and floor, total funding, eligible applicants, contact email and phone, attachments. Closing-soon filter. Official API."
permalink: /grants-gov-scraper/
---

# Grants.gov Scraper: Federal Grant Opportunities, Deadlines

Grants.gov scraper for US federal grant opportunities. Search by keyword, agency, category, eligibility, ALN and status. One row per funding opportunity: deadline, award ceiling and floor, total funding, eligible applicants, contact email and phone, attachments. Closing-soon filter. Official API.

<p><a class="btn" href="https://apify.com/best_celerytop/grants-gov-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=grants-gov-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Search [Grants.gov](https://www.grants.gov), the official listing of US federal funding opportunities from 26 agencies, and get every matching opportunity as one clean row: title, number, agency, status, posting and closing dates, award ceiling and floor, estimated total funding, expected number of awards, cost sharing, eligible applicant types, eligibility text, full description, Assistance Listing (ALN/CFDA) programs, the agency contact with email and phone, and every attachment with a direct download link.

The Actor uses the official Grants.gov API. No login, no browser, no proxies, no API key.

## What you can do with it

- **Grant writers, nonprofits and universities**: find open grants in your field and see what closes in the next 30 or 60 days, with the contact to ask questions.
- **Consultants and grant databases**: build a complete, structured feed of federal opportunities by category, agency or applicant type.
- **Monitoring**: schedule a daily run with "Posted within the last 3 days" and push new opportunities to Slack, email or a sheet.
- **Research and journalism**: funding volumes by agency and program, forecasted opportunities, award sizes.
- **AI agents**: structured input for assistants that match organizations to funding.

## Input

| Field | Type | Description |
|---|---|---|
| `keywords` | array | Search terms, one search per line. Empty means browse by filters only. |
| `statuses` | array | `posted`, `forecasted`, `closed`, `archived`. Default: posted and forecasted. |
| `agencies` | array | Agency names, acronyms or codes: `NIH`, `Department of Energy`, `USDA`, `EPA`, `National Science Foundation`. A department includes its sub-agencies. |
| `fundingCategories` | array | Codes such as `HL` (Health), `ED` (Education), `ST` (Science and R&D), `EN` (Energy), `AG` (Agriculture), `CD` (Community Development). |
| `eligibilities` | array | Applicant type codes, for example `12` (501(c)(3) nonprofits), `06` (public universities), `23` (small businesses), `21` (individuals), `99` (unrestricted). |
| `fundingInstruments` | array | `G` grant, `CA` cooperative agreement, `PC` procurement contract, `O` other. |
| `aln` | string | Assistance Listing Number, for example `93.393`. |
| `opportunityNumbers` | array | Specific opportunities by number, for example `RFA-CA-27-019`. |
| `postedWithinDays` | string | `3`, `7`, `14` ... `56`: only opportunities posted in that window. |
| `onlyNew` | boolean | Skip opportunities already returned by your earlier runs. For scheduled alerts. |
| `closingWithinDays` | integer | Only opportunities whose deadline falls between today and N days ahead. |
| `sortBy` | string | `relevance` (default), `closeDateAsc`, `closeDateDesc`, `openDateDesc`, `openDateAsc`, `title`, `agency`. |
| `includeDetails` | boolean | Add description, amounts, eligibility, contacts and attachments. Default `true`. |
| `maxItems` | integer | Maximum number of opportunities saved. Default `100`. |

### Example input

Example input:

```json
{
    "keywords": ["rural health"],
    "statuses": ["posted"],
    "eligibilities": ["12", "06"],
    "closingWithinDays": 60,
    "sortBy": "closeDateAsc",
    "maxItems": 200
}
```

## Example output

```json
{
    "opportunityId": 359892,
    "opportunityNumber": "RFA-CA-27-019",
    "title": "Early-Stage Development of Informatics Technologies for Cancer Research and Management (U01 Clinical Trial Optional)",
    "url": "https://www.grants.gov/search-results-detail/359892",
    "status": "posted",
    "documentType": "synopsis",
    "category": "Discretionary",
    "agencyCode": "HHS-NIH11",
    "agency": "National Institutes of Health",
    "topAgency": "Department of Health and Human Services",
    "openDate": "2026-05-21",
    "postedDate": "2026-05-21",
    "closeDate": "2027-10-19",
    "closeDateExplanation": null,
    "archiveDate": "2027-12-19",
    "lastUpdatedDate": "2026-05-21",
    "alnNumbers": ["93.399", "93.395", "93.393", "93.394", "93.396"],
    "alnPrograms": [{ "number": "93.393", "title": "Cancer Cause and Prevention Research" }],
    "description": "The purpose of this Notice of Funding Opportunity (NOFO) is to ...",
    "awardCeiling": 300000,
    "awardFloor": 50000,
    "estimatedTotalFunding": 2400000,
    "expectedNumberOfAwards": null,
    "costSharingRequired": false,
    "applicantTypes": ["Native American tribal organizations", "Nonprofits having a 501(c)(3) status", "Small businesses"],
    "eligibilityDescription": "Refer to Section III. Eligibility Information in the NOFO for additional information on eligibility.",
    "fundingInstruments": ["Cooperative Agreement"],
    "fundingCategories": ["Health"],
    "contactName": "National Institutes of Health",
    "contactEmail": "nciitcr@mail.nih.gov",
    "contactPhone": "301-402-2541",
    "contactDescription": "NCI ITCR program",
    "additionalInfoUrl": null,
    "forecast": null,
    "attachments": [
        {
            "folder": "Full Announcement",
            "fileName": "RFA-CA-27-019-Full-Announcement.html",
            "description": "RFA-CA-27-019-Full-Announcement.html",
            "mimeType": "text/html;charset=UTF-8",
            "sizeBytes": 137060,
            "updatedAt": "2026-05-21",
            "url": "https://apply07.grants.gov/grantsws/rest/opportunity/att/download/352322"
        }
    ],
    "revision": 1,
    "versionHistoryCount": 1,
    "scrapedAt": "2026-11-12T08:00:00.000Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Does this cover state or private foundation grants?**
No. Grants.gov lists federal opportunities only.

**Can I download the attachments?**
Every attachment row has a direct `url`; most are PDFs, Word or HTML files that any download tool can fetch.

**How do I export Grants.gov search results to Excel?**
Run the search with your keywords and filters, then download the dataset as Excel, CSV or JSON.

**Does Grants.gov have an API?**
Yes, a public search API with no key. The Actor uses it and adds the full details of each opportunity.

**How can I get alerts for new federal grants?**
Schedule the Actor daily with `onlyNew` on and a short `postedWithinDays`; connect the dataset to email, Slack or a sheet.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
