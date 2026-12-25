# Gotchas — apify-ebay-reseller-comps

Cost guardrails, error recovery, and Actor-specific quirks.

## Cost guardrails

All six Actors use `PAY_PER_EVENT` pricing with tiered discounts on paid Apify plans. Enabling `fetchFullDetails: true` adds a per-item enrichment charge.

| Actor | Free start | Free base/item | Gold base/item | Enrichment (`fetchFullDetails` Free / Gold) |
|-------|------------|----------------|----------------|---------------------------------------------|
| `azzouzana/ebay-sold-comps-scraper` | `$0.005` | `$0.0006` | `$0.0003` | `+$0.0025` / `+$0.0015` |
| `azzouzana/ebay-scraper` | `$0.005` | `$0.0008` | `$0.0006` | `+$0.0020` / `+$0.0015` |
| `azzouzana/ebay-seller-store-scraper` | `$0.005` | `$0.0009` | `$0.0006` | `+$0.0025` / `+$0.0015` |
| `azzouzana/ebay-feedback-profile-scraper` | `$0.005` | `$0.0010` | `$0.0007` | N/A |
| `azzouzana/ebay-trending-products-hunter` | `$0.09` | `$0.0150` | `$0.0100` | N/A |
| `azzouzana/ebay-keywords-scraper` | `$0.005` | `$0.0004` | `$0.0002` | `+$0.00175` / `+$0.00125` (`deep expansion`) |

### Confirmation thresholds

- Estimated cost **>$5** -> warn the user before starting the run.
- Estimated cost **>$20** -> require explicit user confirmation before running.
- On `azzouzana/ebay-trending-products-hunter`, any run-charge cap below `$0.10` will fail immediately because the start event alone is `$0.09`.

## Common errors

| Symptom | Likely cause | Charge behavior | Fix |
|---------|--------------|-----------------|-----|
| `0` items returned | Overly strict `minPrice`/`maxPrice`, `minWatchers`/`minSold24Hours`, or misspelled `seller` username | Only start fee applies (`$0.005`, or `$0.09` on Trending Hunter); `0` per-item fees | Relax price/demand filters and verify `seller` username in an eBay browser URL |
| Sold comps include parts or cases | Keyword query without a floor filter (`minPrice`) | Charged for returned rows | Pass `minPrice` to exclude low-ticket accessories before analyzing median price |
| HTTP `403` / `429` transient error | Temporary eBay anti-bot throttling | Failed/empty rows are not billed per-item | Wait 2-5 minutes and rerun |

## Actor-specific notes

### `azzouzana/ebay-sold-comps-scraper` & `azzouzana/ebay-scraper`
- Both take `target` (keyword string, search URL, or item URL), not `startUrls`.
- Keep `fetchFullDetails: false` for fast price-comp runs; enable only when item-page attributes are needed.

### `azzouzana/ebay-seller-store-scraper` & `azzouzana/ebay-feedback-profile-scraper`
- Both take `seller` (username or URL).
- On feedback audits, set `excludeAutomated: true` to strip boilerplate auto-feedback and surface real buyer issues.

### `azzouzana/ebay-trending-products-hunter`
- Higher `$0.09` start fee + `$0.015`/item (Free); test with `maxItems: 20–50` first and confirm before running large batches.
