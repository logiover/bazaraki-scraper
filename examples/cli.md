# Apify CLI — Bazaraki Scraper

Run the [Bazaraki Scraper](https://apify.com/logiover/bazaraki-scraper) from your terminal with the Apify CLI. These are **client-side** usage examples for the hosted Actor.

## Install & authenticate

```bash
npm install -g apify-cli
apify login   # paste your token from https://console.apify.com/account/integrations
```

## Cars in a district under a price cap

```bash
apify call logiover/bazaraki-scraper --input '{
  "categoryPaths": ["car-motorbikes-boats-and-parts/cars-trucks-and-vans"],
  "cities": ["limassol"],
  "priceMin": 5000,
  "priceMax": 50000,
  "language": "en",
  "scrapeDetails": true,
  "maxListings": 500
}'
```

## Search by keyword

```bash
apify call logiover/bazaraki-scraper --input '{
  "searchQueries": ["iphone 15"],
  "categoryPaths": ["electronics/mobile-phones-and-accessories/mobile-phones"],
  "priceMax": 900,
  "maxListings": 300
}'
```

## Run with an input file (real estate, high volume)

Create `input.json`:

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

Run it:

```bash
apify call logiover/bazaraki-scraper --input-file input.json
```

## Export the dataset of a finished run

`apify call` prints the run and dataset IDs. Fetch the results:

```bash
# CSV
curl "https://api.apify.com/v2/datasets/<DATASET_ID>/items?format=csv&token=<YOUR_APIFY_TOKEN>" -o bazaraki.csv

# Excel
curl "https://api.apify.com/v2/datasets/<DATASET_ID>/items?format=xlsx&token=<YOUR_APIFY_TOKEN>" -o bazaraki.xlsx
```

Common flags:

- `--input '<json>'` — inline input JSON.
- `--input-file <path>` — read input from a file.
- `--silent` — suppress progress logs.

Docs: https://docs.apify.com/cli
