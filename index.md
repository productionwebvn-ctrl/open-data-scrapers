---
layout: default
title: "Free Apify Actors for public data"
description: "26 ready-made scrapers and monitors: company jobs, contacts, domains, news, app reviews, Shopify catalogs, clinical trials, grants, ORCID, Hugging Face, npm, extensions and more. Free to run on Apify."
permalink: /
store_url: https://apify.com/best_celerytop?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=home
store_label: "Browse all 26 on Apify"
---

26 ready-made tools on the [Apify](https://apify.com) platform that turn public websites and open APIs into clean tables: JSON, CSV or Excel, on demand or on a schedule. Every tool reads public data only, needs no login and no API keys for the data sources, and runs from a form, from n8n, Make, Zapier or an AI agent. All but the screenshot tools work without a browser.

**All of them are free to run right now**: you pay only Apify platform usage of your own runs, usually a few cents. An Apify account is free, no card needed.

## Start with these five

<div class="cards">
  <div class="card">
    <img src="{{ '/assets/img/icons/website-contact-finder.png' | relative_url }}" alt="" width="48" height="48" loading="lazy">
    <h3><a href="{{ '/website-contact-finder/' | relative_url }}">Website Contact Finder &amp; Email Extractor</a></h3>
    <p>Company emails, phones and social profiles from any list of websites, with the mail server checked.</p>
    <p class="card-actions"><a class="btn-store" href="https://apify.com/best_celerytop/website-contact-finder?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=website-contact-finder" rel="noopener" data-goatcounter-click="apify-card-website-contact-finder" data-goatcounter-title="Home card: Atlassian Marketplace Scraper: Jira & Confluence Apps">Run it free</a> <a class="more" href="{{ '/website-contact-finder/' | relative_url }}">Details</a></p>
  </div>
  <div class="card">
    <img src="{{ '/assets/img/icons/company-jobs-tracker.png' | relative_url }}" alt="" width="48" height="48" loading="lazy">
    <h3><a href="{{ '/company-jobs-tracker/' | relative_url }}">Career Site Jobs Scraper</a></h3>
    <p>Live jobs from 7,300+ company career sites: visa sponsorship, skills, remote from your country. Alerts on new ones.</p>
    <p class="card-actions"><a class="btn-store" href="https://apify.com/best_celerytop/company-jobs-tracker?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=company-jobs-tracker" rel="noopener" data-goatcounter-click="apify-card-company-jobs-tracker" data-goatcounter-title="Home card: Atlassian Marketplace Scraper: Jira & Confluence Apps">Run it free</a> <a class="more" href="{{ '/company-jobs-tracker/' | relative_url }}">Details</a></p>
  </div>
  <div class="card">
    <img src="{{ '/assets/img/icons/email-validator-no-smtp.png' | relative_url }}" alt="" width="48" height="48" loading="lazy">
    <h3><a href="{{ '/email-validator-no-smtp/' | relative_url }}">Email Validator &amp; Verifier</a></h3>
    <p>Clean an email list in minutes: syntax, MX, disposable and role addresses, typo fixes, a 0-100 score.</p>
    <p class="card-actions"><a class="btn-store" href="https://apify.com/best_celerytop/email-validator-no-smtp?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=email-validator-no-smtp" rel="noopener" data-goatcounter-click="apify-card-email-validator-no-smtp" data-goatcounter-title="Home card: Atlassian Marketplace Scraper: Jira & Confluence Apps">Run it free</a> <a class="more" href="{{ '/email-validator-no-smtp/' | relative_url }}">Details</a></p>
  </div>
  <div class="card">
    <img src="{{ '/assets/img/icons/google-news-keyword-monitor.png' | relative_url }}" alt="" width="48" height="48" loading="lazy">
    <h3><a href="{{ '/google-news-keyword-monitor/' | relative_url }}">Google News Monitor</a></h3>
    <p>Brand and competitor mentions from Google News with the publisher link and, on request, the article text.</p>
    <p class="card-actions"><a class="btn-store" href="https://apify.com/best_celerytop/google-news-keyword-monitor?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=google-news-keyword-monitor" rel="noopener" data-goatcounter-click="apify-card-google-news-keyword-monitor" data-goatcounter-title="Home card: Atlassian Marketplace Scraper: Jira & Confluence Apps">Run it free</a> <a class="more" href="{{ '/google-news-keyword-monitor/' | relative_url }}">Details</a></p>
  </div>
  <div class="card">
    <img src="{{ '/assets/img/icons/company-research-report.png' | relative_url }}" alt="" width="48" height="48" loading="lazy">
    <h3><a href="{{ '/company-research-report/' | relative_url }}">Company Research Report by Domain</a></h3>
    <p>One domain in, one report out: hiring, contacts, domain age, news, apps, shop and a screenshot. Markdown and HTML.</p>
    <p class="card-actions"><a class="btn-store" href="https://apify.com/best_celerytop/company-research-report?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=company-research-report" rel="noopener" data-goatcounter-click="apify-card-company-research-report" data-goatcounter-title="Home card: Atlassian Marketplace Scraper: Jira & Confluence Apps">Run it free</a> <a class="more" href="{{ '/company-research-report/' | relative_url }}">Details</a></p>
  </div>
</div>

## Open datasets

Five real, downloadable tables built with these Actors (federal grants, recruiting clinical trials, top VS Code extensions, Hugging Face models, Firefox add-ons): [see the datasets →](datasets/)

## Use them from AI agents

Claude, Cursor and other MCP clients can call any of these Actors as tools through the Apify MCP server. [Ready-made configs for one tool or all 26 →](mcp/)

## Call them as APIs from Postman

[One Postman collection with all 26 tools](open-data-scrapers.postman_collection.json): every request already has an example body. In Postman choose Import, pick the file and put your free Apify API token into the `apify_token` variable. The format is Collection v2.1, which other API clients can read too.

## Ready-made automations

Three n8n workflows you can import as they are (Workflow menu → Import from file). Each uses the official Apify node and one or two of the tools above:

- [Company websites → contacts → verified emails](n8n/contacts-to-verified-emails.json): Website Contact Finder + Email Validator, output filtered by score.
- [Daily hiring digest: new jobs at target companies → Google Sheets + Slack](n8n/new-jobs-to-slack.json): Career Site Jobs Scraper, de-duplicated against a Google Sheet, one Slack digest per day grouped by company, failure alerts.
- [New Grants.gov opportunities → Google Sheets](n8n/grants-to-google-sheets.json): weekly, keyed by opportunity number.

## All 26 tools by category

### Leads, companies and hiring

- **[Website Contact Finder & Email Extractor: Phones, Socials](website-contact-finder/)** — Website email extractor and contact finder. Give it company websites, get one row per company: emails checked for a working mail server, validated phone numbers, LinkedIn, Facebook, Instagram and other social profiles, address and VAT ID. Free for now (platform usage only).
- **[Email Validator & Verifier: Syntax, MX, Disposable, Typo Check](email-validator-no-smtp/)** — Bulk email validator and list cleaner without SMTP: syntax, domain and mail-server (MX) checks, 120,000+ disposable domains, role addresses, free providers, typo suggestions, a 0-100 score. Checks a pasted list or the dataset of another Actor. A fast, cheap first pass before paid verification.
- **[Domain Availability Checker, WHOIS & DNS: Age, Expiry, DKIM](domain-whois-dns-lookup/)** — Domain availability checker, bulk WHOIS lookup and DNS checker in one. Test name ideas across many zones and keep the free ones, or check domain age, expiry, registrar and status over RDAP (the successor of WHOIS), plus MX, email provider, SPF, DMARC and DKIM. No API key.
- **[Career Site Jobs Scraper: Visa Sponsorship and H1B Jobs](company-jobs-tracker/)** — Jobs with visa sponsorship, by skills, experience, languages or remote from your country, on 7,300+ company career sites; or all open jobs of the companies you name: Workday, SAP SuccessFactors, Oracle Cloud HCM, Greenhouse, Lever, Ashby, Workable, Recruitee, SmartRecruiters, Teamtailor, Personio. Career page URLs, company websites or names; keyword, location, remote and date filters; only-new mode. Free for now.
- **[Remote Jobs Aggregator: RemoteOK, WeWorkRemotely, Himalayas](remote-jobs-aggregator/)** — Remote jobs aggregator: fresh remote jobs from RemoteOK, We Work Remotely, Himalayas, Remotive, Jobicy, Arbeitnow and Working Nomads in one clean format. Keyword, country and date filters, cross-board duplicate removal, salaries, an only-new mode for job alerts. Export JSON, CSV or Excel.
- **[Company Research Report by Domain: Jobs, Contacts, News, Apps](company-research-report/)** — One report per company website from open sources only: open jobs and hiring signals, contacts from the site, domain age and mail setup, news of the last 30 days, the company's apps with recent reviews, its Shopify or WooCommerce catalog, and a homepage screenshot. No LinkedIn, no people data.
- **[Google News Monitor: Brand Alerts, Publisher Links & Text](google-news-keyword-monitor/)** — Monitors Google News for your keywords, brands, competitors and topics via its public RSS feeds. One row per article with the publisher's own link and, optionally, the full article text. Deduplicated across queries, only-new mode for scheduled alerts and webhooks. Any language and country.

### E-commerce and apps

- **[Shopify & WooCommerce Products Scraper with Price Tracking](shopify-woocommerce-products-scraper/)** — Downloads the public product catalog of Shopify and WooCommerce stores: title, prices, sale price, stock, variants, images, tags, categories. Keyword and stock filters, one row per product or variant, and every price compared with the previous run so you see what changed.
- **[App Store & Google Play Scraper: Reviews, Charts, Search](app-store-google-play-reviews-scraper/)** — Apple App Store and Google Play in one run: reviews (rating, title, text, version, developer replies, no reviewer names, only-new mode), app details, top free / paid / grossing charts by category and country, and search results with ranks. Give URLs, ids, package names or app names.
- **[Tiki.vn Scraper: Tiki Products, Prices & Reviews (Vietnam)](tiki-vn-products-reviews-scraper/)** — Tiki scraper for Tiki.vn, Vietnam's major online marketplace. Scrape product listings by keyword, category or URL: prices in VND, discounts, sellers, ratings, stock and customer reviews. Export to JSON, CSV or Excel for price monitoring and Vietnam ecommerce research. No login, no proxies.
- **[Website Screenshot & Change Monitor: Full Page, Element, Diff](website-screenshot-change-monitor/)** — Screenshots of many URLs in one run: full page or one element by CSS selector; PNG, JPEG, WebP or PDF; desktop, tablet, phone or several devices per run; locale and time zone; cookie banners hidden. Each page is compared with its previous capture: change in percent plus a red diff image.
- **[Travel Affiliate Link Checker: Booking, GYG, Viator, Klook IDs](travel-affiliate-link-checker/)** — Affiliate link audit for travel blogs. Crawls your site and lists every Booking.com, GetYourGuide, Viator, Klook, 12Go, Stay22, Travelpayouts, Agoda, Trip.com and Amazon link with its affiliate ID: links without an ID, links with someone else's ID, broken links, missing rel=sponsored.

### Developer ecosystems

- **[HuggingFace Scraper: Hugging Face Models, Datasets & Spaces](huggingface-hub-scraper/)** — HuggingFace Hub scraper. Search Hugging Face models, datasets and Spaces by name, author, task, library, license, language and tags. One row per repository: downloads, likes, trending, license, base model, parameters, architecture, files, storage, inference status. Official Hub API, no key.
- **[npm & PyPI Scraper: Package Downloads, Stats & Dependencies](package-registry-scraper/)** — npm and PyPI package scraper. Look up npm or PyPI packages by name or search npm by keyword. One row per package: latest version, license, weekly and monthly download stats, dependencies, maintainers with emails, repository, deprecation, size, types, release dates. Official registry APIs, no key.
- **[VSCode Extensions Scraper: Marketplace Installs & Ratings](vscode-extensions-scraper/)** — VSCode extension scraper for the Visual Studio Marketplace. Search VS Code extensions by keyword, publisher, category or tag. One row per extension: installs, downloads, ratings, trending, latest version, platforms, dependencies, repository, publisher, VSIX link. Official gallery API, no key.
- **[Firefox Addons Scraper: Extension Users, Ratings, Permissions](firefox-addons-scraper/)** — Firefox addons and extensions scraper for addons.mozilla.org (AMO). Search by keyword, category, tag, author or type. One row per add-on: daily users, weekly downloads, ratings, Recommended badge, latest version, permissions, license, XPI link, authors, optional reviews. Official AMO API, no key.
- **[Microsoft Edge Addons Scraper: Extension Installs & Ratings](edge-addons-scraper/)** — Edge addons and extensions scraper. Search the Microsoft Edge Add-ons store by keyword, category or type, or look up extensions by link. One row per add-on: active installs, rating, developer, version, update date, manifest permissions, languages, privacy disclosures, Featured badge. No key.
- **[Artifact Hub Scraper: Helm Charts, Operators & K8s Packages](artifact-hub-scraper/)** — ArtifactHub scraper. Search Artifact Hub, the CNCF catalogue of 20,000+ Helm charts, OLM operators, Kyverno, Gatekeeper and OPA policies, Falco rules, Tekton tasks. One row per package: stars, version, vulnerabilities by severity, license, maintainers, images, dependencies, publisher. No key.
- **[Atlassian Marketplace Scraper: Jira & Confluence Apps](atlassian-marketplace-scraper/)** — Search the Atlassian Marketplace, 8,900+ apps and plugins for Jira, Confluence, Bitbucket and Compass, by keyword, product, hosting, price or category. One row per app: installs, downloads, rating, reviews, pricing tiers, vendor, Cloud Fortified, versions, links. Official REST API, no key.
- **[Dev.to Scraper: DevTo Articles, Authors, Reactions & Comments](devto-articles-scraper/)** — Dev.to (devto) articles scraper. Collect Dev.to posts by tag, author, top or rising feed, or by URL. One row per article: title, tags, reactions, comments count, reading time, author with Twitter, GitHub and website, optional full text, comments and author profile. Official Forem API, no key.

### Science, government and public records

- **[ClinicalTrials.gov Scraper: Clinical Trials, Sites & Contacts](clinical-trials-scraper/)** — Clinical trials scraper for ClinicalTrials.gov. Search by condition, drug, sponsor, location, phase and status. One row per study: title, status, phase, sponsor, enrollment, dates, eligibility, outcomes, every study site with coordinates and recruitment contacts. Official API, no login, no proxies.
- **[Grants.gov Scraper: Federal Grant Opportunities, Deadlines](grants-gov-scraper/)** — Grants.gov scraper for US federal grant opportunities. Search by keyword, agency, category, eligibility, ALN and status. One row per funding opportunity: deadline, award ceiling and floor, total funding, eligible applicants, contact email and phone, attachments. Closing-soon filter. Official API.
- **[Open Payments Scraper: Sunshine Act Pharma Payments to Doctors](cms-open-payments-scraper/)** — CMS Open Payments (Sunshine Act) scraper: payments from drug and device companies to US physicians, nurse practitioners and hospitals. Filter by doctor name, NPI, state, specialty, company, product or payment type, 2019-2025. One row per payment: recipient, payer, amount, date. Official API.
- **[ORCID Researchers Scraper: Academic Profiles & Affiliations](orcid-researchers-scraper/)** — Find researchers in the ORCID registry of 20M+ scientists by name, institution, keyword, email domain, ROR id or DOI. One row per ORCID iD: current employer and role, employment and education history, works, fundings, keywords, websites, public emails, Scopus and ResearcherID ids. No API key.
- **[Internet Archive & Wayback Machine Scraper: Books, Snapshots](internet-archive-scraper/)** — Internet Archive and Wayback Machine scraper. Search archive.org for books, films, music, software and images with metadata and direct download links, or list Wayback Machine snapshots of any URL or domain through the CDX API with date filters. Public APIs, no login, no browser, no proxies.
- **[ISBN Lookup & Book Scraper: Open Library Metadata, Covers](book-metadata-scraper/)** — Bulk ISBN lookup and book metadata scraper. Search books by title, author, subject, publisher, language and year or look up ISBNs in bulk. One row per book: authors, publishers, year, pages, ISBNs, subjects, ratings, cover, description, Goodreads and OCLC ids. Official Open Library API, no key.

## How they work

Each tool is an Apify Actor: a small program that runs in the cloud, takes a form or JSON as input and saves rows to a dataset you can download or fetch through the API. Many of them keep state between runs (only new items, price changes, screenshot diffs), so they fit scheduled monitoring. Several also answer plain HTTP requests through a server interface, so a form or a CRM can call them in real time. The tools chain: the output dataset of one is a valid input of the next.

Independent tools by one developer. Not affiliated with any of the data sources; data belongs to its owners.
