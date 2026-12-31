---
layout: default
title: "Shopify & WooCommerce Products Scraper with Price Tracking"
description: "Downloads the public product catalog of Shopify and WooCommerce stores: title, prices, sale price, stock, variants, images, tags, categories. Keyword and stock filters, one row per product or variant, and every price compared with the previous run so you see what changed."
permalink: /shopify-woocommerce-products-scraper/
store_url: https://apify.com/best_celerytop/shopify-woocommerce-products-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=shopify-woocommerce-products-scraper
related:
  - title: "Tiki.vn Scraper: Tiki Products, Prices & Reviews (Vietnam)"
    url: /tiki-vn-products-reviews-scraper/
  - title: "Website Screenshot & Change Monitor: Full Page, Element, Diff"
    url: /website-screenshot-change-monitor/
  - title: "Company Research Report by Domain: Jobs, Contacts, News, Apps"
    url: /company-research-report/
---

Give it store URLs and it downloads the **whole public product catalog** of every Shopify and WooCommerce store in one run: titles, prices, sale prices, stock, variants (sizes, colours, SKUs), images, tags, categories, brands and plain-text descriptions. Run it again and every row tells you whether the **price changed since the last run**.

## What you can do with it

One row per product (or per variant, see below) in the dataset:

| Field | Meaning |
| --- | --- |
| `store`, `platform` | store host name and `shopify` or `woocommerce` |
| `productId`, `handle`, `title`, `url` | the product and its page |
| `vendor`, `productType`, `categories`, `tags` | brand, type (Shopify) or first category (WooCommerce), all categories, tags |
| `description` | plain text, HTML removed, cut at 2 000 characters |
| `images`, `imageUrl` | all image URLs and the first one |
| `currency`, `price`, `priceMax` | currency code; lowest and highest variant price |
| `compareAtPrice`, `onSale` | the crossed-out "was" price (lowest one) and whether any variant is discounted |
| `available`, `totalInventory` | any variant in stock; stock count when the store exposes it (rarely) |
| `variantCount`, `variants` | number of variants and the array: `id`, `title`, `sku`, `price`, `compareAtPrice`, `available`, `options` (`{ "Size": "M" }`), `weightGrams` |
| `sku`, `rating`, `reviewCount` | SKU of single-variant products; average rating and review count (WooCommerce only) |
| `createdAt`, `updatedAt`, `publishedAt` | product dates (Shopify only; the WooCommerce Store API has none) |
| `previousPrice`, `priceChange`, `priceChangePercent`, `priceChanged`, `firstSeen` | comparison with the previous run (`priceChanged` is `null` for a product seen for the first time) |
| `capturedAt` | when the row was read |

With **One row per variant** on, each row is one variant with its own `variantId`, `variantTitle`, `sku`, `options`, `price`, `compareAtPrice` and `available`.

The key-value store record `SUMMARY` has one entry per store: platform, products read, pages, requests, time, rows saved, filtered-out count, price changes, first-seen count, and a `failures` list with the HTTP status of every store that could not be read.

## Input

- Every store is tried as **Shopify** first (`/products.json`, 250 products per page; `/meta.json` for the currency), then as **WooCommerce** (Store API `/wp-json/wc/store/v1/products`, 100 per page). A **Shopify collection URL** (`/collections/<handle>`) reads that collection only.
- Pages are read one after another with a short pause, at most two requests to a store at a time, each with a hard 20-second timeout. Reading stops at **Max products per store** or when the catalog ends.
- Plain HTTPS requests with a normal browser user agent. No login, no cookies, no proxies, no bypassing of bot protection.
- **Keep only / Drop products matching** look at title, tags, type, categories and brand (case-insensitive). **In-stock only** keeps products with at least one purchasable variant. Filters apply after reading, so `Max products per store` counts products read, not rows kept.
- **Track price changes** keeps the last seen price of every product (or variant) per store in a named key-value store in your account (`shop-price-baselines` by default). The next run fills `previousPrice`, `priceChange`, `priceChangePercent` and `priceChanged`; unchanged prices give `priceChanged: false`, the first sighting gives `firstSeen: true` and `priceChanged: null`. Products and variants are tracked separately, so switching **One row per variant** starts a fresh baseline. Delete the store (or use another name) to start over.
- WooCommerce variable products: the catalog endpoint gives the price range and the list of variations, not a price per variation. With **One row per variant** on, the Actor makes one extra request per variable product to fetch the variations with their prices, SKUs and stock.

Example input:

```json
{
    "storeUrls": ["https://www.allbirds.com", "https://woocommerce.com"],
    "maxProductsPerStore": 1000,
    "keywords": [],
    "excludeKeywords": ["gift card"],
    "inStockOnly": false,
    "oneRowPerVariant": false,
    "trackPriceChanges": true,
    "stateStoreName": "shop-price-baselines",
    "maxItems": 5000
}
```

## Only what changed: catalog tracking

Switch on **Only catalog changes since the last run** (`trackCatalogChanges`) and the dataset holds just the differences since the previous run of each store. The first run stores the starting point and returns **no rows**; from the second run on you get one row per product (or variant) that changed.

| Field | Meaning |
| --- | --- |
| `changeType` | `new`, `price_changed`, `out_of_stock`, `back_in_stock`, `changed` (title, link, brand, type, SKU, "was" price or number of variants) or `removed` |
| `changeTypes` | all kinds that apply, for example sold out **and** repriced; `changeType` is the first of them |
| `changes` | list of `{ field, from, to }` with the old and new values |
| `previousPrice`, `priceChange`, `priceChangePercent`, `previousAvailable` | the previous state |
| `priceMin30d`, `priceMax30d`, `priceHistory` | lowest and highest price of the last 30 days and the price points `{ at, price }`. A point is stored only when a run sees a new price, so the history starts with your first run and knows only the prices seen by your runs |
| `firstSeenAt`, `lastSeenAt`, `removedAt`, `returned` | when tracking first and last saw the product; `returned` marks one that came back after being removed |

How false alarms are avoided:

- **Removed** is reported only when the catalog was read to its end. If the reading stopped at `Max products per store`, at an error or at the run timeout, nothing is called removed. In catalogs of several pages a product must be missing in two runs in a row, because products move between pages while they are read. The same applies when more than half of a catalog disappears at once.
- **New** is reported only if an earlier run had read the whole catalog, or the store's own publishing date is later than the start of tracking. Set `Max products per store` above the size of the catalog for complete results.
- Your keyword and stock filters decide which differences are reported, never what counts as removed. With **In-stock only**, a product that just sold out is still reported.
- Differences that do not fit into **Max rows in total** or your spending limit are reported by the next run.
- Shopify stores are asked for the prices of their home country, so results do not depend on where the run happens. If a store still answers in another currency, prices are stored again and not compared.

A product that a store hides when it is sold out looks like a removed one: the public catalog does not tell the difference. For a Shopify collection URL, "removed" means it left that collection. Images, tags and descriptions are not compared. This mode keeps its own snapshot in the same key-value store and replaces **Track price changes** for that run. `SUMMARY` gives the counts per store under `results[].catalog`.

## The same product in several stores

**Compare the stores with each other** (`compareStores`) writes a `STORE_COMPARISON` record to the key-value store (the dataset stays as it is). Each match lists the price, stock and link per store, the cheapest store (in stock first) and the difference in percent. Products are matched by:

1. **Barcode** (EAN, UPC, GTIN with a valid check digit), confidence `high`. WooCommerce publishes it when the shop owner fills it in; **Shopify's public catalog has no barcodes**.
2. **SKU and brand**, confidence `medium`. Works when shops use the manufacturer's article number as SKU. Sizes and colours are matched one by one.
3. **Brand and title** after normalising case and punctuation, confidence `low`: check these before relying on them. The lowest price of the product in each store is compared.

Prices in different currencies are listed but never compared or converted. Your keyword and stock filters apply. Shops that write their own SKUs and titles will not match, so few or no matches does not mean that the shops sell different things. The record lists up to 5 000 matches.

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server. Programmatic access uses your own Apify API token; the data sources themselves need no keys.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

