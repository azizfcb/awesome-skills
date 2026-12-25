# Gotchas — apify-b2b-saas-reviews

Cost guardrails, error recovery, and Actor-specific quirks.

## Cost guardrails

All five Actors use `PAY_PER_EVENT` pricing with tiered discounts on paid Apify plans.

| Actor | Free-plan start fee | Free-plan per-item | Gold-plan per-item | Example (200 items, Free) |
|-------|---------------------|--------------------|--------------------|---------------------------|
| `azzouzana/g2-scraper` | `$0.005` | `$0.001` | `$0.0007` | `~$0.21` |
| `azzouzana/capterra-reviews-scraper` | `$0.005` | `$0.001` | `$0.0007` | `~$0.21` |
| `azzouzana/trustradius-reviews-scraper` | `$0.005` | `$0.0006` | `$0.0004` | `~$0.13` |
| `azzouzana/trustpilot-scraper` | `$0.04` | `$0.001` | `$0.0004` | `~$0.24` |
| `azzouzana/sitejabber-reviews-scraper` | `$0.005` | `$0.0006` | `$0.0004` | `~$0.13` |

### Confirmation thresholds

- Estimated cost **>$5** -> warn the user before starting the run.
- Estimated cost **>$20** -> require explicit user confirmation before running.
- Note that paid-event runs generally enforce at least a `$0.05` minimum `maxTotalChargeUsd` cap if a budget cap is passed.

## Common errors

| Symptom | Likely cause | Charge behavior | Fix |
|---------|--------------|-----------------|-----|
| `0` items returned | Invalid product URL slug or over-constrained filters (`lookbackDays` too small, `filterRepliesOnly: true`) | Only actor-start fee applies (`$0.005`, or `$0.04` on Trustpilot Free); `0` per-review charges | Open the target URL in a browser to confirm `/reviews` exists and widen `lookbackDays` / star filters |
| Run stops early below `maxItems` | Target product has fewer total reviews than `maxItems`, or filter matched fewer items | Charged only for items actually written to the dataset | Report exact count found and remove/broaden filters if full history was needed |
| HTTP `403` / `429` transient error | Upstream anti-bot rate limit spike | Failed/empty items are not billed per-item | Wait 2-5 minutes and retry with the same input or smaller concurrency |

## Actor-specific notes

### `azzouzana/g2-scraper`
- Takes a single `productUrl` string (not `startUrls`). Run once per product or loop over products cleanly.
- `starFilterCondition` and `starFilterValue` work together; omit both to collect all star ratings.

### `azzouzana/capterra-reviews-scraper`
- Accepts `profileUrls` (array) and `maxReviewsPerProfile` (not `maxItems`).
- Check the `incentivized` boolean field when summarizing scores so gift-card-incentivized reviews do not skew sentiment analysis.

### `azzouzana/trustpilot-scraper`
- Takes `company` (domain or full Trustpilot review URL) and `maxItems`.
- Higher start fee on Free (`$0.04`) makes batching one larger run (`100–500` items) much cheaper than multiple `5`-item runs.
