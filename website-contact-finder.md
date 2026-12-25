---
layout: default
title: "Website Contact Finder & Email Extractor: Phones, Socials"
description: "Website email extractor and contact finder. Give it company websites, get one row per company: emails checked for a working mail server, validated phone numbers, LinkedIn, Facebook, Instagram and other social profiles, address and VAT ID. Free for now (platform usage only)."
permalink: /website-contact-finder/
store_url: https://apify.com/best_celerytop/website-contact-finder?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=website-contact-finder
related:
  - title: "Email Validator & Verifier: Syntax, MX, Disposable, Typo Check"
    url: /email-validator-no-smtp/
  - title: "Domain Availability Checker, WHOIS & DNS: Age, Expiry, DKIM"
    url: /domain-whois-dns-lookup/
  - title: "Company Research Report by Domain: Jobs, Contacts, News, Apps"
    url: /company-research-report/
shot: /assets/img/shots/website-contact-finder.png
shot_caption: "Output of a real run on 4 company websites: one row per site with the primary email checked for a working mail server, address, VAT ID, social profiles and detected technologies."
n8n:
  file: /n8n/contacts-to-verified-emails.json
  text: "Company websites in, verified emails out: this Actor finds the contacts, the Email Validator scores every address, a filter keeps the good ones."
---

Paste a list of company websites and get one clean row per company: email addresses checked for a working mail server, validated phone numbers, social profiles, postal address and VAT ID. The Actor reads the home page and the pages where businesses actually put their contact details (contact, imprint, about, and the terms or privacy page when nothing else has an address).

## What you can do with it

- **Primary email**: the address to write to first, chosen from everything found: on the company's own domain, a general mailbox such as `info@` or `hello@`, able to receive mail.
- **All emails**, each with the page it was found on, how it was found (mailto link, structured data, protected or encoded text, page script), how it relates to the company (own domain, related domain, free mailbox, other domain), whether it is a general or a personal-looking mailbox, whether its domain can receive mail, and a `confidence` rating (`high`, `medium`, `low`) with the score behind it.
- **Phone numbers** validated and written in international format (`+442074861111`), with country and type (mobile, landline, toll-free).
- **Social profiles**: LinkedIn, Facebook, Instagram, X, YouTube, TikTok, Pinterest, GitHub, WhatsApp, Telegram, Threads, XING, Bluesky, Tripadvisor.
- **Company details** when the site publishes them: name, postal address, country, EU VAT ID, opening hours, contact page and contact form address.

## Input

| Field | Type | Description |
|---|---|---|
| `websites` | array | Domains or URLs. Duplicates are removed. |
| `maxPagesPerWebsite` | integer | Pages read per website, default `5`. Does not change the price. |
| `verifyEmails` | boolean | Check the mail server of every address. Default `true`. |
| `defaultCountry` | string | Country code for phone numbers without a prefix. Detected automatically when empty. |
| `respectRobotsTxt` | boolean | Skip websites and pages closed in robots.txt. Default `true`. |
| `onlyWithContacts` | boolean | Leave out rows of websites without contacts. Default `false`. |
| `maxConcurrency` | integer | Websites scanned in parallel, default `10`. |

Example input:

```json
{
    "websites": ["comptoirlibanais.com", "https://www.restaurant-louis.de/", "cafeecco.com.au"],
    "maxPagesPerWebsite": 5
}
```

## Example output

```json
{
    "website": "comptoirlibanais.com",
    "domain": "comptoirlibanais.com",
    "status": "contacts found",
    "companyName": "Comptoir Libanais",
    "primaryEmail": "hello@comptoirlibanais.com",
    "primaryEmailCanReceiveMail": true,
    "emailList": "hello@comptoirlibanais.com, marketing@comptoirgroup.com",
    "emails": [
        {
            "email": "hello@comptoirlibanais.com",
            "kind": "general",
            "relation": "own domain",
            "ownDomain": true,
            "canReceiveMail": true,
            "emailProvider": "Google Workspace",
            "freeProvider": false,
            "disposable": false,
            "foundOn": "https://www.comptoirlibanais.com/contact",
            "foundAs": "mailto link",
            "score": 100,
            "confidence": "high"
        }
    ],
    "primaryPhone": "+442074861111",
    "phoneList": "+442074861111",
    "phones": [
        { "number": "+442074861111", "international": "+44 20 7486 1111", "country": "GB", "type": "fixed line", "foundOn": "https://www.comptoirlibanais.com/contact", "foundAs": "tel link" }
    ],
    "socials": { "instagram": "https://www.instagram.com/comptoirlibanais", "facebook": "https://www.facebook.com/comptoirlibanais" },
    "address": null,
    "country": "GB",
    "vatId": null,
    "contactPageUrl": "https://www.comptoirlibanais.com/contact",
    "contactFormUrl": null,
    "technologies": ["Shopify", "Google Tag Manager", "Klaviyo", "Google Fonts"],
    "generator": null,
    "finalUrl": "https://www.comptoirlibanais.com/",
    "pagesRead": 4,
    "scannedAt": "2026-11-09T10:40:00.000Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server. Programmatic access uses your own Apify API token; the data sources themselves need no keys.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I start from company names instead of websites?**
Not yet. Use any search or maps Actor to get the websites, then pass them here.

**Why is `primaryEmail` empty although `emails` has entries?**
The only addresses found were technical ones (`privacy@`, `noreply@`), belonged to another company, or their domain cannot receive mail. They are still listed so you can judge for yourself.

**How do I extract email addresses from a list of websites?**
Paste the domains or URLs into the input. The Actor reads each site's contact, about and imprint pages and returns the emails, phone numbers and social links of every company as one row, ready to export to CSV, Excel or JSON.

**Is there an email finder that works without an API key?**

**Does it find email addresses hidden by JavaScript or encoding?**
Yes, without running a browser. It decodes Cloudflare protection, ROT13, addresses built by scripts from pieces, base64 and URL encoding, attribute pairs and spelled-out `at` / `dot`. Each address says how it was found in `foundAs`.

**Does it verify that the email addresses work?**
It checks the syntax and that the domain has a working mail server. It never sends a message, so it is safe for your sender reputation.

**Something is missing or wrong?**
Open an issue on the Issues tab with the website address. Missed contacts on a specific site are the most useful reports.

