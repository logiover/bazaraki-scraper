# Bazaraki Scraper — Cyprus Classifieds, Cars & Real Estate Data (No API, No Login)

[![▶️ Run on Apify](https://img.shields.io/badge/▶️_Run_on_Apify-00A67E?style=for-the-badge&logo=apify&logoColor=white)](https://apify.com/logiover/bazaraki-scraper)
[![Apify Actor](https://img.shields.io/badge/Apify-Actor-blue?logo=apify)](https://apify.com/logiover/bazaraki-scraper)
[![No API key required](https://img.shields.io/badge/API_key-not_required-brightgreen)](https://apify.com/logiover/bazaraki-scraper)
[![No login](https://img.shields.io/badge/login-not_required-brightgreen)](https://apify.com/logiover/bazaraki-scraper)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

> **▶️ [Run the Bazaraki Scraper on Apify »](https://apify.com/logiover/bazaraki-scraper)** — no code, no API key, no login, free to try.

**Extract classified ads from Bazaraki.com — Cyprus's #1 classifieds site — by keyword, category, city and price range, with no API key and no login.** This is the documentation and client-usage guide for the [**Bazaraki Scraper**](https://apify.com/logiover/bazaraki-scraper) hosted on the [Apify](https://apify.com) platform.

Get every listing's **title, price (EUR), location with GPS coordinates, full description, category-aware attribute map, image gallery and seller lead data** (name, profile, verified/business flags) as clean, structured JSON. Target **cars, real estate, electronics, jobs and services** by category path, filter by Cyprus district and price band, and pull **thousands of listings per run** — an unofficial **Bazaraki API alternative** for market research, price tracking and lead generation across Cyprus. Export to **JSON, CSV, Excel, JSONL or XML**.

- 🚗 **Every category** — cars, motorbikes & boats, real estate (sale & rent), electronics, home & garden, jobs, services and more.
- 🏝️ **Any Cyprus district** — filter by Nicosia, Limassol, Larnaca, Paphos or Famagusta.
- 💶 **Price filtering in EUR** — `priceMin` / `priceMax` narrow results to a budget band.
- 📍 **GPS + full address** — `latitude`, `longitude`, `city` and `area` on each detail page.
- 👤 **Seller lead data** — name, profile URL, registration date, plus verified & business flags to isolate dealerships and agencies.
- 🧩 **Category-aware attributes** — one adaptive `attributes` map (cars → year/mileage/gearbox, real estate → bedrooms/area/floor, phones → brand/model/storage).
- 🔑 **No API key, no login, no cookies** — nothing to configure but an Apify account.
- 📤 **Export anywhere** — JSON, CSV, Excel, JSONL, XML, plus REST API, webhooks and scheduling.

---

## ▶️ Try it now

**[Open the Actor on Apify Store → apify.com/logiover/bazaraki-scraper](https://apify.com/logiover/bazaraki-scraper)**

Click **Try for free**, add a keyword such as `tesla` (or pick a category path and district), and hit **Start**. In a couple of minutes you'll have a dataset of Bazaraki listings you can download as **CSV, JSON or Excel**. No credit card, no API key, no login.

---

## What you get / Output fields

Every run produces a flat dataset — **one row per listing**, 35+ fields. Key fields:

| Field | Type | Description |
| --- | --- | --- |
| `adId` | string | Unique Bazaraki advert id. |
| `detailUrl` | string | Link to the advert's detail page. |
| `title` | string | Advert title. |
| `price` | number | Numeric price value (`null` for POA/free). |
| `priceText` | string | Price exactly as shown on the page. |
| `currency` | string | Price currency (usually EUR). |
| `isNegotiable` / `isVip` / `isTop` | boolean | Negotiable / VIP / Top stickers. |
| `location` / `city` / `area` | string | Full location string, and parsed city & neighbourhood. |
| `latitude` / `longitude` | number | Advert GPS coordinates (WGS84). |
| `postedDate` / `postedAt` | string | Posted date as shown, plus a normalised timestamp. |
| `viewCount` | number | Number of views (detail pages only). |
| `description` / `descriptionHtml` | string | Advert description (plain text and HTML). |
| `attributes` | object | Category-aware key/value attribute map. |
| `carFeatures` | array | Quick car features (mileage, gearbox, fuel). |
| `images` / `imageCount` | array / number | Image URLs and count. |
| `categoryPath` / `category` | array / string | Breadcrumb path and leaf category name. |
| `sellerName` / `sellerProfileUrl` | string | Seller / business name and profile URL. |
| `sellerRegisteredSince` | string | When the seller registered on Bazaraki. |
| `sellerIsVerified` / `sellerIsBusiness` | boolean | Verified badge / business (agency) flag. |
| `searchQuery` / `searchCategory` / `searchCity` | string | The task inputs that produced this row. |
| `scrapedAt` | string | ISO 8601 timestamp when scraped. |

> `attributes` is a **catch-all map** — keys depend on the category. Cars have `Year / Mileage / Gearbox / ...`, real estate has `Bedrooms / Area / Floor / ...`, phones have `Brand / Model / Storage / ...`. With `scrapeDetails: false` you get roughly one-third of the fields (listing-card data only) but the run is dramatically faster.

## 💡 Use cases

- **Market research** — track car prices by model/year or apartment rents by district across Cyprus.
- **Lead generation** — surface active sellers in a category and city, and isolate agencies via `sellerIsBusiness`.
- **Price tracking** — re-run on a schedule and diff `price` over time to spot movements.
- **Inventory & competitor feeds** — pull rival dealerships' or agencies' live listings.
- **Real estate analytics** — geo-cluster and map listings with `latitude` / `longitude`.
- **Dealership monitoring** — filter to verified business sellers to watch professional inventory.

## 🚀 Quick start — four ways to run

### 1) Apify Console (no code)

Open **[the Actor page](https://apify.com/logiover/bazaraki-scraper)**, click **Try for free**, give it at least one `searchQueries` keyword **or** one `categoryPaths` slug, add optional `cities`, `priceMin`/`priceMax`, `language` and `maxListings`, then **Start**. Results stream into the **Output** tab; export as CSV, JSON or Excel.

### 2) Apify CLI

```bash
npm install -g apify-cli
apify login   # paste your token from https://console.apify.com/account/integrations
apify call logiover/bazaraki-scraper --input '{
  "categoryPaths": ["car-motorbikes-boats-and-parts/cars-trucks-and-vans"],
  "cities": ["limassol"],
  "priceMax": 50000,
  "maxListings": 500
}'
```

More CLI recipes → [examples/cli.md](./examples/cli.md).

### 3) REST API (curl)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~bazaraki-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchQueries": ["iphone 15"],
    "priceMax": 900,
    "maxListings": 300
  }'
```

More API recipes (async runs, polling, CSV/Excel export) → [examples/api-curl.md](./examples/api-curl.md).

### 4) apify-client (JavaScript & Python)

**JavaScript** — see [examples/javascript.md](./examples/javascript.md):

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/bazaraki-scraper').call({
    searchQueries: ['tesla'],
    maxListings: 500,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Fetched ${items.length} Bazaraki listings`);
```

**Python** — see [examples/python.md](./examples/python.md):

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/bazaraki-scraper").call(run_input={
    "searchQueries": ["tesla"],
    "maxListings": 500,
})
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"Fetched {len(items)} Bazaraki listings")
```

## 📥 Input

All fields are optional — supply at least one `searchQueries` keyword **or** one `categoryPaths` value.

| Field | Type | Description |
| --- | --- | --- |
| `searchQueries` | array | Keywords — each is a separate task. Empty = browse categories/cities only. |
| `categoryPaths` | array | Bazaraki category slug paths (see common list below). Empty = all categories. |
| `city` | string (dropdown) | Restrict to one Cyprus district — Nicosia, Limassol, Larnaca, Paphos, Famagusta, or All Cyprus. |
| `cities` | array | *(advanced)* Scrape several districts at once (`nicosia`, `limassol`, `larnaca`, `paphos`, `famagusta`). |
| `priceMin` / `priceMax` | integer | Price filter in EUR (`0` = no bound). |
| `language` | string (dropdown) | Site language: `en`, `el` or `ru`. |
| `scrapeDetails` | boolean | Enrich each listing with detail-page data (description, attributes, GPS, seller, views). Default `true`. |
| `maxListings` | integer | Total listings cap across all tasks (`0` = unlimited). Default `200`. |
| `maxPagesPerQuery` | integer | Pages per task (Bazaraki caps results at page 500; 60 ads per page). |
| `requestDelay` | integer (ms) | Per-worker delay between requests. |
| `maxConcurrency` | integer | Parallel detail-page workers (keep 2–5). |
| `proxyConfiguration` | object | Optional Apify Proxy settings (recommended at high volume). |

> **Tip — finding a category slug:** browse [bazaraki.com](https://www.bazaraki.com), open any category, and copy the slug portion of the URL (everything after the domain, before `?`) into `categoryPaths`. Common paths: `car-motorbikes-boats-and-parts/cars-trucks-and-vans`, `real-estate-for-sale/apartments-flats-for-sale`, `real-estate-for-rent/apartments-flats-for-rent`, `electronics/mobile-phones-and-accessories/mobile-phones`, `jobs-cv`, `services/repairs-and-construction`.

### Example inputs

**Used cars in Limassol under €50k**

```json
{
  "categoryPaths": ["car-motorbikes-boats-and-parts/cars-trucks-and-vans"],
  "cities": ["limassol"],
  "priceMin": 5000,
  "priceMax": 50000,
  "language": "en",
  "scrapeDetails": true,
  "maxListings": 500
}
```

**Apartments for rent across Cyprus (lead gen)**

```json
{
  "categoryPaths": ["real-estate-for-rent/apartments-flats-for-rent"],
  "language": "en",
  "scrapeDetails": true,
  "maxListings": 1000,
  "maxPagesPerQuery": 50,
  "maxConcurrency": 3
}
```

**iPhones by keyword**

```json
{
  "searchQueries": ["iphone 15"],
  "categoryPaths": ["electronics/mobile-phones-and-accessories/mobile-phones"],
  "priceMax": 900,
  "language": "en",
  "scrapeDetails": true,
  "maxListings": 300
}
```

## 📤 Output — sample JSON item

```json
{
  "adId": "6353040",
  "detailUrl": "https://www.bazaraki.com/adv/6353040_mini-cooper-1-6l-2009/",
  "title": "Mini Cooper 1,6L 2009",
  "price": 8000,
  "priceText": "€8.000",
  "currency": "EUR",
  "isNegotiable": true,
  "location": "Nicosia, Egkomi",
  "city": "Nicosia",
  "area": "Egkomi",
  "latitude": 35.16687140000001,
  "longitude": 33.32500820000004,
  "postedDate": "Today 07:36",
  "postedAt": "2026-04-21T07:36:00.000Z",
  "viewCount": 12,
  "description": "Mini Cooper R56 JCW - 2009 | Cyprus Car ... 193,000 km ...",
  "attributes": {
    "Year": "2009",
    "Gearbox": "Manual",
    "Mileage (in km)": "193000 km",
    "Fuel type": "Petrol"
  },
  "carFeatures": ["193000 km", "Manual", "Petrol"],
  "images": ["https://cdn1.bazaraki.com/media/.../a.webp"],
  "imageCount": 10,
  "categoryPath": ["Motors", "Cars", "Mini", "Cooper"],
  "category": "Cooper",
  "sellerName": "EvoStar Motors Ltd",
  "sellerProfileUrl": "https://www.bazaraki.com/c/evostarmotors/",
  "sellerRegisteredSince": "feb, 2017",
  "sellerIsVerified": true,
  "sellerIsBusiness": true,
  "searchQuery": "mini cooper",
  "searchCategory": "car-motorbikes-boats-and-parts/cars-trucks-and-vans",
  "searchCity": "nicosia",
  "scrapedAt": "2026-04-21T12:00:00.000Z"
}
```

> Notes: `price` is `null` for "POA"/free/missing prices (the raw text stays in `priceText`). Phone numbers are not extracted — Bazaraki gates them behind a login-only endpoint. Bazaraki caps pagination at page 500 (~30k ads) per filter set; narrow by city + price + category for full coverage of large result sets.

## 🔌 Integrations & automation

- **Schedules** — run hourly, daily or weekly from the Apify Console to keep a fresh Cyprus listings dataset.
- **Webhooks** — fire a webhook on run completion to trigger your pipeline.
- **Google Sheets / Drive, Amazon S3, databases** — push results through Apify integrations.
- **Zapier, Make, n8n, Pipedream** — connect via the Apify app or REST API to push new listings into sheets, CRMs or databases.
- **REST API** — start runs, poll status and pull the dataset programmatically (see [examples/api-curl.md](./examples/api-curl.md)).

## 📦 Export formats

Every run's dataset can be exported as **CSV, JSON, JSONL, Excel (XLSX) or XML**, from the Apify Console or via the API by adding `&format=csv` (or `xlsx`, `xml`, `jsonl`) to the dataset items URL.

## ❓ FAQ

### How do I scrape Bazaraki listings?
Open the [Bazaraki Scraper](https://apify.com/logiover/bazaraki-scraper), give it a `searchQueries` keyword or a `categoryPaths` slug (plus optional city and price band), and run. Each listing is returned with price, location, attributes, images and seller data as structured JSON — no API key or login.

### Does Bazaraki have a public API? Is this a Bazaraki API alternative?
Bazaraki.com has no official public API. This Actor is an unofficial **Bazaraki API alternative** — it returns the same listing data programmatically as clean, structured JSON.

### Can I scrape Bazaraki without an API key or login?
Yes. No Bazaraki account, login or API key is required — only an Apify account. (Phone numbers stay masked because Bazaraki gates them behind a login-only endpoint.)

### How do I export Bazaraki listings to Excel or CSV?
Every run writes to an Apify dataset you can download or export as **CSV, JSON, JSONL, Excel or XML**, or pull through the dataset API — add `&format=csv` / `&format=xlsx` to the URL.

### How many results can I get?
Bazaraki returns 60 cards per listing page and caps pagination at page 500 (~30k ads) per filter set. To go beyond that on very large categories, split the run by city, price band or subcategory, then combine the datasets.

### Can I scrape Bazaraki car listings and real estate data?
Yes. Use `categoryPaths` for cars, motorbikes, apartments, houses, land and more, or `searchQueries` for keywords — ideal for Bazaraki car listings and real estate data extraction across any Cyprus district.

### How do I scrape Bazaraki listings by city or district?
Set `cities` to `nicosia`, `limassol`, `larnaca`, `paphos` or `famagusta` and the scraper maps each to its Cyprus district slug, returning listings for that area only.

### Can I filter Bazaraki ads by price range in EUR?
Yes. Set `priceMin` and `priceMax` in EUR to keep only ads inside that range — useful for tracking car or apartment prices within a specific budget.

### Does the scraper return GPS coordinates for each listing?
Yes. With `scrapeDetails` enabled, each ad includes `latitude` and `longitude` plus the full address, so you can geo-cluster Cyprus real estate or map listings directly.

### Is it free? How much does it cost?
The Actor runs on a pay-per-result model with a free tier to try it. Listing-only runs (`scrapeDetails: false`) are far cheaper and faster. See the **Pricing** tab on the [Actor page](https://apify.com/logiover/bazaraki-scraper).

## 🔗 Related actors by logiover

- **[Bien'ici (France) Real Estate Scraper](https://apify.com/logiover/bien-ici-fr-scraper-france-real-estate)** — French property listings, prices & agency leads.
- **[Willhaben (Austria) Scraper](https://apify.com/logiover/willhaben-at-scraper)** — Austria's biggest classifieds & real-estate marketplace.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)** — 180+ actors across real estate, jobs, crypto, social media & B2B data.

---

📄 **Documentation only** — this repository contains no scraper source code. The Actor runs on the Apify platform. **▶️ Run it: [apify.com/logiover/bazaraki-scraper](https://apify.com/logiover/bazaraki-scraper)**

Licensed under the [MIT License](./LICENSE) · © 2026 logiover
