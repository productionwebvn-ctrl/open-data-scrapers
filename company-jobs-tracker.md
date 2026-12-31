---
layout: default
title: "Career Site Jobs Scraper: Workday, Greenhouse, Lever, Ashby"
description: "Open jobs straight from company career sites: Workday, SAP SuccessFactors, Oracle Cloud HCM, Greenhouse, Lever, Ashby, Workable, Recruitee, SmartRecruiters, Teamtailor, Personio. Career page URLs, company websites or names; keyword, location, remote and date filters; search 7,300+ career sites without a list. Free for now."
permalink: /company-jobs-tracker/
store_url: https://apify.com/best_celerytop/company-jobs-tracker?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=company-jobs-tracker
related:
  - title: "Remote Jobs Aggregator: RemoteOK, WeWorkRemotely, Himalayas"
    url: /remote-jobs-aggregator/
  - title: "Company Research Report by Domain: Jobs, Contacts, News, Apps"
    url: /company-research-report/
shot: /assets/img/shots/company-jobs-tracker.png
shot_caption: "Output of the scheduled run on 25 December 2026 against Stripe's Greenhouse board, capped at 5 rows."
n8n:
  file: /n8n/new-jobs-to-slack.json
  text: "Every morning: the Actor reads the career pages you watch, the workflow drops everything already in your Google Sheet, appends the new postings (with a status column you can edit) and posts one Slack digest grouped by company. Failures are reported to the same channel."
---

Get every open job at the companies you care about, live from their career pages. Give the Actor company websites, career page URLs or plain names; it finds each company's applicant tracking system (ATS), reads it through that system's own public job-board API or public career site, and returns all openings in one consistent format. That includes the enterprise systems most job scrapers skip: Workday and SAP SuccessFactors. No company list? Enter a job title and a place, and it searches 7,300+ company career sites. Change tracking marks jobs as new, changed, closed or reopened.

No login, no browser, no proxies, no API keys.

## What you can do with it

- **Hiring signals for sales** – a company that opens ten engineering roles or its first sales role is telling you something. Track target accounts and react when they start hiring.
- **Job alerts for a shortlist of companies** – watch the employers you want to work for and get only the new openings.
- **Recruiting and market research** – see which roles, locations and salary ranges your competitors publish.
- **Job boards and newsletters** – collect openings directly from the source instead of third-party aggregators.

## Input

Add companies in any of these forms. You can mix them.

| Form | Example |
|---|---|
| Career page URL | `https://boards.greenhouse.io/stripe`, `https://jobs.lever.co/spotify`, `https://jobs.ashbyhq.com/ramp`, `https://apply.workable.com/huggingface`, `https://bunq.recruitee.com`, `https://jobs.smartrecruiters.com/BoschGroup`, `https://salesforce.wd12.myworkdayjobs.com/External_Career_Site`, `https://careers.sap.com` |
| Company website | `ramp.com`, `https://www.gitlab.com/jobs/` – the Actor reads the site's careers page and finds the hiring system it links to |
| System and company | `greenhouse:stripe`, `ashby:ramp`, `workday:salesforce.wd12/External_Career_Site`, `successfactors:careers.sap.com` |
| Company name | `Hugging Face` – the Actor tries each system with a few spellings (`huggingface`, `hugging-face`, `hugging`) until it finds the board |

A career page URL or `system:company` is the most reliable form. A website works when its careers page links to one of the supported systems; a bare name works when the company's identifier in its hiring system is a spelling of its name.

| Field | Type | Description |
|---|---|---|
| `companies` | array | Companies to read, in any of the forms above: career page URLs, websites, `system:company` pairs or names. |
| `keywords` | array | Keep a job when any keyword appears in its title, department or team. |
| `searchInDescription` | boolean | Also look for keywords in the job description. |
| `excludeKeywords` | array | Drop a job when any of these appears in its title. |
| `locations` | array | Keep a job when one of its locations contains any of these, e.g. `london`, `germany`, `remote`. |
| `remoteOnly` | boolean | Keep only remote jobs. |
| `postedWithinDays` | integer | Keep jobs published in the last N days. |
| `maxItems` | integer | Maximum number of jobs saved in the run. Default `500`. |
| `maxItemsPerCompany` | integer | Maximum number of jobs read from one company. Default `1000`. |
| `onlyNew` | boolean | Skip jobs already returned by your earlier runs. |
| `descriptionFormat` | string | `text` (default), `html` or `none`. `none` makes runs faster and lighter. |

### Example input

Example input:

```json
{
    "companies": ["https://boards.greenhouse.io/stripe", "ramp.com", "ashby:ramp", "Hugging Face"],
    "keywords": ["engineer", "data"],
    "locations": ["london", "remote"],
    "postedWithinDays": 30,
    "onlyNew": true
}
```

## Example output

```json
{
    "id": "ashby:ramp:34413f8d-26bf-4bbc-8ade-eb309a0e2245",
    "ats": "ashby",
    "atsName": "Ashby",
    "company": "Ramp",
    "companySlug": "ramp",
    "title": "Security Engineer, Cloud",
    "department": "Engineering",
    "team": "Backend",
    "location": "New York, NY (HQ)",
    "locations": ["New York, NY (HQ)", "Remote (Canada)", "Remote (US)", "Miami, FL"],
    "workplaceType": "hybrid",
    "remote": true,
    "employmentType": "FullTime",
    "seniority": null,
    "salaryMin": 211400,
    "salaryMax": 290600,
    "salaryCurrency": "USD",
    "salaryPeriod": "year",
    "salaryText": "$211.4K - $290.6K",
    "postedAt": "2026-04-07T17:12:35.753Z",
    "updatedAt": null,
    "url": "https://jobs.ashbyhq.com/ramp/34413f8d-26bf-4bbc-8ade-eb309a0e2245",
    "applyUrl": "https://jobs.ashbyhq.com/ramp/34413f8d-26bf-4bbc-8ade-eb309a0e2245/application",
    "description": "About Ramp\nRamp is building...",
    "scrapedAt": "2026-11-09T05:03:44.569Z"
}
```

## Three ways to use it

**1. Search all companies.** Leave `companies` empty:

```json
{ "keywords": ["data analyst"], "locations": ["germany"], "maxItems": 100 }
```

**2. Read the companies you name.**

```json
{ "companies": ["ramp.com", "https://boards.greenhouse.io/stripe"], "keywords": ["engineer"] }
```

**3. Watch them for changes.** Put this on a schedule:

```json
{ "companies": ["ramp.com", "https://boards.greenhouse.io/stripe"], "trackChanges": true }
```

## Change tracking

With `trackChanges` on, the first run returns the current jobs marked `baseline`. Every later run returns only what is different:

| `changeType` | Meaning |
|---|---|
| `new` | The job was not there in the previous run |
| `changed` | Title, department, team, location, workplace, employment type or pay is different; `changes` lists each field with its old and new value |
| `closed` | The job is gone from the career site; `closedAt` is the time this Actor noticed it |
| `reopened` | A closed job is back |

```json
{ "changeType": "changed", "company": "Acme", "title": "Senior Data Analyst", "changes": [{ "field": "title", "from": "Data Analyst", "to": "Senior Data Analyst" }], "firstSeenAt": "2026-12-31T02:27:19.819Z", "closedAt": null }
```

- **A failed page is not a closed job.** If a career site does not answer, nothing is marked closed and the previous state is kept. If more than half of a company's jobs vanish at once, or the system is read page by page (Workday, SuccessFactors, Oracle, SmartRecruiters), a job is reported closed only after a second run without it.
- `RUN_SUMMARY` holds, per company, the open jobs before and now, the number of new, changed and closed jobs, and the same by department.
- Changes in the description text are not reported.
- Switching descriptions on or off between runs refreshes the stored values without reporting changes for that run.
- Snapshots are kept in a store named `company-jobs-tracker-changes` in your account.

## The company directory

- 7,300+ career sites that had at least one open job when the directory was checked in December 2026: about 4,700 on Greenhouse and about 2,600 on Ashby. Their addresses come from the public Common Crawl web archive.
- It is a large sample, not every employer: mostly technology and other fast-growing companies, with a lean towards the USA. Companies on other hiring systems are not part of it; add those by name or address.
- Boards are read live, in the same fixed order each time. The search stops at `maxItems`; a full pass over the whole directory takes several minutes, and the log shows the progress.
- In a directory search keywords are matched against the job title (and the description, if you switch that on), not the department.
- To follow a search every day, add `"onlyNew": true` and set `maxItems` high enough for a full pass.

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server. Programmatic access uses your own Apify API token; the data sources themselves need no keys.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**How do I find a company's identifier?**
Open its career page and look at the address of a job posting. If it contains `greenhouse.io`, `lever.co`, `ashbyhq.com`, `workable.com`, `recruitee.com`, `smartrecruiters.com`, `teamtailor.com`, `breezy.hr`, `ats.rippling.com` or `myworkdayjobs.com`, paste that address into `companies`. A career site on the company's own domain with addresses like `/job/City-Title-12345/987654321/` is SuccessFactors: paste the careers page address.

**Does it collect personal data?**
No. Only job postings that companies publish for candidates are read. Recruiter contact details are not collected.

**Can I run it on a schedule?**
Yes. Use Apify Schedules with `onlyNew` switched on, and send the dataset to your CRM, Slack or sheet through an integration or webhook.

**How do I scrape jobs from a company's Greenhouse or Lever careers page?**
Add the company's career page URL or board slug. The Actor reads the public job board feed and returns every open job with title, location, department, salary when published and the apply link.

**Can I get notified when a company posts new jobs?**
Yes. Schedule the Actor and switch on `onlyNew`; every run then returns only jobs that were not there before.

**Works with n8n, Make and AI agents?**
Yes. The official Apify node for n8n runs this Actor and returns the jobs inside a workflow, Make and Zapier use the Apify integration, and AI agents call it as a tool through the Apify MCP server.

**Which applicant tracking systems are supported?**
Workday, SAP SuccessFactors, Greenhouse, Lever, Ashby, Workable, Recruitee, SmartRecruiters, Teamtailor, Breezy HR and Rippling.

