# Realestate.co.nz Scraper

Extract structured data from [realestate.co.nz](https://realestate.co.nz) — realestate.co.nz — New Zealand's property portal. Get the council valuation and sales history behind every address, school zones and open homes, plus each listing's price and the agent's email and phone.

**[Realestate.co.nz Scraper on Apify →](https://apify.com/blackfalcondata/realestate-co-nz-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 🏷️ listing type, ↕️ sort order, description format, and more.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 100.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from realestate.co.nz on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from realestate.co.nz.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**Lead generation**
Extract contact details alongside listings to build targeted outreach lists for sales teams, partnerships, or B2B prospecting.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "category": "res_sale",
  "region": "Auckland",
  "propertyType": "House",
  "minBedrooms": 3,
  "includeValuation": true,
  "maxResults": 25
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `category` | enum | `"res_sale"` | What kind of listings to collect. Use a JSON array for several at once, e.g. ["res_sale","res_rent"]. |
| `region` | string | — | Region name, e.g. "Auckland" or "Otago". Pass a JSON array to cover several at once, e.g. ["Auckland","Waikato"]. Leave every location field empty to search all of New Zealand. |
| `district` | string | — | District name, e.g. "Auckland City" or "Christchurch City". A JSON array covers several districts in one run. |
| `suburb` | string | — | Suburb name, e.g. "Ponsonby". Pass a JSON array to cover a shortlist. Some suburb names repeat around the country — every match is searched. |
| `query` | string | — | Optional free-text keyword, e.g. "waterfront" or "renovated". Leave empty to browse everything in the selected area. |
| `startUrls` | array | `[]` | Paste search URLs from the site, e.g. https://www.realestate.co.nz/residential/sale/auckland/auckland-city. Each becomes its own search; results are merged and deduplicated. When provided, these replace the fields above. |
| `minPrice` | integer | — | Minimum price in NZD — weekly rent when the listing type is a rental. |
| `maxPrice` | integer | — | Maximum price in NZD (weekly rent for rentals). Listings advertised as "Auction" or "Deadline Sale" carry no number, so a price filter leaves them out. |
| `propertyType` | string | — | e.g. "House", "Apartment", "Townhouse", "Unit", "Section". A JSON array selects more than one. Which types exist depends on the listing type selected above. |
| `minBedrooms` | integer | — | Only listings with at least this many bedrooms. |
| `maxBedrooms` | integer | — | Only listings with at most this many bedrooms. |
| `minBathrooms` | integer | — | Only listings with at least this many bathrooms. |
| `maxBathrooms` | integer | — | Only listings with at most this many bathrooms. |
| `minCarparks` | integer | — | Only listings with at least this many carparks, counting garages, carports and open spaces. |
| `minLandArea` | integer | — | Minimum land area in square metres. |
| `maxLandArea` | integer | — | Maximum land area in square metres. |
| `minFloorArea` | integer | — | Minimum floor area in square metres. |
| `maxFloorArea` | integer | — | Maximum floor area in square metres. |
| `hasSwimmingPool` | boolean | `false` | Only listings with a swimming pool. |
| `isNewConstruction` | boolean | `false` | Only newly built properties. |
| `isCoastalWaterfront` | boolean | `false` | Only properties on the coast or waterfront. |
| `isMortgageeSale` | boolean | `false` | Forced sales by a lender — often priced below market. |
| `isOpenHome` | boolean | `false` | Only listings with an open home coming up. |
| `petsAllowed` | boolean | `false` | Rentals only. |
| `includeNearbySuburbs` | boolean | `false` | Widen a suburb search to neighbouring suburbs. |
| `priceChangedSince` | string | — | Only listings whose asking price changed on or after this date (YYYY-MM-DD). Use it to track price drops. |
| `geoBoundingBox` | string | — | Search inside a map rectangle: "lat,lng\|lat,lng" giving the north-west corner then the south-east corner, e.g. "-36.8,174.7\|-36.9,174.9". |
| `sort` | enum | — | How results are ordered. Listings advertised without a number ("Auction", "Deadline Sale") group together when sorting by price. |
| `maxResults` | integer | `25` | Maximum listings to return (0 = as many as possible). |
| `includeValuation` | boolean | `true` | Add the council valuation (RV/CV), the estimated value, past sales and building age to each listing. Adds roughly a minute per 1,000 listings, and costs extra only for listings that come back with valuation data. Turn it off for the fastest, cheapest run. |
| `descriptionMaxLength` | integer | `0` | Truncate the description to N characters. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `descriptionFormat` | enum | `"all"` | Pick a single description representation. `all` keeps every variant; `text` / `html` / `markdown` drop the others. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against the previous run and label each listing NEW, UPDATED, UNCHANGED or EXPIRED. The state key is optional — it is derived from your search settings, so different filters never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search. Leave empty to generate one from the search inputs. |
| `emitUnchanged` | boolean | `false` | When incremental mode is on, also return listings that have not changed since the last run. |
| `emitExpired` | boolean | `false` | When incremental mode is on, also return listings that have disappeared since the last run, marked EXPIRED. |
| `skipReposts` | boolean | `false` | When incremental mode is on, drop properties that were withdrawn and listed again under a new ID. Every record is flagged either way, so leave this off to see them. |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `notificationLimit` | integer | `5` | Maximum number of listings included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When incremental mode is on, only send notifications for NEW and UPDATED listings. Has no effect otherwise. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "6421234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 93-field schema. Missing values are `null` — never omitted.

- `listingId`
- `listingKey`
- `propertyShortId`
- `title`
- `url`
- `category`
- `propertyType`
- `listingStatus`
- `titleType`
- `description`
- `descriptionText`
- `descriptionHtml`
- `descriptionMarkdown`
- `priceText`
- `priceValue`
- `priceCurrency`
- `priceCode`
- `priceHistory`
- `ratesAmount`
- `ratesPeriod`
- `bodyCorpLevyAmount`
- `bodyCorpLevyPeriod`
- `auctionDate`
- `auctionLocation`
- `deadlineDate`
- `deadlineLocation`
- `tenderDate`
- `tenderLocation`
- `openHomes`
- `address`
- `displayAddress`
- `unitNumber`
- `streetNumber`
- `streetName`
- `buildingName`
- `suburb`
- `district`
- `region`
- `postcode`
- `latitude`
- `longitude`
- `bedrooms`
- `bathrooms`
- `bathroomsMain`
- `bathroomsEnsuite`
- `bathroomsFull`
- `bathroomsWc`
- `floorArea`
- `floorAreaUnit`
- `landArea`
- `landAreaUnit`
- `parkingGarage`
- `parkingCovered`
- `parkingOther`
- `livingAreas`
- `studies`
- `storeys`
- `hasSwimmingPool`
- `isNewConstruction`
- `isCoastalWaterfront`
- `isMortgageeSale`
- `isPrivateListing`
- `maxTenants`
- `otherFeatures`
- `imageUrl`
- `galleryUrls`
- `floorplanUrls`
- `videoUrls`
- `virtualTourUrls`
- `additionalWebsiteUrls`
- `schools`
- `childCares`
- `agents`
- `office`
- `sellerName`
- `sellerUrl`
- `sellerWebsite`
- `contactEmail`
- `contactPhone`
- `estimatedValue`
- `councilValuation`
- `salesHistory`
- `lastSale`
- `buildingAge`
- `nearbyRecentSales`
- `publishedAt`
- `createdAt`
- `searchQuery`
- `contentQuality`
- `contentHash`
- `changeType`
- `scrapedAt`
- `source`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "listingId": "b27fb5a61d13e123629cc694c636860ff73fdb193ae779374bad9abdcfe9472c",
  "listingKey": "01435",
  "propertyShortId": "jwq2x8vxc",
  "title": "Move in, live beautifully",
  "url": "https://www.realestate.co.nz/43082994/residential/sale/3-norfolk-street-ponsonby",
  "category": "res_sale",
  "propertyType": "House",
  "listingStatus": "active",
  "titleType": 1,
  "description": "<p>Behind its timeless villa façade lies something truly unexpected.<br /><br />Completely reimagined, this is a residence where every finish, fixture and detail has been elevated.…",
  "descriptionText": null,
  "descriptionHtml": "<p>Behind its timeless villa façade lies something truly unexpected.<br /><br />Completely reimagined, this is a residence where every finish, fixture and detail has been elevated.…"
}
```

*Truncated — full records contain 93 fields. See Output fields for the complete schema.*

**[Try Realestate.co.nz Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/realestate-co-nz-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Run start | $0.005 |
| Property listing | $0.0004 |
| Valuation & sales history | $0.001 |

See the [actor on Apify](https://apify.com/blackfalcondata/realestate-co-nz-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape realestate.co.nz?**
Use this actor on Apify to extract structured data from realestate.co.nz. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get realestate.co.nz data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape realestate.co.nz?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check realestate.co.nz's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Realestate.co.nz Scraper](https://apify.com/blackfalcondata/realestate-co-nz-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 07*
