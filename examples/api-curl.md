# Clutch.co Scraper — API & curl examples

Call the hosted Actor over the [Apify API](https://docs.apify.com/api/v2). Replace `YOUR_APIFY_TOKEN` with your token. These examples only call the Actor — no source code is included.

## Run synchronously and get dataset items in one call
```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~clutch-co-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "directoryUrls": ["https://clutch.co/web-developers"], "maxResults": 200 }'
```

### Return CSV
```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~clutch-co-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "category": "digital-marketing", "location": "london", "scrapeProfiles": true, "maxResults": 150 }' \
  -o agencies.csv
```

## Start an async run (large jobs)
```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~clutch-co-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "directoryUrls": [
          "https://clutch.co/seo-firms",
          "https://clutch.co/ppc"
        ],
        "scrapeProfiles": true,
        "maxResults": 800
      }'
```
The response includes the run `id` and `defaultDatasetId`.

## Poll run status
```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

## Fetch dataset items
```bash
# JSON
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&clean=true&format=json"
# Excel
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=xlsx" -o agencies.xlsx
```

## Input examples

Highest-rated IT services in the US:
```json
{ "category": "it-services", "location": "united-states", "sort": "highest_rated", "maxResults": 300 }
```

AI companies, most reviewed first:
```json
{ "category": "ai-companies", "sort": "most_reviews", "maxResults": 200 }
```

## Notes
- `format` supports `json`, `csv`, `xlsx`, `xml`, `jsonl` and `html`.
- Keep the default residential proxy configuration — Clutch requires it.
- Provide at least one `directoryUrls` entry or a `category`.
