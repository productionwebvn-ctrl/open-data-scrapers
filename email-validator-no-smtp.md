---
layout: default
title: "Email Validator & Verifier: Syntax, MX, Disposable, Typo Check"
description: "Bulk email validator and list cleaner without SMTP: syntax, domain and mail-server (MX) checks, 120,000+ disposable domains, role addresses, free providers, typo suggestions, a 0-100 score. Checks a pasted list or the dataset of another Actor. A fast, cheap first pass before paid verification."
permalink: /email-validator-no-smtp/
store_url: https://apify.com/best_celerytop/email-validator-no-smtp?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=email-validator-no-smtp
related:
  - title: "Website Contact Finder & Email Extractor: Phones, Socials"
    url: /website-contact-finder/
  - title: "Domain Availability Checker, WHOIS & DNS: Age, Expiry, DKIM"
    url: /domain-whois-dns-lookup/
shot: /assets/img/shots/email-validator-no-smtp.png
shot_caption: "Output of the example task: a valid address, a role address and a disposable one, each with the reason, mail server and a 0-100 score."
n8n:
  file: /n8n/contacts-to-verified-emails.json
  text: "Company websites in, verified emails out: the Website Contact Finder collects the addresses and this Actor scores them."
---

Clean an email list in seconds. The Actor checks every address for syntax errors, a domain that cannot receive mail, disposable providers, role addresses and common typos, and gives each one a clear verdict: `valid`, `risky`, `invalid` or `unknown`, plus a 0–100 deliverability score. Paste a list, or point it at the dataset of another Actor (a contact finder, a Google Maps scraper, a form export) and get the verdicts joined to the original rows.

It never contacts a mailbox. That makes it fast, cheap and safe for your sender reputation, and a good first pass before you spend verification credits on the addresses that survive.

No login, no browser, no proxies, no API keys.

## What it checks

| Check | What it catches |
|---|---|
| Syntax | Missing or doubled `@`, illegal characters, misplaced dots, impossible domains, unknown top-level domains |
| Domain | Domains that do not exist |
| Mail server | Domains with no mail server, and domains that publicly refuse all mail |
| Disposable | More than 120,000 throwaway domains such as mailinator.com, including their subdomains |
| Role address | Shared mailboxes such as `info@`, `sales@`, `support@`, `noreply@` |
| Free provider | Gmail, Outlook, Yahoo and more than 80 other consumer mailbox domains |
| Typos | `gmial.com`, `hotmial.com`, `gmail.con` and similar, with a suggested correction |
| Plus tags | Addresses such as `jane+news@example.com` |

## Input

| Field | Type | Description |
|---|---|---|
| `emails` | array | Addresses to check. One per line, or lists pasted with commas or semicolons. `Jane Doe <jane@example.com>` and `mailto:` links are accepted. Optional when an input dataset is given. |
| `inputDataset` | string | A dataset to read addresses from, typically the dataset of another Actor's run. Pick it in the form or pass its id. |
| `emailField` | string | The field of each dataset item that holds the address: `email`, `emails` (arrays are read element by element) or a dot path such as `contact.email`. Default `email`. |
| `keepSourceFields` | boolean | With an input dataset: copy the original item into `source` of every result row. Default `true`. |
| `checkDns` | boolean | Look up the domain and its mail server. Default `true`. Switch off for a syntax-only check. |
| `removeDuplicates` | boolean | Check each address once. Default `true`. |
| `maxItems` | integer | Maximum number of addresses checked in one run. Default `10000`. |

### Example input

From another Actor's dataset (here a contact finder that returns an `emails` array per website):

Example input:

```json
{
    "emails": ["jane.doe@gmail.com", "info@wikipedia.org", "test@mailinator.com", "user@gmial.com", "broken@@example"]
}
```

## Example output

```json
{
    "email": "test@mailinator.com",
    "input": "test@mailinator.com",
    "status": "risky",
    "reason": "disposable_address",
    "detail": null,
    "syntaxValid": true,
    "domain": "mailinator.com",
    "domainExists": true,
    "hasMx": true,
    "mxHost": "mail.mailinator.com",
    "emailProvider": "Other",
    "isDisposable": true,
    "isRoleAddress": false,
    "isFreeProvider": false,
    "hasPlusTag": false,
    "didYouMean": null,
    "mailboxChecked": false,
    "score": 10,
    "risk": "high"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server. Programmatic access uses your own Apify API token; the data sources themselves need no keys.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Why is a real address marked `risky`?**
`risky` is a flag, not a verdict of failure. Role addresses and typo look-alikes often work; the flag tells you to decide whether you want them in your list.

**How is this different from an SMTP verifier?**
SMTP verifiers ask the recipient's mail server whether a mailbox exists. That is slower, costs more, is blocked or faked by many providers, and can harm the reputation of the sending address. This Actor removes the addresses that are certainly bad without any of that.

**Can I check a list from another Actor?**
Yes. Set `inputDataset` to that run's dataset (and `emailField` to the field that holds the address, `emails` for a list of addresses per row). Each result row keeps the original item in `source`, so you can join the verdicts back to the companies or leads. Pasting the addresses into `emails` through the API or an integration works too.

**How do I validate a list of email addresses without sending emails?**
Paste the list and run. Each address is checked for syntax, an existing domain, a working mail server, disposable providers, role mailboxes and typos, with a clear status per row.

**How can I detect disposable or temporary email addresses?**
The Actor matches every domain against a list of more than 120,000 disposable domains and their subdomains and marks those addresses as `risky`.

**Is this an email verifier or an email validator?**
A validator. It removes addresses that are certainly bad without contacting any mailbox. For mailbox-level confirmation, run the survivors through an SMTP verifier afterwards.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

