---
layout: default
title: "Travel Affiliate Link Checker: Booking, GYG, Viator, Klook IDs"
description: "Affiliate link audit for travel blogs. Crawls your site and lists every Booking.com, GetYourGuide, Viator, Klook, 12Go, Stay22, Travelpayouts, Agoda, Trip.com and Amazon link with its affiliate ID: links without an ID, links with someone else's ID, broken links, missing rel=sponsored."
permalink: /travel-affiliate-link-checker/
store_url: https://apify.com/best_celerytop/travel-affiliate-link-checker?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=travel-affiliate-link-checker
related:
  - title: "Website Screenshot & Change Monitor: Full Page, Element, Diff"
    url: /website-screenshot-change-monitor/
  - title: "Domain Availability Checker, WHOIS & DNS: Age, Expiry, DKIM"
    url: /domain-whois-dns-lookup/
---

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
| `pageTraffic` | Optional visits per page, `https://myblog.com/hanoi-guide/,1234` or `/hanoi-guide/,1234`, one per line. Puts the problems on your most visited pages first. |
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

## Tracking changes between runs

Turn on `trackChanges` and run the Actor on a schedule. The first run is the starting point (`problemStatus = baseline`). From the second run on:

- `problemStatus` is `new`, `still there` or `fixed`, with `firstSeenAt`, `fixedAt` and `fixedReason` (`corrected`, `link removed or replaced`, `page removed`). A row can have several problems; each one in `problems` has its own status, and `hasNewProblem` is true when any of them is new.
- Links that are not on your pages any more get a row too: either as `fixed` (you removed a dead link or one without your ID) or as `disappeared` (an affiliate link that was fine is gone). Replacing a link on the same page with a new version of it does not count as a disappearance.
- Rows are sorted with new problems first, then fixed ones, then the rest. Links without problems are still listed, unless you turn on `onlyChanges`; `SUMMARY` and `REPORT` then still count everything that is open.
- `SUMMARY` gets a `changes` block with new, fixed and remaining problems and the number of disappeared links.

What it does not guess:

- A problem is called fixed only when its page was read this time and, for broken links, when the link itself gave a clear answer. Pages beyond the page limit, pages that failed, and links that refused the check or timed out keep their earlier state and are counted as `notRechecked`.
- A page that answers 404 or 410 in two runs in a row counts as removed: its problems are closed with `fixedReason = page removed` and its links are not reported as disappeared. When the whole site is scanned, up to 200 known pages per run that the site no longer lists are asked whether they still exist. Any other error keeps the earlier state.
- When most links or problems vanish at once, that is often a page that loaded half empty. They are counted as `waitingForConfirmation` and reported by the next run if they are still gone.
- If the spending limit stops a run before all rows are saved, the changes that were not saved are reported again next time.
- A problem on a page that was never read before counts as new and is marked `onNewPage` in `problems`. Raising the page limit therefore brings a batch of "new" problems once.

The history is kept in the key-value store `affiliate-link-checker-changes` in your account. Delete it, or use another `trackingName`, to start over.

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server. Programmatic access uses your own Apify API token; the data sources themselves need no keys.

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

