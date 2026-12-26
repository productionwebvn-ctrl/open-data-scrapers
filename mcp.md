---
layout: default
title: "Use the 26 scrapers from Claude, Cursor and other AI agents (MCP)"
description: "Ready-made Apify MCP server configs: one line per Actor or all 26 at once. Your agent gets the Actors as tools with the same input fields as the form."
permalink: /mcp/
store_url: https://apify.com/best_celerytop?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=mcp
store_label: "Browse the Actors on Apify"
---

Every Actor in this catalog can be a tool inside an AI agent. The Apify MCP server (`https://mcp.apify.com`) exposes the Actors you name in the `tools` parameter; each becomes a tool called `best_celerytop--<actor-name>` with the same input fields as the Actor form. The agent runs it, waits for the result and reads the dataset. Nothing to install: it is a remote server.

## 1. Pick the tools

Name the Actors you want in the URL, comma-separated. The parameter replaces the default tool set, so add `actors,docs` if you also want the agent to search the whole Apify Store.

**All 26 tools of this catalog:**

```
https://mcp.apify.com?tools=best_celerytop/website-contact-finder,best_celerytop/remote-jobs-aggregator,best_celerytop/company-jobs-tracker,best_celerytop/domain-whois-dns-lookup,best_celerytop/email-validator-no-smtp,best_celerytop/internet-archive-scraper,best_celerytop/grants-gov-scraper,best_celerytop/huggingface-hub-scraper,best_celerytop/clinical-trials-scraper,best_celerytop/orcid-researchers-scraper,best_celerytop/package-registry-scraper,best_celerytop/vscode-extensions-scraper,best_celerytop/devto-articles-scraper,best_celerytop/firefox-addons-scraper,best_celerytop/artifact-hub-scraper,best_celerytop/cms-open-payments-scraper,best_celerytop/edge-addons-scraper,best_celerytop/travel-affiliate-link-checker,best_celerytop/tiki-vn-products-reviews-scraper,best_celerytop/book-metadata-scraper,best_celerytop/website-screenshot-change-monitor,best_celerytop/google-news-keyword-monitor,best_celerytop/shopify-woocommerce-products-scraper,best_celerytop/app-store-google-play-reviews-scraper,best_celerytop/company-research-report,best_celerytop/atlassian-marketplace-scraper
```

**A focused set for sales research (contacts, email checks, domains, hiring, news, company report):**

```
https://mcp.apify.com?tools=best_celerytop/website-contact-finder,best_celerytop/email-validator-no-smtp,best_celerytop/domain-whois-dns-lookup,best_celerytop/company-jobs-tracker,best_celerytop/google-news-keyword-monitor,best_celerytop/company-research-report
```

**Public records and research (grants, trials, payments, ORCID, archive):**

```
https://mcp.apify.com?tools=best_celerytop/grants-gov-scraper,best_celerytop/clinical-trials-scraper,best_celerytop/cms-open-payments-scraper,best_celerytop/orcid-researchers-scraper,best_celerytop/internet-archive-scraper,best_celerytop/book-metadata-scraper
```

## 2. Add the server to your client

The generic MCP JSON works for Claude Desktop, Cursor and most clients that accept remote servers. With the `Authorization` header the agent uses your Apify API token (Console → Settings → Integrations); without the header the client opens a browser window once so you can sign in to Apify and approve access (OAuth).

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=best_celerytop/company-jobs-tracker,best_celerytop/website-contact-finder",
      "headers": { "Authorization": "Bearer <APIFY_TOKEN>" }
    }
  }
}
```

Apify also ships a configurator and a CLI (`apify mcp install cursor` and similar) that write this file for you; see the [Apify MCP documentation](https://docs.apify.com/platform/integrations/mcp).

## 2b. Ready-made files

Download a config and drop it into your client (replace the token placeholder):

- [all-26.json](../mcp/all-26.json) — all 26 Actors plus Apify Store search and docs (Claude Desktop, Claude Code, Cursor, Windsurf); [VS Code variant](../mcp/all-26.vscode.json)
- [sales-and-research.json](../mcp/sales-and-research.json) — contacts, email validation, domains, jobs, news, company report, shops, app reviews, screenshots, affiliate links; [VS Code variant](../mcp/sales-and-research.vscode.json)
- [public-data.json](../mcp/public-data.json) — Grants.gov, ClinicalTrials.gov, CMS Open Payments, ORCID, Internet Archive, books, Dev.to; [VS Code variant](../mcp/public-data.vscode.json)
- [developer-ecosystems.json](../mcp/developer-ecosystems.json) — Hugging Face, npm/PyPI, VS Code, Firefox, Edge, Artifact Hub, Atlassian; [VS Code variant](../mcp/developer-ecosystems.vscode.json)

Where the file goes: Claude Desktop → claude_desktop_config.json; Claude Code → `.mcp.json` in the project or `claude mcp add --transport http apify "<url>" --header "Authorization: Bearer <token>"`; Cursor → `.cursor/mcp.json`; VS Code → `.vscode/mcp.json` (the VS Code variant asks for the token once and stores it securely). See the [folder with all files](../mcp/README.md).

## 3. What the agent sees

- One tool per Actor, named `best_celerytop--<actor-name>`, with the Actor description and every input field (required fields marked, example values from the form).
- Helper tools for the run: get the run status, read dataset items, read a key-value store record, abort a run.
- Results come back as rows with the same field names as the CSV download, so an agent can filter or summarise them directly.

## 4. Costs and limits

The Actors are free to run at the moment; the runs use your own Apify account and its compute. The MCP server is rate-limited to 20 requests per second per user. Without a token or sign-in the server only answers discovery questions (search, Actor details, docs); running an Actor needs your account.

## Per-Actor configs

Each Actor page has its own one-tool config at the bottom. The full list:

- [Website Contact Finder & Email Extractor: Phones, Socials](website-contact-finder/#use-with-ai-agents)
- [Remote Jobs Aggregator: RemoteOK, WeWorkRemotely, Himalayas](remote-jobs-aggregator/#use-with-ai-agents)
- [Career Site Jobs Scraper: Workday, Greenhouse, Lever, Ashby](company-jobs-tracker/#use-with-ai-agents)
- [Domain Availability Checker, WHOIS & DNS: Age, Expiry, DKIM](domain-whois-dns-lookup/#use-with-ai-agents)
- [Email Validator & Verifier: Syntax, MX, Disposable, Typo Check](email-validator-no-smtp/#use-with-ai-agents)
- [Internet Archive & Wayback Machine Scraper: Books, Snapshots](internet-archive-scraper/#use-with-ai-agents)
- [Grants.gov Scraper: Federal Grant Opportunities, Deadlines](grants-gov-scraper/#use-with-ai-agents)
- [HuggingFace Scraper: Hugging Face Models, Datasets & Spaces](huggingface-hub-scraper/#use-with-ai-agents)
- [ClinicalTrials.gov Scraper: Clinical Trials, Sites & Contacts](clinical-trials-scraper/#use-with-ai-agents)
- [ORCID Researchers Scraper: Academic Profiles & Affiliations](orcid-researchers-scraper/#use-with-ai-agents)
- [npm & PyPI Scraper: Package Downloads, Stats & Dependencies](package-registry-scraper/#use-with-ai-agents)
- [VSCode Extensions Scraper: Marketplace Installs & Ratings](vscode-extensions-scraper/#use-with-ai-agents)
- [Dev.to Scraper: DevTo Articles, Authors, Reactions & Comments](devto-articles-scraper/#use-with-ai-agents)
- [Firefox Addons Scraper: Extension Users, Ratings, Permissions](firefox-addons-scraper/#use-with-ai-agents)
- [Artifact Hub Scraper: Helm Charts, Operators & K8s Packages](artifact-hub-scraper/#use-with-ai-agents)
- [Open Payments Scraper: Sunshine Act Pharma Payments to Doctors](cms-open-payments-scraper/#use-with-ai-agents)
- [Microsoft Edge Addons Scraper: Extension Installs & Ratings](edge-addons-scraper/#use-with-ai-agents)
- [Travel Affiliate Link Checker: Booking, GYG, Viator, Klook IDs](travel-affiliate-link-checker/#use-with-ai-agents)
- [Tiki.vn Scraper: Tiki Products, Prices & Reviews (Vietnam)](tiki-vn-products-reviews-scraper/#use-with-ai-agents)
- [ISBN Lookup & Book Scraper: Open Library Metadata, Covers](book-metadata-scraper/#use-with-ai-agents)
- [Website Screenshot & Change Monitor: Full Page, Element, Diff](website-screenshot-change-monitor/#use-with-ai-agents)
- [Google News Monitor: Brand Alerts, Publisher Links & Text](google-news-keyword-monitor/#use-with-ai-agents)
- [Shopify & WooCommerce Products Scraper with Price Tracking](shopify-woocommerce-products-scraper/#use-with-ai-agents)
- [App Store & Google Play Scraper: Reviews, Charts, Search](app-store-google-play-reviews-scraper/#use-with-ai-agents)
- [Company Research Report by Domain: Jobs, Contacts, News, Apps](company-research-report/#use-with-ai-agents)
- [Atlassian Marketplace Scraper: Jira & Confluence Apps](atlassian-marketplace-scraper/#use-with-ai-agents)

Questions or an agent that behaves oddly with one of these tools: open an issue on the Actor page on Apify.