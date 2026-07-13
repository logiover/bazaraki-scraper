# REST API (curl) — Bazaraki Scraper

Call the hosted [Bazaraki Scraper](https://apify.com/logiover/bazaraki-scraper) over the Apify REST API. These are **client-side** examples — replace `<YOUR_APIFY_TOKEN>` with your token from [Apify → Integrations](https://console.apify.com/account/integrations).

The Actor ID in the API is `logiover~bazaraki-scraper` (the `/` becomes `~`).

## 1. Run and get dataset items in one call (recommended)

`run-sync-get-dataset-items` starts a run and returns the dataset items in the same HTTP response.

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~bazaraki-scraper/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "categoryPaths": ["car-motorbikes-boats-and-parts/cars-trucks-and-vans"],
    "cities": ["limassol"],
    "priceMax": 50000,
    "maxListings": 500
  }'
```

Get CSV instead of JSON by adding `&format=csv` to the URL.

## 2. Start a run asynchronously

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~bazaraki-scraper/runs?token=<YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "categoryPaths": ["real-estate-for-rent/apartments-flats-for-rent"],
    "scrapeDetails": true,
    "maxListings": 1000,
    "maxPagesPerQuery": 50
  }'
```

The response includes the run `id` and `defaultDatasetId`.

## 3. Poll run status

```bash
curl "https://api.apify.com/v2/actor-runs/<RUN_ID>?token=<YOUR_APIFY_TOKEN>"
```

Wait until `"status": "SUCCEEDED"`.

## 4. Fetch dataset items

```bash
# JSON
curl "https://api.apify.com/v2/datasets/<DATASET_ID>/items?token=<YOUR_APIFY_TOKEN>"

# CSV export
curl "https://api.apify.com/v2/datasets/<DATASET_ID>/items?format=csv&token=<YOUR_APIFY_TOKEN>" -o bazaraki.csv

# Excel export
curl "https://api.apify.com/v2/datasets/<DATASET_ID>/items?format=xlsx&token=<YOUR_APIFY_TOKEN>" -o bazaraki.xlsx
```

Pagination with `&limit=` and `&offset=`, and field filtering with `&fields=adId,title,price,city,detailUrl` are supported.

## 5. Keyword search with a price cap

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~bazaraki-scraper/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "searchQueries": ["iphone 15"],
    "priceMax": 900,
    "maxListings": 300
  }'
```

API reference: https://docs.apify.com/api/v2
