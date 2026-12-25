---
layout: default
title: "Travel Affiliate Link Checker: Booking, GYG, Viator, Klook IDs"
description: "Affiliate link audit for travel blogs. Crawls your site and lists every Booking.com, GetYourGuide, Viator, Klook, 12Go, Stay22, Travelpayouts, Agoda, Trip.com and Amazon link with its affiliate ID: links without an ID, links with someone else's ID, broken links, missing rel=sponsored."
permalink: /travel-affiliate-link-checker/
---

# Travel Affiliate Link Checker: Booking, GYG, Viator, Klook IDs

Affiliate link audit for travel blogs. Crawls your site and lists every Booking.com, GetYourGuide, Viator, Klook, 12Go, Stay22, Travelpayouts, Agoda, Trip.com and Amazon link with its affiliate ID: links without an ID, links with someone else's ID, broken links, missing rel=sponsored.

<p><a class="btn" href="https://apify.com/best_celerytop/travel-affiliate-link-checker?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=travel-affiliate-link-checker" rel="noopener">Open in Apify Store (free to run)</a></p>

Give it your travel blog. It reads every page from your sitemap, finds every affiliate link and widget, and tells you which affiliate ID each one carries and whether it still works. One row per distinct link, sorted so the problems come first.

**What it catches**

- **Links without an affiliate ID**: a Booking.com, GetYourGuide, Viator, Klook, 12Go, Agoda, Trip.com, Discover Cars or Amazon link that earns you nothing (`idStatus = unmonetized`).
- **Links with someone else's ID**: a VA, an old theme or a copied snippet left a foreign `aid`, `partner_id`, `pid` or `tag` in your posts. Give your own IDs and such links are marked `foreign ID`. Without your IDs, the summary still shows which IDs appear on the site and how many times, so a stray one stands out.
- **Broken links**: 404s, expired `amzn.to` short links, deep links that now land on the network's front page because the hotel or tour is gone.
- **Links without `rel="sponsored"` or `rel="nofollow"`**, which Google and the FTC expect on affiliate links.
- **Hidden placements**: GetYourGuide and Viator widgets, Klook iframes, Stay22 "Let Me Allez" and map scripts, Travelpayouts widgets, cloaked links such as `/go/booking-hanoi`, and links behind `amzn.to`, `bit.ly` and other shorteners are all resolved and attributed to their network.

## Networks and how their IDs look

| Network | Affiliate ID parameter | Also read |
|---|---|---|
| Booking.com | `aid` | `label` |
| GetYourGuide | `partner_id` (links, widgets, `data-gyg-partner-id`) | `cmp` |
| Viator | `pid` (links, widgets, `data-vi-partner-id`) | `mcid`, `medium`, `campaign` |
| Klook | `aid` (links, redirect links, widget iframes) | `aff_adid`, `aff_label`, `k_site` |
| 12Go | `z` | `sub_id` |
| Agoda | `cid` | `tag` |
| Trip.com | `Allianceid` | `SID`, `ouid` |
| Discover Cars | `a_aid` | `a_bid`, `a_cid` |
| Amazon | `tag` (also behind `amzn.to`) | |
| Stay22 | `aid` in Allez links and maps, the ID in short links (`booking.stay22.com/<id>/...`), the `lmaID` of the Let Me Allez script | `campaign`; the merchant (`allez/booking`, `allez/getyourguide`...) |
| Travelpayouts | `marker` in `tp.media`, `travelpayouts.com`, widgets, Aviasales and Hotellook links | `trs`, `p`; the merchant from the `u=` parameter |

Outbound links to any other site are counted and, if you turn on **Also list other outbound links**, listed with `network = other`. That is how you find the hotel and tour sites you link to for free.

## Input

| Field | Meaning |
|---|---|
| `startUrls` | Your blog, as a domain or URL. Several sites are scanned one after another. Single article URLs work too. |
| `scanWholeSite` | On (default): pages come from your sitemap (`sitemap.xml`, Yoast `sitemap_index.xml`, `wp-sitemap.xml`...). Without a sitemap the site is crawled from the start page. Off: only the given URLs are read. |
| `maxPages` | Page limit per site, default 300, up to 5,000. |
| `myAffiliateIds` | Optional. `booking=1234567`, `getyourguide=ABC123`, `viator=P00012345`, `klook=12345`, `12go=7654321`, `stay22=5f1a...`, `travelpayouts=123456`, `amazon=yourtag-20`. A bare ID is matched against every network. |
| `checkDestinations` | On (default): every affiliate link is opened once to see whether it still works. |
| `includeOtherOutbound` | Adds rows for outbound links of unknown networks. |
| `respectRobotsTxt` | Skips pages your `robots.txt` closes to crawlers. |

## Example output

```json
{
  "site": "myblog.com",
  "url": "https://www.getyourguide.com/hanoi-l220/street-food-tour-t12345/?partner_id=ABC123",
  "network": "GetYourGuide",
  "affiliateId": "ABC123",
  "idStatus": "monetized",
  "linkStatus": "ok",
  "placement": "link",
  "via": null,
  "merchant": null,
  "subIds": { "cmp": "hanoi-post" },
  "anchorText": "Book the street food tour",
  "rel": "nofollow sponsored",
  "relSponsoredOrNofollow": true,
  "foundOnPages": 3,
  "pageUrl": "https://myblog.com/hanoi-food-guide/",
  "morePages": ["https://myblog.com/vietnam-itinerary/", "https://myblog.com/hanoi-in-2-days/"],
  "finalUrl": null,
  "httpStatus": 200,
  "redirects": 0,
  "note": null,
  "idDroppedOnRedirect": false
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**How do I find affiliate links without my ID on my blog?**
Run this Actor on your blog and filter the results by `idStatus = unmonetized`. It lists every Booking.com, GetYourGuide, Viator, Klook, 12Go, Agoda, Trip.com and Amazon link that has no affiliate parameter, with the page it is on.

**How do I check if my Booking.com affiliate links still work?**
Every affiliate link is opened once; `linkStatus = broken` or `redirected to home` marks hotels and tours that are gone. Expired `amzn.to` short links are caught the same way.

**Does Lasso or Affilimate do this for travel networks?**
Lasso monitors link health mainly for Amazon and large networks; Affilimate tracks revenue by connecting to your accounts. Neither checks whether a GetYourGuide or Klook link on your page carries your partner ID. This Actor does only that, for any blog, without access to your accounts.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
