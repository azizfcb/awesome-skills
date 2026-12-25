# Gotchas — apify-hotel-guest-reviews

Cost guardrails, error recovery, and Actor-specific quirks.

## Cost guardrails

All seven Actors use `PAY_PER_EVENT` pricing (`$0.005` actor start + per-review event charge, with lower per-review rates on Silver/Gold plans).

| Actor | Free-plan start | Free-plan per-review | Gold-plan per-review | Example (200 reviews, Free) |
|-------|-----------------|----------------------|----------------------|-----------------------------|
| `azzouzana/airbnb-reviews-scraper` | `$0.005` | `$0.00009` | `$0.00005` | `~$0.02` |
| `azzouzana/booking-reviews-scraper` | `$0.005` | `$0.0008` | `$0.0006` | `~$0.17` |
| `azzouzana/tripadvisor-reviews-scraper` | `$0.005` | `$0.0005` | `$0.0003` | `~$0.11` |
| `azzouzana/expedia-scraper` | `$0.005` | `$0.0006` | `$0.0003` | `~$0.13` |
| `azzouzana/agoda-scraper` | `$0.005` | `$0.001` | `$0.0007` | `~$0.21` |
| `azzouzana/hotels-com-reviews-scraper` | `$0.005` | `$0.0015` | `$0.0009` | `~$0.31` |
| `azzouzana/kayak-scraper` | `$0.005` | `$0.0007` | `$0.0004` | `~$0.15` |

### Confirmation thresholds

- Estimated cost **>$5** -> warn the user before starting the run.
- Estimated cost **>$20** -> require explicit user confirmation before running.
- Note that paid-event runs generally enforce at least a `$0.05` minimum `maxTotalChargeUsd` cap if a budget cap is passed.

## Common errors

| Symptom | Likely cause | Charge behavior | Fix |
|---------|--------------|-----------------|-----|
| `0` items returned | Invalid property URL or overly narrow filter (`reviewsWithPhotos: true`, `dateFrom` too recent, `minScore`/`maxScore` mismatch) | Only `$0.005` start fee applies; `0` per-review charges | Verify URL opens a valid property with reviews and broaden filter criteria |
| Fewer rows than `maxItems` | Property has fewer total reviews matching the selected language, traveler type, or season | Billed only for reviews actually returned | Drop language/season filter or increase `maxItems` |
| HTTP `403` / `429` anti-bot error | Temporary rate limiting on target travel site | Empty/failed rows are not billed per-review | Wait 2-5 minutes and rerun |

## Actor-specific notes

### `azzouzana/airbnb-reviews-scraper`
- Uses `target` and `maxReviews` (not `startUrl` / `maxItems`).
- Outputs both `comment_text` and `comment_translated` when `outputLanguage` is set.

### `azzouzana/hotels-com-reviews-scraper`
- Uses `startUrls` (array) or `searchLocation` with `maxHotelsPerSearch` and `maxReviewsPerHotel` (not `startUrl` / `maxItems`).
- Also emits `property-review-summary` events (`$0.0015` Free / `$0.001` Gold).

### `azzouzana/kayak-scraper`
- Supports `season`, `provider`, `mention`, and `searchKeywords` filters alongside `startUrl` and `maxItems`.
