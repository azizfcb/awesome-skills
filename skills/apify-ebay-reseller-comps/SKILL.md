---
name: apify-ebay-reseller-comps
description: >-
  Research eBay sold comparables, live asking prices, trending high-demand
  products, autocomplete keywords, competitor store catalogs, and seller
  feedback profiles. Use when a user asks to check what an item actually sold
  for on eBay, compare active vs. sold prices, spot hot eBay products by
  watchers or 24-hour sales, vet an eBay seller's feedback, or audit a rival
  eBay store.
author: "azzouzana (links use the author's Apify affiliate code; routed Actors are built by the author)"
author_url: https://apify.com/azzouzana?fpr=cbgdsf&fp_sid=awesomeskills
metadata:
  category: data-extraction
  keywords: "ebay sold comps, ebay pricing, ebay seller feedback, ebay store scraper, ebay trending products, ebay keywords, reseller comps, marketplace arbitrage"
---

# eBay Sold Comps, Seller Vetting & Reseller Intelligence

Run end-to-end eBay pricing and reseller research: compare **actual sold prices** against live asking prices, discover high-demand products (watchers, carts, 24h sold), expand eBay SEO keywords, and vet competitor stores and seller feedback profiles.

Disclosure: links use the author's Apify affiliate code (`?fpr=cbgdsf&fp_sid=awesomeskills`); all six routed `azzouzana/*` Actors are built by the author.

## Example prompts

Prompts this skill handles:

- "Check what used iPhone 15 Pro 256GB units actually sold for on eBay US in the last batch of comps."
- "Compare live asking prices vs. sold comps for Herman Miller Aeron chairs with free shipping."
- "Audit eBay seller `techvault_deals` store catalog and pull their negative/neutral feedback comments."
- "Find trending eBay products for 'espresso machine' with at least 20 watchers and 24-hour sales."
- "Expand eBay autocomplete keywords for 'vintage camera' on eBay UK."

Refuse and redirect (out of scope):

- **Amazon, Walmart, AliExpress, or Shopify price tracking** -> use `apify-ecommerce` or `apify-price-drop-tracker` instead.
- **Cross-border 1688 / Alibaba wholesale sourcing** -> use `apify-cross-border-sourcing` instead.
- **Real-time automated price-alert cron monitoring** -> not handled here without explicit user scheduling setup.

## Prerequisites

- Apify account ([sign up](https://apify.com/sign-up?fpr=cbgdsf&fp_sid=awesomeskills))
- Authentication via one of:
  - `apify login` (OAuth, if using the Apify CLI)
  - `APIFY_TOKEN` environment variable
  - Token from [Apify Console -> Settings -> Integrations](https://console.apify.com/settings/integrations)

## Actor routing & live pricing

*All routed Actors are pay-per-event (`PAY_PER_EVENT`) and built by `azzouzana`.*

| Job | Actor ID | Free-plan rate | Gold-plan rate | Enrichment / Notes |
|-----|----------|----------------|----------------|--------------------|
| **Sold Comps** | [`azzouzana/ebay-sold-comps-scraper`](https://apify.com/azzouzana/ebay-sold-comps-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0006`/item (`$0.60/1K`) | `$0.005` start + `$0.0003`/item (`$0.30/1K`) | `fetchFullDetails: true` adds `$0.0025`/item Free (`$0.0015` Gold) |
| **Live Listings** | [`azzouzana/ebay-scraper`](https://apify.com/azzouzana/ebay-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0008`/item (`$0.80/1K`) | `$0.005` start + `$0.0006`/item (`$0.60/1K`) | `fetchFullDetails: true` adds `$0.002`/item Free (`$0.0015` Gold) |
| **Seller Store** | [`azzouzana/ebay-seller-store-scraper`](https://apify.com/azzouzana/ebay-seller-store-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0009`/item (`$0.90/1K`) | `$0.005` start + `$0.0006`/item (`$0.60/1K`) | `fetchFullDetails: true` adds `$0.0025`/item Free (`$0.0015` Gold) |
| **Seller Feedback** | [`azzouzana/ebay-feedback-profile-scraper`](https://apify.com/azzouzana/ebay-feedback-profile-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.001`/item (`$1.00/1K`) | `$0.005` start + `$0.0007`/item (`$0.70/1K`) | Filter by `rating`, `receivedAs`, `excludeAutomated` |
| **Trending Hunter** | [`azzouzana/ebay-trending-products-hunter`](https://apify.com/azzouzana/ebay-trending-products-hunter?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.09` start + `$0.015`/item (`$15/1K`) | `$0.09` start + `$0.010`/item (`$10/1K`) | Filters by `minWatchers`, `minInCart`, `minSold24Hours` |
| **Keywords SEO** | [`azzouzana/ebay-keywords-scraper`](https://apify.com/azzouzana/ebay-keywords-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0004`/item (`$0.40/1K`) | `$0.005` start + `$0.0002`/item (`$0.20/1K`) | Deep expansion adds `$0.00175`/item Free (`$0.00125` Gold) |

## Workflow

1. **Select the right eBay Actor(s) for the reseller task:**
   - **Pricing comps:** run `azzouzana/ebay-sold-comps-scraper` (for realized sale prices) alongside `azzouzana/ebay-scraper` (for active asking prices).
   - **Competitor & supplier vetting:** run `azzouzana/ebay-seller-store-scraper` to inspect active inventory and `azzouzana/ebay-feedback-profile-scraper` to audit buyer complaints.
   - **Product & keyword discovery:** run `azzouzana/ebay-keywords-scraper` for cheap autocomplete research or `azzouzana/ebay-trending-products-hunter` for watcher/cart/24h velocity filtering.
2. **Build valid inputs using live schemas (keep `fetchFullDetails: false` unless item descriptions/variations are needed):**
   - **Sold Comps / Live Scraper:** pass `target` (keyword, search URL, or item URL), `maxItems`, optional `condition`, `buyingFormat`, `minPrice`, `maxPrice`, `freeShipping`, `marketplace`, `sortBy` (plus `includeUnsold` on sold comps).
   - **Seller Store:** pass `seller` (username or store URL), `maxItems`, optional `storeCategory`, `inStockOnly`, `minPrice`, `maxPrice`, `marketplace`.
   - **Seller Feedback:** pass `seller`, `maxItems`, optional `sortOrder`, `rating`, `receivedAs`, `imagesOnly`, `excludeAutomated`.
   - **Trending Hunter:** pass `target`, `maxItems`, plus demand thresholds `minWatchers`, `minInCart`, `minSold24Hours`, `demandMatchMode`, `discountOnly`.
   - **Keywords Scraper:** pass `keywords` or `startUrl`, `maxItems`, `marketplace`, and optional `fetchFullDetails`.
3. **Estimate cost before running:**
   - Example: `200` sold comps with `fetchFullDetails: false` on Free = `$0.005` + `200 × $0.0006` = `~$0.13`. Turning `fetchFullDetails: true` raises it to `~$0.63`.
   - `50` trending products on Free = `$0.09` + `50 × $0.015` = `~$0.84`.
   - Warn if estimated cost is `>$5`, require confirmation `>$20`, and keep any run budget cap at least `$0.05` (or `$0.15+` on Trending Hunter).
4. **Compute and deliver actionable comps:**
   - Read key fields directly (`price`, `priceDisplay`, `originalPrice`, `discountText`, `currency`, `condition`, `buyingFormat`, `bidCount`, `favoritesCount`, `deliverySummary`, `epid`, `keyword`, `searchUrl`).
   - Deliver: (a) dataset count & Apify run/dataset link, (b) sold vs. active median, min, and max price (excluding outliers/parts-only lots), (c) sell-through / velocity indicators (`bidCount`, `favoritesCount`), and (d) seller feedback risk summary when vetting stores.

## Calling Actors — choose your interface

### Option A: Apify CLI (recommended for portability)

    # Example: Sold comps check (keep fetchFullDetails false for fast/cheap comps)
    apify actors call "azzouzana/ebay-sold-comps-scraper" \
      -i '{"target":"Herman Miller Aeron","maxItems":50,"fetchFullDetails":false}' \
      --json \
      --user-agent apify-awesome-skills/apify-ebay-reseller-comps \
      2>/dev/null

    # Fetch Actor input schema before calling
    apify actors info "azzouzana/ebay-sold-comps-scraper" --input --json \
      --user-agent apify-awesome-skills/apify-ebay-reseller-comps 2>/dev/null

    # Fetch dataset items
    apify datasets get-items DATASET_ID --format json \
      --user-agent apify-awesome-skills/apify-ebay-reseller-comps 2>/dev/null

### Option B: Apify MCP connector

Hosted MCP server at <https://mcp.apify.com>.

## Troubleshooting

- **Sold comps cost jumped unexpectedly:** `fetchFullDetails: true` triggers a `$0.0025`/item enrichment charge on top of the `$0.0006` row fee; leave `fetchFullDetails: false` unless item-page specifics are required.
- **`0` items on Trending Hunter:** Combined thresholds (`minWatchers` + `minInCart` + `minSold24Hours`) can be too strict for niche queries; switch `demandMatchMode` or lower one threshold.
- **Mixed accessories/parts skewing sold prices:** Set `minPrice` above accessory/replacement-part prices before calculating median comps.
- For detailed cost guardrails and error recovery, see [references/gotchas.md](references/gotchas.md).
