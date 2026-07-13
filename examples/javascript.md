# JavaScript / Node.js — Bazaraki Scraper

Call the hosted [Bazaraki Scraper](https://apify.com/logiover/bazaraki-scraper) with the official [`apify-client`](https://docs.apify.com/api/client/js/) for JavaScript. These are **client-side** usage examples for the Actor on Apify.

## Install

```bash
npm install apify-client
```

## Run the Actor and read results

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const input = {
    categoryPaths: ['car-motorbikes-boats-and-parts/cars-trucks-and-vans'],
    cities: ['limassol'],
    priceMax: 50000,
    scrapeDetails: true,
    maxListings: 500,
};

const run = await client.actor('logiover/bazaraki-scraper').call(input);

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Fetched ${items.length} Bazaraki listings`);

// Cheapest 10 priced listings
items
    .filter((i) => typeof i.price === 'number')
    .sort((a, b) => a.price - b.price)
    .slice(0, 10)
    .forEach((i) => console.log(`${i.priceText}  ${i.title}  — ${i.city}\n${i.detailUrl}`));
```

## Isolate business sellers (dealerships / agencies)

```javascript
const { items } = await client.dataset(run.defaultDatasetId).listItems();
const dealers = items.filter((i) => i.sellerIsBusiness);
console.log(`${dealers.length} listings from business sellers`);
console.log([...new Set(dealers.map((d) => d.sellerName))].slice(0, 10));
```

## Stream large datasets page by page

```javascript
let offset = 0;
const limit = 1000;
while (true) {
    const { items } = await client
        .dataset(run.defaultDatasetId)
        .listItems({ offset, limit });
    if (items.length === 0) break;
    // process(items)
    offset += items.length;
}
```

Client docs: https://docs.apify.com/api/client/js/
