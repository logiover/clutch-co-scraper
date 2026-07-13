# Clutch.co Scraper — Python (apify-client) examples

Drive the hosted Actor from Python with the official [`apify-client`](https://docs.apify.com/api/client/python/). No Actor source code here — these snippets call the Actor on Apify.

## Install
```bash
pip install apify-client
```

## Run and iterate results
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/clutch-co-scraper").call(run_input={
    "directoryUrls": ["https://clutch.co/web-developers"],
    "maxResults": 200,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["name"], item.get("rating"), item.get("websiteUrl"))
```

## Build an outreach list into pandas
```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/clutch-co-scraper").call(run_input={
    "category": "digital-marketing",
    "location": "london",
    "scrapeProfiles": True,
    "maxResults": 150,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
df = pd.DataFrame(items)

# Only agencies with a website, sorted by rating
leads = df[df["websiteUrl"].notna()].sort_values("rating", ascending=False)
print(leads[["name", "rating", "reviewCount", "websiteUrl", "location"]].head(20))
```

## Merge multiple categories
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/clutch-co-scraper").call(run_input={
    "directoryUrls": [
        "https://clutch.co/seo-firms",
        "https://clutch.co/ppc",
    ],
    "sort": "highest_rated",
    "maxResults": 500,
})

names = [row["name"] for row in client.dataset(run["defaultDatasetId"]).iterate_items()]
print(f"{len(names)} agencies collected")
```

## Export to CSV
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/clutch-co-scraper").call(run_input={"category": "it-services", "location": "new-york", "maxResults": 300})

with open("it_services_ny.csv", "wb") as f:
    f.write(client.dataset(run["defaultDatasetId"]).download_items(item_format="csv"))
```
