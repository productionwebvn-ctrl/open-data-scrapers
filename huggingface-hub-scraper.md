---
layout: default
title: "HuggingFace Scraper: Hugging Face Models, Datasets & Spaces"
description: "HuggingFace Hub scraper. Search Hugging Face models, datasets and Spaces by name, author, task, library, license, language and tags. One row per repository: downloads, likes, trending, license, base model, parameters, architecture, files, storage, inference status. Official Hub API, no key."
permalink: /huggingface-hub-scraper/
store_url: https://apify.com/best_celerytop/huggingface-hub-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=huggingface-hub-scraper
related:
  - title: "npm & PyPI Scraper: Package Downloads, Stats & Dependencies"
    url: /package-registry-scraper/
  - title: "Artifact Hub Scraper: Helm Charts, Operators & K8s Packages"
    url: /artifact-hub-scraper/
---

Search the [Hugging Face Hub](https://huggingface.co), the largest registry of open AI models (2M+), datasets and demo apps, and get every matching repository as one clean row: downloads in the last 30 days, likes, trending score, task, library, license, languages, base model, parameter count and precision, architecture, file list with sizes, storage used, inference status, how many Spaces use the model, and optionally the full README (model card).

The Actor uses the official Hugging Face Hub API. No login, no browser, no proxies, no API key.

## What you can do with it

- **AI market research and investing**: which models, authors and licenses are gaining downloads; new releases by an organization; trending repositories per task.
- **Model selection**: every text-generation model under Apache-2.0 with 7 billion parameters or less, sorted by downloads, with file sizes to judge the download.
- **Dataset discovery**: datasets by task, language and size category with licenses and descriptions.
- **Compliance and due diligence**: licenses, gated status, base models and training datasets of the models a team uses.
- **Monitoring**: schedule a run sorted by "Recently created" for an author or task to catch new releases, or switch on `trackChanges` to see which repositories are growing.

## Input

| Field | Type | Description |
|---|---|---|
| `type` | string | `models` (default), `datasets` or `spaces`. |
| `queries` | array | Words searched in repository names, one search per line. Empty means browse by filters. |
| `author` | string | User or organization, for example `meta-llama`, `google`. |
| `task` | string | Pipeline tag (`text-generation`, `text-to-image`, `automatic-speech-recognition`...) or dataset task category. |
| `library` | string | Models: `transformers`, `diffusers`, `gguf`, `onnx`, `sentence-transformers`... |
| `license` | string | `apache-2.0`, `mit`, `llama3.1`, `cc-by-4.0`... |
| `language` | string | Two-letter code: `en`, `de`, `zh`, `vi`... |
| `tags` | array | Any other Hub tags, for example `conversational`, `safetensors`. |
| `sortBy` | string | `downloads` (default, last 30 days), `likes`, `trending`, `lastModified`, `createdAt`. |
| `minDownloads`, `minLikes` | integer | Skip repositories below these counts. |
| `ids` | array | Specific repositories, for example `meta-llama/Llama-3.1-8B-Instruct`. |
| `includeDetails` | boolean | Add license, base model, parameters, architecture, files, storage, inference status. Default `true`. |
| `includeReadme` | boolean | Add the full README text. Default `false`. |
| `trackChanges` | boolean | Compare every repository with the previous run. Default `false`. |
| `trackingName` | string | Name of the history. Use one per schedule. Default `default`. |
| `hfToken` | string | Optional read-only Hugging Face token; raises the Hub's request limit. |
| `maxFilesPerItem` | integer | Cap on the file list. Default `100`. |
| `maxItems` | integer | Maximum number of repositories saved. Default `100`. |

### Example input

Example input:

```json
{
    "type": "models",
    "task": "text-generation",
    "license": "apache-2.0",
    "library": "transformers",
    "sortBy": "downloads",
    "minDownloads": 10000,
    "maxItems": 200
}
```

## Example output

```json
{
    "type": "model",
    "id": "meta-llama/Llama-3.1-8B-Instruct",
    "url": "https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct",
    "author": "meta-llama",
    "name": "Llama-3.1-8B-Instruct",
    "downloads": 4538631,
    "likes": 8892,
    "trendingScore": 12,
    "license": "llama3.1",
    "languages": ["en", "de", "fr", "it", "pt", "hi", "es", "th"],
    "tags": ["transformers", "safetensors", "llama", "text-generation", "conversational", "arxiv:2204.05149", "license:llama3.1"],
    "gated": true,
    "private": false,
    "createdAt": "2024-07-18T08:56:00.000Z",
    "lastModified": "2024-09-25T17:00:57.000Z",
    "sha": "0e9e39f249a16976918f6564b8830bc894c89659",
    "task": "text-generation",
    "library": "transformers",
    "baseModels": ["meta-llama/Meta-Llama-3.1-8B"],
    "datasetsUsed": [],
    "arxivIds": ["2204.05149"],
    "licenseName": null,
    "filesCount": 17,
    "files": [{ "name": "model-00001-of-00004.safetensors", "sizeBytes": 4976698672 }],
    "usedStorageBytes": 32123357950,
    "downloadsAllTime": null,
    "parameters": 8030261248,
    "parameterDtypes": ["BF16"],
    "architectures": ["LlamaForCausalLM"],
    "modelType": "llama",
    "inferenceStatus": "warm",
    "spacesUsingCount": 100,
    "evalResultsCount": 0,
    "disabled": false,
    "scrapedAt": "2026-11-12T08:30:00.000Z"
}
```

## Growth between runs

Switch on `trackChanges` and schedule the run. The first run is the starting point (`changeType: "baseline"`); every later run adds to each row:

| Field | Meaning |
|---|---|
| `changeType` | `new` (not seen in this history before), `changed` or `unchanged` |
| `downloadsChange`, `downloadsChangePercent`, `previousDownloads` | movement of the 30-day download count since the previous check |
| `likesChange` | likes gained or lost |
| `changedFields` | what is different: `downloads`, `likes`, `lastModified` (a new commit), `license`, `gated` |
| `previousCheckAt` | the check this row is compared with |

`downloads` is a rolling 30-day figure, so `downloadsChange` is the movement of that figure, not the number of downloads since the last run. `new` means new to your history: a repository that climbed into a list cut by `maxItems` is `new` as well, so check `createdAt` for real releases. Repositories that drop out of the list are not reported. The history is kept in the key-value store `huggingface-changes` in your account.

## Speed and the Hub's request limit

With `includeDetails` on, every repository needs one extra request, and the Hub allows 500 anonymous requests per 5 minutes. The Actor reads the remaining allowance from the Hub's answers and waits for the next window when it is used up, so 1,000 repositories with details take 5 to 10 minutes. A free Hugging Face token raises the limit; switching details off avoids it.

An example of the result: [the top 1,000 models on 26 and 31 December 2026](/open-data-scrapers/datasets/huggingface-top-models-by-downloads/) with the change table.

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server. Programmatic access uses your own Apify API token; the data sources themselves need no keys.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I get a model's files?**
Every file row has a name and size; download it from `https://huggingface.co/{id}/resolve/main/{file}` for public repositories.

**Does it cover private repositories?**
No. Only public repositories are listed by the Hub API without authentication.

**How do I get download counts for Hugging Face models?**
Filter by task, author or keyword and run. Every row has `downloads` (last 30 days), `likes` and the trending score.

**How do I find the fastest growing models?**
Schedule a daily or weekly run with `trackChanges` on and sort the rows by `downloadsChange` or `downloadsChangePercent`.

**Does Hugging Face have a public API?**
Yes, the Hub API. Public models, datasets and Spaces need no token, and the Actor uses it directly.

**How do I export a list of Hugging Face models to CSV?**
Download the run's dataset as CSV, Excel or JSON, or read it through the Apify API.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

