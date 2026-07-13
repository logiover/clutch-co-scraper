# Clutch.co Scraper — JavaScript (apify-client) examples

Drive the hosted Actor from Node.js with the official [`apify-client`](https://docs.apify.com/api/client/js/). No Actor source code here — these snippets call the Actor on Apify.

## Install
```bash
npm install apify-client
```

## Run and read results
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/clutch-co-scraper').call({
  directoryUrls: ['https://clutch.co/web-developers'],
  maxResults: 200,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Fetched ${items.length} agencies`);
console.log(items[0].name, items[0].rating, items[0].websiteUrl);
```

## Outreach-ready leads with profile enrichment
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/clutch-co-scraper').call({
  category: 'digital-marketing',
  location: 'london',
  scrapeProfiles: true,
  maxResults: 150,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

// Keep only agencies with a website and a LinkedIn link
const leads = items
  .filter((a) => a.websiteUrl && (a.socialLinks || []).some((l) => l.includes('linkedin')))
  .map((a) => ({ name: a.name, website: a.websiteUrl, rating: a.rating, city: a.location }));
console.log(`${leads.length} outreach-ready leads`);
```

## Merge several categories into one list
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/clutch-co-scraper').call({
  directoryUrls: [
    'https://clutch.co/seo-firms',
    'https://clutch.co/ppc',
    'https://clutch.co/content-marketing',
  ],
  sort: 'highest_rated',
  maxResults: 600,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`${items.length} marketing agencies across 3 categories`);
```

## Export to CSV
```javascript
import { writeFileSync } from 'node:fs';
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/clutch-co-scraper').call({ category: 'it-services', location: 'new-york', maxResults: 300 });

const csv = await client.dataset(run.defaultDatasetId).downloadItems('csv');
writeFileSync('it_services_ny.csv', csv);
```
