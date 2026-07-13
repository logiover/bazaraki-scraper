# Python — Bazaraki Scraper

Call the hosted [Bazaraki Scraper](https://apify.com/logiover/bazaraki-scraper) with the official [`apify-client`](https://docs.apify.com/api/client/python/) for Python. These are **client-side** usage examples for the Actor on Apify.

## Install

```bash
pip install apify-client
```

## Run the Actor and read results

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run_input = {
    "categoryPaths": ["car-motorbikes-boats-and-parts/cars-trucks-and-vans"],
    "cities": ["limassol"],
    "priceMax": 50000,
    "scrapeDetails": True,
    "maxListings": 500,
}

run = client.actor("logiover/bazaraki-scraper").call(run_input=run_input)

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"Fetched {len(items)} Bazaraki listings")

# Cheapest 10 priced listings
priced = [i for i in items if isinstance(i.get("price"), (int, float))]
for i in sorted(priced, key=lambda i: i["price"])[:10]:
    print(f"{i.get('priceText')}  {i.get('title')}  — {i.get('city')}")
    print(i.get("detailUrl"))
```

## Isolate business sellers (dealerships / agencies)

```python
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
dealers = [i for i in items if i.get("sellerIsBusiness")]
print(f"{len(dealers)} listings from business sellers")
print(sorted({d.get("sellerName") for d in dealers})[:10])
```

## Export to a pandas DataFrame / CSV

```python
import pandas as pd

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(items)
df.to_csv("bazaraki.csv", index=False)
print(df[["adId", "title", "price", "city", "detailUrl"]].head())
```

Client docs: https://docs.apify.com/api/client/python/
