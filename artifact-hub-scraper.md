---
layout: default
title: "Artifact Hub Scraper: Helm Charts, Operators & K8s Packages"
description: "ArtifactHub scraper. Search Artifact Hub, the CNCF catalogue of 20,000+ Helm charts, OLM operators, Kyverno, Gatekeeper and OPA policies, Falco rules, Tekton tasks. One row per package: stars, version, vulnerabilities by severity, license, maintainers, images, dependencies, publisher. No key."
permalink: /artifact-hub-scraper/
---

# Artifact Hub Scraper: Helm Charts, Operators & K8s Packages

ArtifactHub scraper. Search Artifact Hub, the CNCF catalogue of 20,000+ Helm charts, OLM operators, Kyverno, Gatekeeper and OPA policies, Falco rules, Tekton tasks. One row per package: stars, version, vulnerabilities by severity, license, maintainers, images, dependencies, publisher. No key.

<p><a class="btn" href="https://apify.com/best_celerytop/artifact-hub-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=artifact-hub-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Search [Artifact Hub](https://artifacthub.io), the CNCF catalogue of more than 20,000 Kubernetes packages, by keyword, kind, category, license, repository or publisher, or look up specific packages by link, and get one clean row per package: stars, latest version and app version, update date, vulnerabilities by severity from Artifact Hub's security scan, license, maintainers, keywords, links, source and home page, version history, chart type and Kubernetes version constraint, chart dependencies, container images, signatures, verified publisher, official and CNCF flags, deprecation, subscriptions and the number of organizations running it in production.

Kinds covered: Helm charts, OLM operators, container images, Kyverno, Gatekeeper, OPA, Kubewarden and KubeArmor policies, Falco rules, Krew kubectl plugins, Helm plugins, Tekton tasks, pipelines and stepactions, KEDA scalers, Argo templates, Backstage and Headlamp plugins, KCL modules, Inspektor gadgets, Knative client plugins, Keptn integrations, CoreDNS plugins, Meshery designs, OpenCost plugins, Radius recipes, bootable containers, Kagent agents and Tinkerbell actions.

The Actor uses the public Artifact Hub API, the same one the website calls. No login, no browser, no proxies, no API key.

## What you can do with it

- **Platform engineering**: pick charts and operators for a stack by stars, maintenance, license and vulnerability counts.
- **Security and compliance**: critical and high CVE counts of every chart in a category, unsigned packages, container images pulled by each chart, licenses in use.
- **Vendor and market research**: who publishes in a niche, which packages organizations run in production, how often they release.
- **Dependency monitoring**: schedule a run for your charts and watch new versions, security updates and deprecations.
- **Catalogues and AI agents**: structured data for internal developer portals and assistants.

## Input

| Field | Type | Description |
|---|---|---|
| `queries` | array | Search terms, one search per line. Empty means browse by the filters. |
| `kinds` | array | Package kinds, for example `helm`, `olm`, `kyverno`, `container`. Default `["helm"]`; empty means all kinds. |
| `categories` | array | `Database`, `Security`, `Monitoring and logging`, `Networking`, `Storage`, `AI / Machine learning` and others. |
| `licenses` | array | SPDX identifiers such as `Apache-2.0`, `MIT`. |
| `repositories`, `organizations` | array | Artifact Hub repository or organization names, for example `bitnami`, `prometheus-community`. |
| `sortBy` | string | `relevance` (default) or `stars`. |
| `verifiedPublisherOnly`, `officialOnly`, `cncfOnly`, `operatorsOnly` | boolean | Artifact Hub's own filters. |
| `includeDeprecated` | boolean | Also return deprecated packages. Default `false`. |
| `minStars` | integer | Skip packages with fewer stars. |
| `includeDetails` | boolean | Load each package page for license, maintainers, versions, dependencies, images and more. Default `true`. |
| `includeReadme` | boolean | Add the package README to each row. Default `false`. |
| `packageUrls` | array | Specific packages as Artifact Hub links, `kind/repository/name`, or `repository/name` for Helm charts. |
| `maxItems` | integer | Maximum number of packages saved. Default `100`. |

### Example input

Example input:

```json
{
    "queries": ["postgres"],
    "kinds": ["helm"],
    "sortBy": "stars",
    "verifiedPublisherOnly": true,
    "maxItems": 100
}
```

## Example output

```json
{
    "packageId": "c617753b-3376-40a1-81a1-3ab00e2868ac",
    "name": "postgresql",
    "kind": "helm",
    "kindTitle": "Helm chart",
    "url": "https://artifacthub.io/packages/helm/bitnami/postgresql",
    "description": "PostgreSQL (Postgres) is an open source object-relational database known for reliability and data integrity.",
    "category": "Database",
    "stars": 431,
    "version": "18.12.19",
    "appVersion": "18.7.0",
    "lastUpdatedAt": "2026-11-11T07:49:39.000Z",
    "deprecated": false,
    "signed": true,
    "signatures": ["cosign"],
    "securityCritical": 0,
    "securityHigh": 1,
    "securityMedium": 0,
    "securityLow": 0,
    "securityUnknown": 0,
    "securityTotal": 1,
    "securityScannedAt": "2026-11-12T10:21:30.000Z",
    "productionOrganizationsCount": 10,
    "hasValuesSchema": false,
    "allImagesWhitelisted": false,
    "repositoryName": "bitnami",
    "repositoryDisplayName": "Bitnami",
    "repositoryUrl": "https://charts.bitnami.com/bitnami",
    "verifiedPublisher": true,
    "official": false,
    "cncf": false,
    "organizationName": "bitnami",
    "organizationDisplayName": "Bitnami",
    "userAlias": null,
    "logoUrl": "https://artifacthub.io/image/371d5e57-34c4-46ef-909e-658c1502ced8",
    "license": "Apache-2.0",
    "homeUrl": "https://bitnami.com",
    "sourceUrl": "https://github.com/bitnami/charts/tree/main/bitnami/postgresql",
    "keywords": ["postgresql", "postgres", "database", "sql", "replication", "cluster"],
    "maintainers": [{ "name": "Broadcom, Inc. All Rights Reserved.", "email": null }],
    "links": [{ "name": "source", "url": "https://github.com/bitnami/charts/tree/main/bitnami/postgresql" }],
    "contentUrl": "https://charts.bitnami.com/bitnami/postgresql-18.12.19.tgz",
    "digest": "…",
    "versionsCount": 442,
    "firstVersionAt": "2020-02-10T12:00:00.000Z",
    "latestVersionAt": "2026-11-11T07:49:39.000Z",
    "prerelease": false,
    "containsSecurityUpdates": false,
    "isOperator": false,
    "capabilities": null,
    "hasChangelog": false,
    "chartType": "application",
    "chartApiVersion": "v2",
    "kubeVersion": ">=1.23.0-0",
    "dependencies": [{ "name": "common", "version": "2.x.x", "repository": "oci://registry-1.docker.io/bitnamicharts" }],
    "containerImages": ["registry-1.docker.io/bitnami/postgresql:latest"],
    "containerImagesCount": 1,
    "subscriptions": 89,
    "webhooks": 7,
    "scrapedAt": "2026-11-16T10:00:00.000Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I get the chart's values schema or the full security report?**
Not in this version. The row has the security summary by severity and whether a values schema exists; both documents are linked from the package `url`.

**Does it cover OCI registries and the Helm Hub?**
Artifact Hub indexes OCI and classic Helm repositories alike; whatever is listed on artifacthub.io is reachable here. The old Helm Hub was replaced by Artifact Hub.

**How do I list all Helm charts in a category?**
Leave `queries` empty, set `kinds` to `helm` and pick a category such as Database or Security.

**Does Artifact Hub have an API?**
Yes, a public API that the website itself calls. The Actor uses it with no key.

**How do I check Helm charts for vulnerabilities in bulk?**
Every row carries Artifact Hub's scan results: `securityCritical`, `securityHigh`, `securityMedium`, `securityLow` and the scan date.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
