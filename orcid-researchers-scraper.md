---
layout: default
title: "ORCID Researchers Scraper: Academic Profiles & Affiliations"
description: "Find researchers in the ORCID registry of 20M+ scientists by name, institution, keyword, email domain, ROR id or DOI. One row per ORCID iD: current employer and role, employment and education history, works, fundings, keywords, websites, public emails, Scopus and ResearcherID ids. No API key."
permalink: /orcid-researchers-scraper/
---

# ORCID Researchers Scraper: Academic Profiles & Affiliations

Find researchers in the ORCID registry of 20M+ scientists by name, institution, keyword, email domain, ROR id or DOI. One row per ORCID iD: current employer and role, employment and education history, works, fundings, keywords, websites, public emails, Scopus and ResearcherID ids. No API key.

<p><a class="btn" href="https://apify.com/best_celerytop/orcid-researchers-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=orcid-researchers-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Find researchers in [ORCID](https://orcid.org), the registry of more than 20 million scientists and scholars, by name, institution, research keyword, public email domain, ROR id or the DOI of a work, or look up specific ORCID ids, and get one clean row per researcher: names and other names, current employer, role and department, full employment and education history with cities, countries and ROR or Ringgold ids, biography, keywords, websites, public email addresses, Scopus Author ID and ResearcherID, works (title, type, year, journal, DOI) with the total count, fundings with funder and grant number, counts of peer reviews, memberships, distinctions and services, country, record dates and verified-email flag.

The Actor uses the public ORCID API, the same data shown on orcid.org profiles. No login, no browser, no proxies, no API key. Only data the researchers made public is returned.

## What you can do with it

- **Research landscape and collaboration mapping**: researchers in a field or at an institution, their affiliations and output, for conference programmes, reviewer search and collaboration planning.
- **Expert finding**: who works on a topic now, where, and what they published.
- **Institution analytics**: staff and alumni of a university or company with their current positions.
- **Enrichment**: turn a list of ORCID ids into full profiles for a CRM or a research information system.
- **Deduplication and verification**: match names to ORCID ids, Scopus and ResearcherID identifiers.

## Input

| Field | Type | Description |
|---|---|---|
| `queries` | array | One search per line. Plain words search all profile text; field searches use the ORCID syntax such as `keyword:"machine learning"` or `affiliation-org-name:"University of Oxford"`. |
| `institution`, `currentInstitution`, `rorId` | string | Organization filters: any affiliation, a current employment, or a ROR id. |
| `keyword` | string | Research keyword listed on the profile. |
| `familyName`, `givenNames` | string | Name filters. |
| `emailDomain` | string | Only researchers with a public email at this domain, for example `stanford.edu`. |
| `doi` | string | Researchers who list this DOI among their works. |
| `countries` | array | Two-letter codes; keeps researchers whose profile country or current employer is in one of them. |
| `onlyWithPublicEmail` | boolean | Skip profiles without a public email. |
| `includeDetails` | boolean | Load the full public record of each researcher. Default `true`. |
| `maxWorksPerProfile` | integer | Works listed per researcher. Default `20`; the total count is always included. |
| `orcidIds` | array | Specific researchers as ORCID ids or links. |
| `maxItems` | integer | Maximum number of researchers saved. Default `100`. |

The structured fields are combined with AND and added to every query. A run needs at least one query, one field or a list of ids.

### Example input

Example input:

```json
{
    "currentInstitution": "Stanford University",
    "keyword": "machine learning",
    "onlyWithPublicEmail": false,
    "maxItems": 200
}
```

## Example output

```json
{
    "orcid": "0000-0002-1825-0097",
    "url": "https://orcid.org/0000-0002-1825-0097",
    "givenNames": "Josiah",
    "familyName": "Carberry",
    "creditName": null,
    "otherNames": ["Josiah Stinkney Carberry", "J. Carberry", "J. S. Carberry"],
    "institutionNames": ["Brown University", "Wesleyan University"],
    "emails": [],
    "emailsText": null,
    "biography": "Josiah Carberry is a fictitious person. This account is used as a demonstration account by ORCID.",
    "country": "US",
    "countries": ["US"],
    "keywords": ["psychoceramics", "ionian philology"],
    "keywordsText": "psychoceramics, ionian philology",
    "websites": [{ "name": "Brown University Page", "url": "http://library.brown.edu/about/hay/carberry.php" }],
    "externalIds": [{ "type": "Scopus Author ID", "value": "7007156898", "url": "http://www.scopus.com/inward/authorDetails.url?authorID=7007156898" }],
    "scopusAuthorId": "7007156898",
    "researcherId": null,
    "currentEmployer": "Brown University",
    "currentRole": "Professor of Psychoceramics",
    "currentDepartment": "Psychoceramics",
    "currentEmployerCountry": "US",
    "employments": [
        { "organization": "Brown University", "role": "Professor of Psychoceramics", "department": "Psychoceramics", "startDate": "1930", "endDate": null, "current": true, "url": null, "city": "Providence", "region": "RI", "country": "US", "orgIdType": "RINGGOLD", "orgId": "6752" }
    ],
    "employmentsCount": 1,
    "educations": [
        { "organization": "Brown University", "role": "PhD", "department": "Psychoceramics", "startDate": "1922", "endDate": "1930", "current": false, "url": null, "city": "Providence", "region": "RI", "country": "US", "orgIdType": "RINGGOLD", "orgId": "6752" }
    ],
    "educationsCount": 1,
    "qualificationsCount": 0,
    "invitedPositionsCount": 0,
    "distinctionsCount": 0,
    "membershipsCount": 0,
    "servicesCount": 0,
    "worksCount": 6,
    "works": [
        { "title": "A Methodology for the Emulation of Architecture", "subtitle": "Journal of Psychoceramics", "type": "journal-article", "year": 2012, "journal": "Journal of Psychoceramics", "doi": "10.5555/12345680", "url": "https://doi.org/10.5555/12345680", "source": "Crossref Metadata Search" }
    ],
    "fundingsCount": 0,
    "fundings": [],
    "peerReviewsCount": 1,
    "researchResourcesCount": 0,
    "recordCreatedAt": "2013-04-18T22:31:22.307Z",
    "lastModifiedAt": "2018-02-05T22:26:19.866Z",
  ...
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I get all works of a researcher?**
Yes, set `maxWorksPerProfile` up to 1000. Each work has title, type, year, journal, DOI and link.

**Does it return private emails or phone numbers?**
No. Only email addresses the researcher published on the profile are returned; ORCID has no phone numbers.

**How do I find researchers at a university with ORCID?**
Put the university name in `currentInstitution` or `institution`, add a keyword if you like, and run.

**Does ORCID have a free API?**
Yes, the public ORCID API version 3.0 needs no key. The Actor uses it and returns only data researchers made public.

**How do I get researcher email addresses from ORCID?**
Only public emails are available. Use `emailDomain` or switch on `onlyWithPublicEmail` to keep profiles that show one.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
