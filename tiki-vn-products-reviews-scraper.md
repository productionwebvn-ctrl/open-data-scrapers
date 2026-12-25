---
layout: default
title: "Tiki.vn Scraper: Tiki Products, Prices & Reviews (Vietnam)"
description: "Tiki scraper for Tiki.vn, Vietnam's major online marketplace. Scrape product listings by keyword, category or URL: prices in VND, discounts, sellers, ratings, stock and customer reviews. Export to JSON, CSV or Excel for price monitoring and Vietnam ecommerce research. No login, no proxies."
permalink: /tiki-vn-products-reviews-scraper/
---

# Tiki.vn Scraper: Tiki Products, Prices & Reviews (Vietnam)

Tiki scraper for Tiki.vn, Vietnam's major online marketplace. Scrape product listings by keyword, category or URL: prices in VND, discounts, sellers, ratings, stock and customer reviews. Export to JSON, CSV or Excel for price monitoring and Vietnam ecommerce research. No login, no proxies.

<p><a class="btn" href="https://apify.com/best_celerytop/tiki-vn-products-reviews-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=tiki-vn-products-reviews-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Collect product listings, prices, discounts, sellers and customer reviews from [Tiki.vn](https://tiki.vn), one of Vietnam's largest online marketplaces. Search by keyword, browse a category, or pass product URLs directly. No login, no browser, no API key.

## What you can do with it

- **Price monitoring** – track prices and discounts for your own products or competitors in VND.
- **Market research** – see which brands, sellers and price ranges dominate a category in Vietnam.
- **Assortment analysis** – export a whole search result or category with sales counts and ratings.
- **Review analysis** – pull review text and star ratings for sentiment analysis or product feedback.

## Input

Provide at least one of the three sources. They can be combined in one run.

| Field | Type | Description |
|---|---|---|
| `searchQueries` | array | Keywords to search, e.g. `"tai nghe bluetooth"`, `"iphone 17"`. Vietnamese keywords give the best results. |
| `categoryIds` | array | Numeric Tiki category IDs. It is the number after `/c` in a category URL: `tiki.vn/dien-thoai-smartphone/c1795` → `1795`. |
| `productUrls` | array | Product page URLs (`https://tiki.vn/...-p278628812.html`) or plain product IDs. |
| `maxItems` | integer | Maximum number of products saved in the run. Default `50`. |
| `sort` | string | `default` (relevance), `top_seller`, `newest`, `price,asc`, `price,desc`. The order is Tiki's own ranking. |
| `includeDetails` | boolean | Adds SKU, category, breadcrumbs, short description and all image URLs. One extra request per product. |
| `includeReviews` | boolean | Adds customer reviews to each product. |
| `maxReviewsPerProduct` | integer | Review limit per product. Default `20`. |

### Example input

Example input:

```json
{
    "searchQueries": ["tai nghe bluetooth"],
    "maxItems": 100,
    "sort": "top_seller",
    "includeDetails": true,
    "includeReviews": true,
    "maxReviewsPerProduct": 10
}
```

## Example output

```json
{
    "id": 278748263,
    "name": "Tai nghe Bluetooth Samsung Galaxy Buds Core (ANC) - Hàng chính hãng",
    "brand": "Samsung",
    "price": 1190000,
    "originalPrice": 1190000,
    "discountPercent": 0,
    "currency": "VND",
    "rating": 4.7,
    "reviewCount": 47,
    "quantitySold": 5751,
    "sellerId": 1,
    "sellerName": "Tiki Trading",
    "inStock": true,
    "imageUrl": "https://salt.tikicdn.com/cache/280x280/ts/product/...jpg",
    "url": "https://tiki.vn/...-p278748263.html",
    "sku": "1234567890123",
    "category": "Tai Nghe Bluetooth",
    "breadcrumbs": ["Thiết Bị Số - Phụ Kiện Số", "Thiết Bị Âm Thanh và Phụ Kiện", "Tai Nghe Bluetooth"],
    "shortDescription": "...",
    "images": ["https://salt.tikicdn.com/ts/product/...jpg"],
    "reviews": [
        {
            "id": 20190530,
            "rating": 5,
            "title": "Cực kì hài lòng",
            "content": "Giao hàng đúng như thời gian...",
            "createdAt": "2025-11-14T06:03:30.000Z",
            "thankCount": 1
        }
    ],
    "scrapedAt": "2026-11-09T03:34:10.000Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Do I need a Tiki account or proxies?**
No. The Actor reads publicly available product data.

**Which language are the results in?**
Product names, categories and reviews are in Vietnamese, exactly as shown on Tiki.vn. Prices are in Vietnamese dong (VND).

**Can I run it on a schedule?**
Yes. Use Apify Schedules to run it daily or hourly and compare datasets to track price changes.

**How do I scrape product data from Tiki.vn?**
Enter a keyword, a category id or product links and run. Every product comes back with its price in VND, discount, seller, rating, sales count and, if you switch it on, the customer reviews.

**Can I export Tiki products to Excel?**
Yes. Every run's dataset can be downloaded as Excel, CSV or JSON from the Apify console or the API.

**Does Tiki have a public API for product data?**
Tiki publishes no API for shoppers. The Actor reads the public JSON that the Tiki.vn website itself loads, so no login or browser is needed.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
