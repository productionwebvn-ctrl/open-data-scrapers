---
layout: default
title: Grants.gov open funding opportunities (all posted, 2026-12-31)
description: Every federal funding opportunity listed on Grants.gov with status 'posted' (open for applications) on 31 December 2026, across all agencies and funding categories, with award ranges, deadlines, eligibility types and Assistance Listing Numbers. Collected with the Grants.gov Scraper Apify A
permalink: /datasets/grants-gov-open-opportunities/
store_url: https://apify.com/best_celerytop/grants-gov-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=dataset-grants-gov-open-opportunities
store_label: Build your own version on Apify
dataset:
  name: Grants.gov open funding opportunities (all posted, 2026-12-31)
  description: Every federal funding opportunity listed on Grants.gov with status 'posted' (open for applications) on 31 December 2026, across all agencies and funding categories, with award ranges, deadlines, eligibility types and Assistance Listing Numbers. Collected with the Grants.gov Scraper Apify Actor from the public Grants.gov search and synopsis endpoints in one run. Amounts are as entered by agencies and may be missing or placeholders; deadlines without a fixed date carry an explanation instead. Agency contact details were removed.
  keywords:
  - grants
  - federal funding
  - Grants.gov
  - funding opportunities
  - government
  - nonprofit
  - research funding
  - USA
  collected_at: '2026-12-31'
  source_url: https://www.grants.gov/search-grants
  column_names:
  - opportunityNumber
  - opportunityId
  - title
  - agency
  - agencyCode
  - category
  - fundingCategories
  - openDate
  - closeDate
  - closeDateExplanation
  - lastUpdatedDate
  - archiveDate
  - awardCeiling
  - awardFloor
  - estimatedTotalFunding
  - expectedNumberOfAwards
  - costSharingRequired
  - applicantTypes
  - fundingInstruments
  - alnNumbers
  - attachmentsCount
  - url
---

Every federal funding opportunity listed on Grants.gov with status 'posted' (open for applications) on 31 December 2026, across all agencies and funding categories, with award ranges, deadlines, eligibility types and Assistance Listing Numbers. Collected with the Grants.gov Scraper Apify Actor from the public Grants.gov search and synopsis endpoints in one run. Amounts are as entered by agencies and may be missing or placeholders; deadlines without a fixed date carry an explanation instead. Agency contact details were removed.

**Download:** [data.csv](data.csv) (805 rows, 22 columns, UTF-8, header row). License for this compiled table: CC BY 4.0; the underlying records belong to Grants.gov (U.S. Department of Health and Human Services) and keep their own terms. Collected on 2026-12-31 with the code of the Apify Actor [best_celerytop/grants-gov-scraper](https://apify.com/best_celerytop/grants-gov-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=dataset-grants-gov-open-opportunities) (first version: 2026-12-26).

**What changed since 26 December:** [changes-2026-12-26-to-2026-12-31.csv](changes-2026-12-26-to-2026-12-31.csv) (8 rows): one row per new or no longer listed record and one row per edited field, with the values before and after.

## Columns

| Column | Type | Meaning |
|---|---|---|
| `opportunityNumber` | string | Funding opportunity number assigned by the agency |
| `opportunityId` | string | Grants.gov internal opportunity ID |
| `title` | string | Opportunity title |
| `agency` | string | Top-level agency or department |
| `agencyCode` | string | Grants.gov agency code of the posting office |
| `category` | string | Opportunity category (Discretionary, Mandatory, Continuation, Earmark, Other) |
| `fundingCategories` | string | Categories of funding activity, '; '-separated |
| `openDate` | string | Posting date (YYYY-MM-DD) |
| `closeDate` | string | Application deadline (YYYY-MM-DD), empty when not fixed |
| `closeDateExplanation` | string | Agency note on the deadline when no fixed date |
| `lastUpdatedDate` | string | Last update of the synopsis |
| `archiveDate` | string | Date the opportunity is archived on Grants.gov |
| `awardCeiling` | integer | Maximum award amount in USD |
| `awardFloor` | integer | Minimum award amount in USD |
| `estimatedTotalFunding` | integer | Estimated total program funding in USD |
| `expectedNumberOfAwards` | integer | Expected number of awards |
| `costSharingRequired` | boolean | Whether cost sharing or matching is required |
| `applicantTypes` | string | Eligible applicant types, '; '-separated |
| `fundingInstruments` | string | Funding instrument types (Grant, Cooperative Agreement...) |
| `alnNumbers` | string | Assistance Listing Numbers (CFDA), '; '-separated |
| `attachmentsCount` | integer | Number of attached documents on Grants.gov |
| `url` | string | Grants.gov opportunity page |

## How to refresh it

Open the Actor on Apify, keep the input below and run it; the dataset you get is the current version of this table. Schedule the run to keep a living copy.

```json
{}
```

Source: [Grants.gov (U.S. Department of Health and Human Services)](https://www.grants.gov/search-grants). Caveats: see the description above.
