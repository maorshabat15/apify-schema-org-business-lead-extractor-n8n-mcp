# Schema.org Business Lead Extractor: n8n workflow, MCP server config & no-code integrations

> **Run it now:** [**Schema.org Business Lead Extractor on Apify Store**](https://apify.com/maor-data-labs/schema-org-business-lead-extractor). Press *Start* and get structured data in minutes.

Turn company websites into structured B2B leads: phone, email, address, geo, opening hours, social profiles and ratings from public schema.org JSON-LD, discovered via sitemap.xml.

This repository holds ready-made integrations for the Apify Actor
[`maor-data-labs/schema-org-business-lead-extractor`](https://apify.com/maor-data-labs/schema-org-business-lead-extractor), so you can push its data into **n8n, Make (Integromat), Clay, Google
Sheets, Zapier** or any **AI agent over MCP** without writing a scraper.

- `n8n-workflow.json`: import into n8n (manual or daily schedule), which runs the Actor and returns CSV
- `mcp-config.json`: connects Claude Desktop, Cursor, VS Code or any MCP client to the Actor
- No servers, proxies or browser to maintain: the Actor runs on Apify's cloud.

## What data you get

Fields include: `sourceUrl`, `entityType`, `name`, `url`, `telephone`, `address`, `geo`, `openingHours`, `priceRange`, `logo`, `scrapedAt`.

Real example record (from a live run):

```json
{
  "sourceUrl": "https://www.sweetgreen.com/locations/culver-city-the-lab",
  "entityType": "Restaurant",
  "name": "Sweetgreen - Culver City: The Lab",
  "url": "https://www.sweetgreen.com/locations/culver-city-the-lab",
  "telephone": "+13106607471",
  "address": {
    "street": "8840 Washington Blvd Suite 101",
    "city": "Culver City",
    "region": "CA",
    "postalCode": "90232",
    "country": "US"
  },
  "geo": {
    "latitude": 34.027176,
    "longitude": -118.387366
  },
  "openingHours": [
    "Sunday 10:00-22:00",
    "Monday 10:00-22:00",
    "Tuesday 10:00-22:00"
  ],
  "priceRange": "$$",
  "logo": "https://images.ctfassets.net/eum7w7yri3zr/4BP5FwyNLu8MgVTGbfJgRG/7c13e44e24083eb722e0a0e82844bf6b/1.jpg",
  "scrapedAt": "2026-12-18T19:41:26.647Z"
}
```

## How to use Schema.org Business Lead Extractor with n8n

1. Download [`n8n-workflow.json`](n8n-workflow.json) and in n8n choose **Workflows → Import from file**.
2. Open the **Run schema-org-business-lead-extractor on Apify** node and create an **HTTP Header Auth** credential:
   `Authorization` = `Bearer YOUR_APIFY_TOKEN` (get the token in Apify Console → Settings → API & Integrations).
3. Edit the JSON body (the Actor input) and run it. Results come back as items, ready for
   Google Sheets, Airtable, Postgres, Slack, HubSpot or a webhook.

The workflow calls the Apify API endpoint
`POST https://api.apify.com/v2/acts/maor-data-labs~schema-org-business-lead-extractor/run-sync-get-dataset-items`, which runs the Actor
and returns the dataset in one request.

## How to connect Schema.org Business Lead Extractor to an AI agent (MCP)

Add [`mcp-config.json`](mcp-config.json) to your MCP client (Claude Desktop `claude_desktop_config.json`,
Cursor, Windsurf, VS Code). Use the hosted Apify MCP server (`https://mcp.apify.com`) or the local
`@apify/actors-mcp-server` package. Your agent can then call the Actor as a tool ("get me the data
for these sites") and reason over fresh results.

## How to send the data to Google Sheets

- **No code:** on the [Actor page](https://apify.com/maor-data-labs/schema-org-business-lead-extractor) open *Integrations → Google Sheets* and pick a sheet.
  Every run appends rows automatically.
- **Through n8n:** replace the *Save results as CSV* node with a *Google Sheets → Append row* node.

## How to use it with Make (Integromat)

Use the official **Apify** app in Make: *Run an Actor* (`maor-data-labs/schema-org-business-lead-extractor`, synchronous), then
*Get Dataset Items* → map them to Google Sheets, HubSpot, Pipedrive or Airtable modules.

## How to enrich rows in Clay

In Clay add an **HTTP API** enrichment column:
`POST https://api.apify.com/v2/acts/maor-data-labs~schema-org-business-lead-extractor/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN`,
with a JSON body that passes the row's website/domain into the Actor input. Map the returned fields
to new columns.

## Example input

```json
{
  "startUrls": [
    {
      "url": "https://www.sweetgreen.com"
    },
    {
      "url": "https://kith.com"
    },
    {
      "url": "https://www.colourpop.com"
    },
    {
      "url": "https://www.hubspot.com"
    },
    {
      "url": "https://www.ikea.com"
    }
  ],
  "maxPagesPerSite": 10,
  "maxItems": 20,
  "entityTypes": []
}
```

## Pricing

Pay per result: **$2.00 per 1,000 results**, and you only pay for data you get. See current pricing on the [Actor page](https://apify.com/maor-data-labs/schema-org-business-lead-extractor).

## FAQ

**Do I need to code?** No. Use the Apify Console, n8n, Make, Clay or Google Sheets.
**Is the data public?** Yes. The Actor reads only publicly available, structured sources, with no login.
**Can I schedule it?** Yes. Use Apify Schedules, or the daily trigger in the n8n workflow.

---
Built and maintained by [maor-data-labs on Apify](https://apify.com/maor-data-labs).
Repository: `apify-schema-org-business-lead-extractor-n8n-mcp`. MIT licensed.

<!-- related-actors:start -->
## Related B2B Automation Actors by Maor Data Labs

Other ready-to-run Apify Actors from the same publisher, each with a free n8n workflow template:

- **[SaaS Pricing Plan Monitor](https://apify.com/maor-data-labs/saas-pricing-plan-monitor)** — track competitors’ SaaS plans, prices and limits, with a diff when they change. n8n template: [apify-saas-pricing-plan-monitor-n8n-mcp](https://github.com/maorshabat15/apify-saas-pricing-plan-monitor-n8n-mcp)
- **[Shopify App Store Vendor Leads](https://apify.com/maor-data-labs/shopify-app-store-vendor-leads)** — Shopify App Store apps with vendor, website, rating and contact details. n8n template: [apify-shopify-app-store-vendor-leads-n8n-mcp](https://github.com/maorshabat15/apify-shopify-app-store-vendor-leads-n8n-mcp)
- **[Shopify Catalog & Price Monitor](https://apify.com/maor-data-labs/shopify-b2b-catalog-monitor)** — products, prices, discounts, SKUs and stock from any Shopify store. n8n template: [apify-shopify-b2b-catalog-monitor-n8n-mcp](https://github.com/maorshabat15/apify-shopify-b2b-catalog-monitor-n8n-mcp)
- **[WooCommerce Store API Extractor](https://apify.com/maor-data-labs/woocommerce-store-api-extractor)** — products, prices and stock from WooCommerce stores, no login needed. n8n template: [apify-woocommerce-store-api-extractor-n8n-mcp](https://github.com/maorshabat15/apify-woocommerce-store-api-extractor-n8n-mcp)

All Actors: [apify.com/maor-data-labs](https://apify.com/maor-data-labs)
<!-- related-actors:end -->
