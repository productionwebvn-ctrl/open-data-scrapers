---
layout: default
title: "ISBN Lookup & Book Scraper: Open Library Metadata, Covers"
description: "Bulk ISBN lookup and book metadata scraper. Search books by title, author, subject, publisher, language and year or look up ISBNs in bulk. One row per book: authors, publishers, year, pages, ISBNs, subjects, ratings, cover, description, Goodreads and OCLC ids. Official Open Library API, no key."
permalink: /book-metadata-scraper/
---

# ISBN Lookup & Book Scraper: Open Library Metadata, Covers

Bulk ISBN lookup and book metadata scraper. Search books by title, author, subject, publisher, language and year or look up ISBNs in bulk. One row per book: authors, publishers, year, pages, ISBNs, subjects, ratings, cover, description, Goodreads and OCLC ids. Official Open Library API, no key.

<p><a class="btn" href="https://apify.com/best_celerytop/book-metadata-scraper?utm_source=open-data-scrapers&utm_medium=github-pages&utm_campaign=book-metadata-scraper" rel="noopener">Open in Apify Store (free to run)</a></p>

Look up books by ISBN in bulk, or search [Open Library](https://openlibrary.org), the open catalogue of 40+ million books, by title, author, subject, publisher, language and year. Every book comes back as one clean row: title, authors, first publication year, publishers, page count, ISBN-10 and ISBN-13, subjects, reader ratings, cover image, description and external identifiers (Goodreads, LCCN, OCLC, LibraryThing).

The Actor uses the official Open Library API. No login, no browser, no proxies, no API key.

## What you can do with it

- **Catalogue a book inventory**: paste a list of ISBNs from a bookshop, library or warehouse and get titles, authors, publishers, years, pages and covers for all of them in one run.
- **Enrich product listings**: add covers, descriptions and subjects to books in an online store or marketplace feed.
- **Build reading lists and datasets**: all books on a subject, by an author or from a publisher, with ratings and popularity counts.
- **Match identifiers**: convert ISBNs to Goodreads, LCCN, OCLC and Open Library IDs.
- **Research**: publication history of an author or topic by year and language.

## Input

| Field | Type | Description |
|---|---|---|
| `isbns` | array | ISBN-10 or ISBN-13 numbers, with or without hyphens. One row per number, marked `found` true or false. |
| `queries` | array | Free-text searches over titles, authors and subjects, one search per line. |
| `title` | string | Words that must appear in the title. |
| `author` | string | Author name. |
| `subject` | string | Subject or genre, for example `science fiction`, `cookbooks`. |
| `publisher` | string | Publisher name. |
| `language` | string | Three-letter code of the edition language: `eng`, `ger`, `fre`, `spa`, `rus`, `vie`... |
| `yearFrom`, `yearTo` | integer | Range of the first publication year. |
| `sortBy` | string | `relevance` (default), `newest`, `oldest`, `topRated`, `mostEditions`, `mostWanted`. |
| `includeDescription` | boolean | Add description, detailed subjects, ratings and links from the work record. Default `true`. |
| `maxItems` | integer | Maximum number of books saved. Default `100`. |

ISBN lookups and searches can be combined in one run. Filters combine with AND: `author` plus `subject` gives that author's books on that subject.

### Example input

Example input:

```json
{
    "isbns": ["978-0-8129-1730-7", "9780140328721"],
    "subject": "chess",
    "language": "eng",
    "yearFrom": 2000,
    "sortBy": "topRated",
    "maxItems": 200
}
```

## Example output

```json
{
    "type": "work",
    "key": "/works/OL8354082W",
    "url": "https://openlibrary.org/works/OL8354082W",
    "title": "How Life Imitates Chess",
    "subtitle": null,
    "authors": ["G. K. Kasparov"],
    "authorKeys": ["OL461536A"],
    "firstPublishYear": 2007,
    "publishYears": [2007],
    "publishers": ["Macmillan Audio", "A.W. Bruna", "Bloomsbury USA"],
    "languages": ["dut", "eng"],
    "editionsCount": 3,
    "pagesMedian": 240,
    "isbn13": ["9781596913875", "9789022991572", "9781427202284"],
    "isbn10": ["1596913878", "9022991571", "1427202281"],
    "lccn": ["2007019706"],
    "oclc": [],
    "goodreadsIds": ["749622", "1414985"],
    "amazonIds": [],
    "subjects": ["Biography", "Chess players", "Chess", "Decision making", "Strategy"],
    "firstSentence": null,
    "ratingAverage": 4.5,
    "ratingCount": 2,
    "wantToReadCount": 8,
    "alreadyReadCount": 2,
    "currentlyReadingCount": 0,
    "coverUrl": "https://covers.openlibrary.org/b/id/1998231-L.jpg",
    "coverEditionKey": "/books/OL9710203M",
    "description": "Garry Kasparov was the highest-rated chess player in the world for over twenty years ...",
    "subjectPlaces": [],
    "subjectTimes": [],
    "subjectPeople": [],
    "links": [],
    "scrapedAt": "2026-11-12T07:30:00.000Z"
}
```

## How to run it

1. Open the Actor in Apify Store and click **Try for free** (an Apify account is free, no card needed).
2. Fill in the form or paste a JSON input, run, and download the dataset as JSON, CSV or Excel.
3. For regular runs use a Schedule in Apify, or call it from n8n (official Apify node), Make, Zapier, or from an AI agent through the Apify MCP server.

The Actor is free at the moment: you pay only Apify platform usage of your own runs, usually a few cents.

## FAQ

**Can I look up a book by ASIN or Goodreads ID?**
Not directly. Search by title and author, then use the `amazonIds` and `goodreadsIds` fields of the result.

**Why does a known book show `found: false`?**
Open Library is a community catalogue. Very new or very local editions may be missing. Try the ISBN-13 if you used ISBN-10, or search by title.

**How do I look up book details by ISBN in bulk?**
Paste the ISBNs into `isbns`, one per line. They are resolved 100 per request and every number gets a row, found or not.

**Is there a free ISBN lookup API?**
Yes, Open Library's API is free and needs no key. The Actor uses it for ISBN lookups and searches.

**How do I get book cover images by ISBN?**
Every row has `coverUrl`, a direct link to the large cover; change `-L` to `-M` or `-S` for smaller sizes.

**Can I use it from n8n or an AI agent?**
Yes. Start it through the official Apify node for n8n, the Make or Zapier integration, or the Apify MCP server, and read the rows back from the dataset.

---

Part of [Open Data Scrapers](../): 26 Apify Actors for public data. Independent tools; not affiliated with the data sources. Data belongs to its owners; use it in line with the source's terms and your local laws.
