---
layout: default
title: "Shopify & WooCommerce Products Scraper with Price Tracking"
description: "Downloads the public product catalog of Shopify and WooCommerce stores: title, prices, sale price, stock, variants, images, tags, categories. Keyword and stock filters, one row per product or variant, and every price compared with the previous run so you see what changed."
permalink: /shopify-woocommerce-products-scraper/
---

# Shopify & WooCommerce Products Scraper with Price Tracking

Downloads the public product catalog of Shopify and WooCommerce stores: title, prices, sale price, stock, variants, images, tags, categories. Keyword and stock filters, one row per product or variant, and every price compared with the previous run so you see what changed.

<p><a class="btn" href="https://apify.com/best_celerytop/shopify-woocommerce-products-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=shopify-woocommerce-products-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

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


## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.


---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
