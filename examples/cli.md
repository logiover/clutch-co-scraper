# Clutch.co Scraper — Apify CLI examples

Client-side usage of the hosted Actor with the [Apify CLI](https://docs.apify.com/cli). No Actor source code — these commands call the Actor running on Apify.

## Install & log in
```bash
npm install -g apify-cli
apify login   # paste your Apify API token when prompted
```

## Scrape a category directory (fast listing data)
`web.json`:
```json
{ "directoryUrls": ["https://clutch.co/web-developers"], "scrapeProfiles": false, "maxResults": 200 }
```
```bash
apify call logiover/clutch-co-scraper --input-file=web.json
```

## Outreach-ready leads (profile enrichment on)
`london.json`:
```json
{ "directoryUrls": ["https://clutch.co/agencies/digital-marketing/london"], "scrapeProfiles": true, "maxResults": 150 }
```
```bash
apify call logiover/clutch-co-scraper --input-file=london.json
```

## Build a URL from category + location
`builder.json`:
```json
{ "category": "it-services", "location": "new-york", "sort": "highest_rated", "maxResults": 300 }
```
```bash
apify call logiover/clutch-co-scraper --input-file=builder.json
```

## Multiple directories in one run
`multi.json`:
```json
{
  "directoryUrls": [
    "https://clutch.co/seo-firms",
    "https://clutch.co/ppc",
    "https://clutch.co/social-media-marketing"
  ],
  "maxResults": 500
}
```
```bash
apify call logiover/clutch-co-scraper --input-file=multi.json
```

## Export the dataset
```bash
# Replace DATASET_ID with the id printed by the run
apify datasets get-items DATASET_ID --format=csv  > agencies.csv
apify datasets get-items DATASET_ID --format=json > agencies.json
```

## Tips
- Keep the default residential proxy configuration — Clutch requires it.
- Turn on `scrapeProfiles` only when you need address / founded year / social links (it's slower).
- Add more directory URLs for broader coverage instead of raising `maxResults` on one page.
