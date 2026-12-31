---
layout: default
title: 'ClinicalTrials.gov studies recruiting in the US: diabetes, breast cancer, depression, hypertension (Dec 2026)'
description: All 2,652 studies on ClinicalTrials.gov with status Recruiting and at least one United States site, matching the conditions diabetes, breast cancer, depression or hypertension, as of 31 December 2026. Collected with the Clinical Trials Scraper Apify Actor from the public ClinicalTrials.gov
permalink: /datasets/clinicaltrials-recruiting-us-2026-12/
store_url: https://apify.com/best_celerytop/clinical-trials-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=dataset-clinicaltrials-recruiting-us-2026-12
store_label: Build your own version on Apify
dataset:
  name: 'ClinicalTrials.gov studies recruiting in the US: diabetes, breast cancer, depression, hypertension (Dec 2026)'
  description: All 2,652 studies on ClinicalTrials.gov with status Recruiting and at least one United States site, matching the conditions diabetes, breast cancer, depression or hypertension, as of 31 December 2026. Collected with the Clinical Trials Scraper Apify Actor from the public ClinicalTrials.gov API v2 in one run. Includes design, sponsor, enrollment, dates and site counts; site addresses, contacts and investigator names are left out. Condition matching follows the registry's own search, so related conditions (e.g. prediabetes, metastatic breast cancer) are included.
  keywords:
  - clinical trials
  - ClinicalTrials.gov
  - recruiting
  - diabetes
  - breast cancer
  - depression
  - hypertension
  - healthcare
  collected_at: '2026-12-31'
  source_url: https://clinicaltrials.gov/
  column_names:
  - nctId
  - title
  - officialTitle
  - acronym
  - conditions
  - meshConditions
  - studyType
  - phases
  - status
  - sponsor
  - sponsorClass
  - collaborators
  - interventionTypes
  - interventionNames
  - allocation
  - interventionModel
  - masking
  - primaryPurpose
  - enrollment
  - enrollmentType
  - sex
  - minimumAge
  - maximumAge
  - ageGroups
  - healthyVolunteers
  - isFdaRegulatedDrug
  - isFdaRegulatedDevice
  - startDate
  - primaryCompletionDate
  - completionDate
  - firstPostedDate
  - lastUpdatePostedDate
  - hasResults
  - locationsCount
  - countries
  - url
---

All 2,652 studies on ClinicalTrials.gov with status Recruiting and at least one United States site, matching the conditions diabetes, breast cancer, depression or hypertension, as of 31 December 2026. Collected with the Clinical Trials Scraper Apify Actor from the public ClinicalTrials.gov API v2 in one run. Includes design, sponsor, enrollment, dates and site counts; site addresses, contacts and investigator names are left out. Condition matching follows the registry's own search, so related conditions (e.g. prediabetes, metastatic breast cancer) are included.

**Download:** [data.csv](data.csv) (2,652 rows, 36 columns, UTF-8, header row). License for this compiled table: CC BY 4.0; the underlying records belong to ClinicalTrials.gov (U.S. National Library of Medicine) and keep their own terms. Collected on 2026-12-31 with the code of the Apify Actor [best_celerytop/clinical-trials-scraper](https://apify.com/best_celerytop/clinical-trials-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=dataset-clinicaltrials-recruiting-us-2026-12) (first version: 2026-12-26).

**What changed since 26 December:** [changes-2026-12-26-to-2026-12-31.csv](changes-2026-12-26-to-2026-12-31.csv) (95 rows): one row per new or no longer listed record and one row per edited field, with the values before and after.

## Columns

| Column | Type | Meaning |
|---|---|---|
| `nctId` | string | ClinicalTrials.gov identifier |
| `title` | string | Brief title |
| `officialTitle` | string | Official title |
| `acronym` | string | Study acronym |
| `conditions` | string | Conditions studied, '; '-separated |
| `meshConditions` | string | MeSH condition terms |
| `studyType` | string | INTERVENTIONAL or OBSERVATIONAL |
| `phases` | string | Trial phases, '; '-separated |
| `status` | string | Overall recruitment status (all RECRUITING) |
| `sponsor` | string | Lead sponsor |
| `sponsorClass` | string | Sponsor class (INDUSTRY, NIH, OTHER, ...) |
| `collaborators` | string | Collaborating organizations |
| `interventionTypes` | string | Intervention types (DRUG, DEVICE, BEHAVIORAL, ...) |
| `interventionNames` | string | Intervention names |
| `allocation` | string | Allocation (RANDOMIZED, NON_RANDOMIZED, NA) |
| `interventionModel` | string | Intervention model |
| `masking` | string | Masking |
| `primaryPurpose` | string | Primary purpose |
| `enrollment` | integer | Planned or actual enrollment |
| `enrollmentType` | string | ESTIMATED or ACTUAL |
| `sex` | string | Eligible sex |
| `minimumAge` | string | Minimum age |
| `maximumAge` | string | Maximum age |
| `ageGroups` | string | Age groups (CHILD, ADULT, OLDER_ADULT) |
| `healthyVolunteers` | boolean | Accepts healthy volunteers |
| `isFdaRegulatedDrug` | boolean | FDA-regulated drug study |
| `isFdaRegulatedDevice` | boolean | FDA-regulated device study |
| `startDate` | string | Study start date |
| `primaryCompletionDate` | string | Primary completion date |
| `completionDate` | string | Study completion date |
| `firstPostedDate` | string | First posted on ClinicalTrials.gov |
| `lastUpdatePostedDate` | string | Last update posted |
| `hasResults` | boolean | Results posted |
| `locationsCount` | integer | Number of study sites |
| `countries` | string | Countries with study sites |
| `url` | string | ClinicalTrials.gov study page |

## How to refresh it

Open the Actor on Apify, keep the input below and run it; the dataset you get is the current version of this table. Schedule the run to keep a living copy.

```json
{}
```

Source: [ClinicalTrials.gov (U.S. National Library of Medicine)](https://clinicaltrials.gov/). Caveats: see the description above.
