---
layout: default
title: "ClinicalTrials.gov Scraper: Clinical Trials, Sites & Contacts"
description: "Clinical trials scraper for ClinicalTrials.gov. Search by condition, drug, sponsor, location, phase and status. One row per study: title, status, phase, sponsor, enrollment, dates, eligibility, outcomes, every study site with coordinates and recruitment contacts. Official API, no login, no proxies."
permalink: /clinical-trials-scraper/
---

# ClinicalTrials.gov Scraper: Clinical Trials, Sites & Contacts

Clinical trials scraper for ClinicalTrials.gov. Search by condition, drug, sponsor, location, phase and status. One row per study: title, status, phase, sponsor, enrollment, dates, eligibility, outcomes, every study site with coordinates and recruitment contacts. Official API, no login, no proxies.

<p><a class="btn" href="https://apify.com/best_celerytop/clinical-trials-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=clinical-trials-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Search [ClinicalTrials.gov](https://clinicaltrials.gov), the world's largest registry of clinical studies (500,000+ trials in 200+ countries), and get one clean row per study: title, recruitment status, phase, sponsor, enrollment, start and completion dates, conditions, interventions, eligibility criteria, primary outcomes, every study site with coordinates, and the trial site contacts exactly as published on ClinicalTrials.gov.

The Actor uses the official ClinicalTrials.gov API. No login, no browser, no proxies, no API key, and the data is exactly what the registry publishes.

## What you can do with it

- **Patient recruitment and referral**: find recruiting trials for a condition near a city or in a country, with the trial site contacts the registry publishes for research and site feasibility.
- **Competitive intelligence for pharma and biotech**: track a competitor's pipeline by sponsor or drug name, watch for new phase 3 starts, terminations and status changes.
- **Site selection and feasibility (CROs)**: see which hospitals run trials in an indication and how many sites each study has.
- **Investor and analyst research**: enrollment sizes, primary completion dates and results posting for a company's studies.
- **Monitoring**: schedule a run with "Updated since" to get only records changed since your last check.
- **Research datasets**: thousands of studies with structured design and eligibility fields for analysis or AI pipelines.

## Input

| Field | Type | Description |
|---|---|---|
| `conditions` | array | Diseases or conditions, for example `breast cancer`, `type 2 diabetes`. Any of them matches. |
| `interventions` | array | Drugs, devices, procedures, for example `pembrolizumab`, `semaglutide`. |
| `keywords` | array | Any other terms searched across the whole record. |
| `sponsor` | string | Sponsor or collaborator name, for example `Pfizer`, `Mayo Clinic`. |
| `location` | string | City, state or country of the study sites, for example `Germany`, `Boston`. |
| `statuses` | array | `RECRUITING`, `NOT_YET_RECRUITING`, `ENROLLING_BY_INVITATION`, `ACTIVE_NOT_RECRUITING`, `COMPLETED`, `SUSPENDED`, `TERMINATED`, `WITHDRAWN`, `UNKNOWN`. Empty means all. |
| `phases` | array | `EARLY_PHASE1`, `PHASE1`, `PHASE2`, `PHASE3`, `PHASE4`, `NA`. Empty means all. |
| `studyType` | string | `ALL` (default), `INTERVENTIONAL`, `OBSERVATIONAL`, `EXPANDED_ACCESS`. |
| `updatedSince` | string | `YYYY-MM-DD`. Only studies updated on or after this date. |
| `startedSince` | string | `YYYY-MM-DD`. Only studies starting on or after this date. |
| `withResultsOnly` | boolean | Only studies with posted results. |
| `sortBy` | string | `relevance` (default), `lastUpdated`, `newestPosted`, `startDate`, `enrollment`. |
| `nctIds` | array | Specific studies by NCT number, for example `NCT04280705`. |
| `includeLocations` | boolean | Add every study site with city, country, coordinates, status and site contacts. Default `true`. |
| `maxLocationsPerStudy` | integer | Cap on sites listed per study. Default `100`. |
| `includeEligibilityText` | boolean | Include the full inclusion and exclusion criteria text. Default `true`. |
| `maxItems` | integer | Maximum number of studies saved. Default `100`. |

### Example input

Example input:

```json
{
    "conditions": ["breast cancer"],
    "interventions": ["pembrolizumab"],
    "statuses": ["RECRUITING", "NOT_YET_RECRUITING"],
    "phases": ["PHASE2", "PHASE3"],
    "location": "Germany",
    "sortBy": "lastUpdated",
    "maxItems": 200
}
```

## Example output

```json
{
    "nctId": "NCT06841354",
    "url": "https://clinicaltrials.gov/study/NCT06841354",
    "title": "A Study of Sacituzumab Tirumotecan as Monotherapy and in Combination With Pembrolizumab in Participants With Triple-Negative Breast Cancer",
    "officialTitle": "A Phase 3, Randomized, Open-label Study Comparing Efficacy and Safety of ...",
    "acronym": null,
    "overallStatus": "RECRUITING",
    "whyStopped": null,
    "studyType": "INTERVENTIONAL",
    "phases": ["PHASE3"],
    "conditions": ["Triple Negative Breast Neoplasms"],
    "keywords": ["Antibody-drug conjugate (ADC)", "TROP2"],
    "meshConditions": ["Triple Negative Breast Neoplasms"],
    "interventions": [{ "type": "BIOLOGICAL", "name": "Sacituzumab tirumotecan", "otherNames": ["MK-2870"] }],
    "armGroups": [{ "label": "Arm A: Sacituzumab Tirumotecan", "type": "EXPERIMENTAL", "interventionNames": ["Biological: Sacituzumab tirumotecan"] }],
    "leadSponsor": "Merck Sharp & Dohme LLC",
    "leadSponsorClass": "INDUSTRY",
    "collaborators": [],
    "organization": "Merck Sharp & Dohme LLC",
    "isFdaRegulatedDrug": true,
    "isFdaRegulatedDevice": false,
    "enrollmentCount": 1000,
    "enrollmentType": "ESTIMATED",
    "allocation": "RANDOMIZED",
    "interventionModel": "PARALLEL",
    "masking": "NONE",
    "primaryPurpose": "TREATMENT",
    "startDate": "2025-03-16",
    "startDateType": "ACTUAL",
    "primaryCompletionDate": "2030-05-18",
    "completionDate": "2030-05-18",
    "firstPostedDate": "2025-02-24",
    "lastUpdatePostedDate": "2026-11-10",
    "resultsFirstPostedDate": null,
    "hasResults": false,
    "briefSummary": "The purpose of this study is to ...",
    "sex": "ALL",
    "minimumAge": "18 Years",
    "maximumAge": null,
    "ageGroups": ["ADULT", "OLDER_ADULT"],
    "healthyVolunteers": false,
    "eligibilityCriteria": "Inclusion Criteria:\n\n* Has locally recurrent unresectable or metastatic TNBC ...",
    "primaryOutcomes": [{ "measure": "Progression-Free Survival (PFS)", "timeFrame": "Up to approximately 5 years" }],
    "secondaryOutcomesCount": 6,
    "centralContacts": [{ "name": "Toll Free Number", "role": "CONTACT", "phone": "1-888-577-8839", "phoneExt": null, "email": "Trialsites@msd.com" }],
    "overallOfficials": [{ "name": "Medical Director", "role": "STUDY_DIRECTOR", "affiliation": "Merck Sharp & Dohme LLC" }],
    "locationsCount": 312,
    "countries": ["United States", "Germany", "Japan"],
    "locations": [
        {
  ...
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Is this the same data as on the website?**
Yes. The registry's website and this Actor read the same API, so the records are identical and update at the same time.

**Can I get trials from the EU or other registries?**
This Actor covers ClinicalTrials.gov, which also lists most international industry trials. EU CTR, ISRCTN and WHO ICTRP are separate registries and are not included.

**How do I export ClinicalTrials.gov search results to Excel?**
Run the search with your condition, drug or sponsor and download the dataset as Excel, CSV or JSON.

**Does ClinicalTrials.gov have an API?**
Yes, the registry's API version 2. The Actor uses it, so the data is identical to the website.

**How do I find recruiting trials near a city?**
Set `statuses` to `RECRUITING`, put the city or country in `location`, and every study comes with its sites, coordinates and recruitment contacts.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
