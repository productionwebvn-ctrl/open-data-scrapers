---
layout: default
title: "Domain Availability Checker, WHOIS & DNS: Age, Expiry, DKIM"
description: "Domain availability checker, bulk WHOIS lookup and DNS checker in one. Test name ideas across many zones and keep the free ones, or check domain age, expiry, registrar and status over RDAP (the successor of WHOIS), plus MX, email provider, SPF, DMARC and DKIM. No API key."
permalink: /domain-whois-dns-lookup/
---

# Domain Availability Checker, WHOIS & DNS: Age, Expiry, DKIM

Domain availability checker, bulk WHOIS lookup and DNS checker in one. Test name ideas across many zones and keep the free ones, or check domain age, expiry, registrar and status over RDAP (the successor of WHOIS), plus MX, email provider, SPF, DMARC and DKIM. No API key.

<p><a class="btn" href="https://apify.com/best_celerytop/domain-whois-dns-lookup?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=domain-whois-dns-lookup" rel="noopener">Open in Apify Store (free to run)</a></p>

One Actor for three jobs. Test brand or project name ideas across many zones (.com, .io, .ai, .dev and any other TLD) and keep only the names that are free. Check a list of domains for registration data from RDAP, the registries' official successor of WHOIS: age, expiry, registrar, status, nameservers. And read each domain's DNS and email setup: MX, email provider, SPF, DMARC and the DKIM selectors in use.

No login, no browser, no proxies, no API keys.

## What you can do with it

- **Find a free domain name** – enter name ideas and zones, switch on "Save only available names", and get the free combinations as rows. Taken names cost you nothing.
- **Qualify companies** – see how old a company's domain is, whether it has a working website and mailbox, and whether it runs on Google Workspace or Microsoft 365.
- **Check email deliverability** – find domains without MX, SPF, DMARC or DKIM before you send to them, or audit your own domains and see which sending services (Google, Microsoft, SendGrid, Mailchimp, Postmark and others) have DKIM keys published.
- **Monitor expirations** – schedule a run over your portfolio or your clients' domains and act on `daysUntilExpiry`.
- **Spot risky domains** – a domain registered last week with no website is a common fraud and phishing signal.

## Input

| Field | Type | Description |
|---|---|---|
| `domains` | array | Domains to check. URLs (`https://www.example.com/page`) and email addresses (`jane@example.com`) are accepted and reduced to `example.com`. Duplicates are removed. |
| `names` | array | Name ideas to test, for example `brightpath` or `Nimbus Cloud` (spaces become hyphens). Each name is combined with every zone in `tlds`. |
| `tlds` | array | Zones for the name ideas. Default `com, net, org, io, co, ai, app, dev`; any TLD works, including `co.uk`. |
| `onlyAvailable` | boolean | Save only available and likely available domains. Taken names are counted in the run summary but not saved. Default `false`. |
| `includeRegistration` | boolean | Registration data over RDAP. Default `true`. |
| `includeDns` | boolean | DNS records, email setup and DKIM selectors. Default `true`. |
| `dkimSelectors` | array | DKIM selectors to test. The default list covers about 40 selectors of the common mailbox and sending services; clear it to skip DKIM. |
| `maxItems` | integer | Maximum number of domains checked in one run, name ideas x zones included. Default `1000`. |

### Example input

Domain check:



Availability check, free names only:

Example input:

```json
{
    "domains": ["apify.com", "https://www.wikipedia.org", "sales@stripe.com", "my-new-brand-idea.com"]
}
```

## Example output

```json
{
    "domain": "apify.com",
    "tld": "com",
    "availability": "registered",
    "rdapSupported": true,
    "registrar": "Amazon Registrar, Inc.",
    "registrarIanaId": "468",
    "createdAt": "2009-06-02T17:14:10.000Z",
    "updatedAt": "2026-05-16T16:53:04.000Z",
    "expiresAt": "2035-06-02T17:14:10.000Z",
    "domainAgeDays": 6368,
    "daysUntilExpiry": 3127,
    "statuses": ["client transfer prohibited"],
    "nameservers": ["ns-1225.awsdns-25.org", "ns-1928.awsdns-49.co.uk"],
    "dnssec": true,
    "rdapError": null,
    "dnsExists": true,
    "aRecords": ["3.160.150.21"],
    "aaaaRecords": [],
    "mxRecords": ["1 aspmx.l.google.com", "5 alt1.aspmx.l.google.com"],
    "nsRecords": ["ns-1225.awsdns-25.org", "ns-1928.awsdns-49.co.uk"],
    "hasWebsite": true,
    "hasEmail": true,
    "emailProvider": "Google Workspace",
    "spfRecord": "v=spf1 include:_spf.google.com ~all",
    "dmarcRecord": "v=DMARC1; p=reject; rua=mailto:dmarc@example.com",
    "dmarcPolicy": "reject",
    "hasDkim": true,
    "dkimSelectors": ["google"],
    "dkimServices": ["Google Workspace"],
    "dnsError": null,
    "checkedAt": "2026-11-09T05:30:00.000Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Is this the same as WHOIS?**
It returns the same registration facts. RDAP is the protocol that ICANN introduced to replace WHOIS, and it answers in a structured format instead of free text.

**Why is the registrant's name missing?**
Most registries redact it for privacy, and this Actor does not collect contact data at all.

**Can I run it on a schedule?**
Yes. Use Apify Schedules to re-check your list daily or weekly and compare `daysUntilExpiry` or `availability` between runs.

**How do I check the age of a domain in bulk?**
Paste the domains and run. Every row carries `createdAt` and `domainAgeDays` from the registry's RDAP record.

**How can I find the expiry date of many domains at once?**
The same run returns `expiresAt` and `daysUntilExpiry` for every domain whose registry publishes them.

**How do I check SPF and DMARC records for a list of domains?**
Keep `includeDns` on. Each row shows `spfRecord`, `dmarcRecord`, `dmarcPolicy`, the MX records and the detected email provider.

**How do I check whether a domain name is available in several TLDs at once?**
Put the names in `names`, the zones in `tlds` and switch on `onlyAvailable`. Each free combination becomes one row with its `availability` value; `likely available` marks zones whose registry has no RDAP and where only DNS could be checked.

**How do I check DKIM for a domain?**
Keep `includeDns` on. `hasDkim`, `dkimSelectors` and `dkimServices` show which of the tested selectors publish a key and which sending services they belong to.

**Can I use it from n8n or an AI agent?**
Yes. Pass the domains in through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
