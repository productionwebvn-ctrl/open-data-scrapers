---
layout: default
title: "Open Payments Scraper: Sunshine Act Pharma Payments to Doctors"
description: "CMS Open Payments (Sunshine Act) scraper: payments from drug and device companies to US physicians, nurse practitioners and hospitals. Filter by doctor name, NPI, state, specialty, company, product or payment type, 2019-2025. One row per payment: recipient, payer, amount, date. Official API."
permalink: /cms-open-payments-scraper/
---

# Open Payments Scraper: Sunshine Act Pharma Payments to Doctors

CMS Open Payments (Sunshine Act) scraper: payments from drug and device companies to US physicians, nurse practitioners and hospitals. Filter by doctor name, NPI, state, specialty, company, product or payment type, 2019-2025. One row per payment: recipient, payer, amount, date. Official API.

<p><a class="btn" href="https://apify.com/best_celerytop/cms-open-payments-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=cms-open-payments-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Pull payment records from [CMS Open Payments](https://openpaymentsdata.cms.gov), the US federal database (Physician Payments Sunshine Act) of money and gifts that drug, biological and medical device companies give to physicians, nurse practitioners, physician assistants and teaching hospitals. Filter by recipient name, NPI, state, city, specialty, teaching hospital, paying company, product or nature of payment, for any program year from 2019 to 2025, and get one clean row per payment: recipient with specialty and address, paying company, amount, date, form and nature of payment, travel details, the drugs or devices the payment relates to, dispute status and the recipient's CMS profile link.

The Actor uses the official Open Payments datastore API. No login, no browser, no proxies, no API key.

## What you can do with it

- **Transparency and compliance analysis**: which companies pay physicians in a state or specialty, and for what (consulting, speaking, research), straight from the public Open Payments record.
- **Compliance and due diligence**: every payment a physician, practice or hospital received, by NPI or name, across years.
- **Journalism and research**: payments tied to a drug or device, top-paid specialties, a company's spending footprint.
- **Conflict-of-interest checks**: consulting fees, honoraria and speaker fees received by authors, speakers or advisors, as disclosed by the paying companies.
- **Patient transparency tools**: feed physician payment summaries into your own app.

## Input

| Field | Type | Description |
|---|---|---|
| `programYears` | array | Years to search, `2019` to `2025`. Default `["2024"]`. |
| `lastName`, `firstName` | string | Exact recipient names as registered with CMS. |
| `npis` | array | Recipient NPI numbers. |
| `states` | array | Recipient practice states, two-letter codes. |
| `city` | string | Part of the practice city. |
| `specialty` | string | Part of the primary specialty. |
| `teachingHospital` | string | Part of a teaching hospital name. |
| `manufacturer` | string | Part of the paying company's name. |
| `product` | string | Part of a related drug or device name. |
| `natureOfPayment` | string | Part of the nature of payment, for example `Consulting Fee`. |
| `minAmount` | integer | Skip payments below this amount. |
| `dateFrom`, `dateTo` | string | Payment date range, `YYYY-MM-DD`. |
| `maxItems` | integer | Maximum number of payments saved. Default `1000`. |

Name, NPI and state filters are exact; the other text filters match anywhere in the field, case-insensitively.

### Example input

Example input:

```json
{
    "programYears": ["2024", "2023"],
    "states": ["NY", "NJ"],
    "specialty": "Cardiovascular",
    "natureOfPayment": "Consulting Fee",
    "minAmount": 1000,
    "maxItems": 5000
}
```

## Example output

```json
{
    "recordId": "1114352831",
    "programYear": 2024,
    "recipientType": "Covered Recipient Physician",
    "recipientProfileId": "123456",
    "recipientNpi": "1234567890",
    "recipientFirstName": "JOHN",
    "recipientMiddleName": null,
    "recipientLastName": "SMITH",
    "recipientNameSuffix": null,
    "recipientName": "JOHN SMITH",
    "teachingHospital": null,
    "teachingHospitalCcn": null,
    "recipientAddress": "100 MAIN ST, STE 200",
    "recipientCity": "NEW YORK",
    "recipientState": "NY",
    "recipientZip": "10001",
    "recipientCountry": "United States",
    "recipientPrimaryTypes": ["Medical Doctor"],
    "recipientSpecialties": ["Allopathic & Osteopathic Physicians|Internal Medicine|Cardiovascular Disease"],
    "recipientLicenseStates": ["NY"],
    "recipientProfileUrl": "https://openpaymentsdata.cms.gov/physician/123456",
    "manufacturerId": "100000000123",
    "manufacturer": "PFIZER INC.",
    "manufacturerState": "NY",
    "manufacturerCountry": "United States",
    "submittingManufacturer": "PFIZER INC.",
    "amountUsd": 2500,
    "paymentDate": "2024-05-14",
    "paymentsIncluded": 1,
    "formOfPayment": "Cash or cash equivalent",
    "natureOfPayment": "Consulting Fee",
    "travelCity": null,
    "travelState": null,
    "travelCountry": null,
    "physicianOwnership": "No",
    "thirdPartyRecipient": "No",
    "thirdPartyName": null,
    "charity": "No",
    "contextualInformation": null,
    "disputeStatus": "No",
    "relatedProduct": "Yes",
    "products": [
        { "name": "ELIQUIS", "type": "Drug", "category": "Cardiovascular", "covered": "Covered", "ndc": "0003-0894-21", "pdi": null }
    ],
    "changeType": "UNCHANGED",
    "publicationDate": "2025-06-30",
    "scrapedAt": "2026-11-15T10:00:00.000Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I get every payment a doctor received?**
Yes, give the NPI (most precise) or last and first name, and list all years in `programYears`.

**Why are there several rows for the same doctor and company on one day?**
CMS publishes each reported payment separately; `paymentsIncluded` tells how many payments one row aggregates.

**How do I find out how much a doctor received from pharmaceutical companies?**
Enter the doctor's last and first name or NPI and list the program years. Every payment comes back with the company, amount, date, nature of payment and related products.

**Is CMS Open Payments data free to use?**
Yes. Open Payments is public data published by CMS under the Sunshine Act. The Actor reads it through the official API.

**Can I export Open Payments data to Excel?**
Yes. The run's dataset downloads as Excel, CSV or JSON.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
