---
name: apify-hotel-guest-reviews
description: >-
  Extract and compare hotel, resort, and vacation rental guest reviews across
  Booking.com, Airbnb, TripAdvisor, Expedia, Agoda, Hotels.com, and Kayak. Use
  when a user asks to audit hotel guest sentiment, compare property ratings by
  traveler type or season, extract photo reviews and management replies, or
  identify recurring cleanliness, noise, and check-in complaints.
author: "azzouzana (links use the author's Apify affiliate code; routed Actors are built by the author)"
author_url: https://apify.com/azzouzana?fpr=cbgdsf&fp_sid=awesomeskills
metadata:
  category: data-extraction
  keywords: "hotel reviews, airbnb reviews, booking.com reviews, tripadvisor reviews, expedia reviews, agoda reviews, hotels.com reviews, kayak reviews, guest sentiment, hospitality analytics"
---

# Hotel & Vacation Rental Guest Reviews

Extract structured guest reviews, traveler-type breakdowns, photo reviews, translated comments, and property management replies across **Booking.com**, **Airbnb**, **TripAdvisor**, **Expedia**, **Agoda**, **Hotels.com**, and **Kayak**.

Disclosure: links use the author's Apify affiliate code (`?fpr=cbgdsf&fp_sid=awesomeskills`); all seven routed `azzouzana/*` Actors are built by the author.

## Example prompts

Prompts this skill handles:

- "Pull the last 100 Airbnb reviews for this listing and summarize cleanliness, noise, and check-in complaints."
- "Compare Booking.com and TripAdvisor guest reviews for this hotel filtered to couples and business travelers."
- "Extract Expedia reviews with photos and management replies for our hotel."
- "Audit Agoda and Hotels.com reviews for three resort properties in Phuket filtered by rating and language."
- "Check Kayak hotel reviews mentioning breakfast or Wi-Fi for this property."

Refuse and redirect (out of scope):

- **Live hotel nightly room rates / availability search** -> use `apify-hotel-price-research` instead.
- **Restaurant, dining, and food delivery reviews** (OpenTable, DoorDash, UberEats) -> not handled here.
- **B2B SaaS / software reviews** (G2, Capterra, TrustRadius, Trustpilot) -> use `apify-b2b-saas-reviews` instead.
- **Employer / workplace reviews** (Glassdoor, Kununu) -> use `apify-jobs-data` instead.

## Prerequisites

- Apify account ([sign up](https://apify.com/sign-up?fpr=cbgdsf&fp_sid=awesomeskills))
- Authentication via one of:
  - `apify login` (OAuth, if using the Apify CLI)
  - `APIFY_TOKEN` environment variable
  - Token from [Apify Console -> Settings -> Integrations](https://console.apify.com/settings/integrations)

## Actor routing & live pricing

*All routed Actors are pay-per-event (`PAY_PER_EVENT`) and built by `azzouzana`.*

| Platform | Actor ID | Free-plan rate | Gold-plan rate | Best for |
|----------|----------|----------------|----------------|----------|
| **Airbnb** | [`azzouzana/airbnb-reviews-scraper`](https://apify.com/azzouzana/airbnb-reviews-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.00009`/review (`$0.09/1K`) | `$0.005` start + `$0.00005`/review (`$0.05/1K`) | Short-term rentals & hosts (`rating_overall`, `comment_translated`, `responseFilter`) |
| **Booking.com** | [`azzouzana/booking-reviews-scraper`](https://apify.com/azzouzana/booking-reviews-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0008`/review (`$0.80/1K`) | `$0.005` start + `$0.0006`/review (`$0.60/1K`) | Hotels filtered by `customerTypes`, `languages`, `timesOfYear`, `minScore`/`maxScore` |
| **TripAdvisor** | [`azzouzana/tripadvisor-reviews-scraper`](https://apify.com/azzouzana/tripadvisor-reviews-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0005`/review (`$0.50/1K`) | `$0.005` start + `$0.0003`/review (`$0.30/1K`) | Hotels & attractions by `travelerType`, `rating`, `timeOfYear`, `searchKeywords` |
| **Expedia** | [`azzouzana/expedia-scraper`](https://apify.com/azzouzana/expedia-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0006`/review (`$0.60/1K`) | `$0.005` start + `$0.0003`/review (`$0.30/1K`) | Hotel `sentiments`, `reviewsWithPhotos`, `travelerType`, `managementResponses` |
| **Agoda** | [`azzouzana/agoda-scraper`](https://apify.com/azzouzana/agoda-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.001`/review (`$1.00/1K`) | `$0.005` start + `$0.0007`/review (`$0.70/1K`) | APAC & global hotels by `travelerType`, `guestRating`, `reviewLanguage`, `reviewSource` |
| **Hotels.com** | [`azzouzana/hotels-com-reviews-scraper`](https://apify.com/azzouzana/hotels-com-reviews-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0015`/review (`$1.50/1K`) | `$0.005` start + `$0.0009`/review (`$0.90/1K`) | Hotel URLs or `searchLocation`, `storefront`, `translate`, `property-review-summary` |
| **Kayak** | [`azzouzana/kayak-scraper`](https://apify.com/azzouzana/kayak-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0007`/review (`$0.70/1K`) | `$0.005` start + `$0.0004`/review (`$0.40/1K`) | Hotel reviews filtered by `season`, `provider`, `mention`, `searchKeywords` |

## Workflow

1. **Choose the right OTA / rental platform Actor(s):**
   - **Hotels & resorts:** pick from `azzouzana/booking-reviews-scraper`, `azzouzana/tripadvisor-reviews-scraper`, `azzouzana/expedia-scraper`, `azzouzana/agoda-scraper`, `azzouzana/hotels-com-reviews-scraper`, or `azzouzana/kayak-scraper`.
   - **Vacation rentals & Airbnb hosts:** use `azzouzana/airbnb-reviews-scraper`.
2. **Build valid inputs using live schemas (always set a review cap):**
   - **Airbnb:** `target` (listing or host URL/ID), `maxReviews`, optional `sorting`, `minRating`/`maxRating`, `dateFrom`, `outputLanguage`, `keyword`, `responseFilter`.
   - **Booking.com:** `startUrl`, `maxItems`, optional `customerTypes`, `languages`, `timesOfYear`, `minScore`, `maxScore`, `searchText`.
   - **TripAdvisor:** `startUrl`, `maxItems`, optional `sortBy`, `travelerType`, `rating`, `timeOfYear`, `language`, `searchKeywords`.
   - **Expedia:** `startUrl`, `maxItems`, optional `sortBy`, `travelerType`, `reviewsWithPhotos`, `searchKeywords`.
   - **Agoda:** `startUrl`, `maxItems`, optional `sortBy`, `travelerType`, `guestRating`, `timeOfYear`, `reviewLanguage`, `reviewSource`.
   - **Hotels.com:** `startUrls` or `searchLocation`, `maxHotelsPerSearch`, `maxReviewsPerHotel`, optional `travelerType`, `reviewsFrom`, `minReviewRating`, `storefront`, `outputMode`, `translate`.
   - **Kayak:** `startUrl`, `maxItems`, optional `sortBy`, `travelerType`, `rating`, `season`, `provider`, `searchKeywords`, `mention`.
3. **Estimate cost before running:**
   - Example: `500` Airbnb reviews on Free = `$0.005` + `500 × $0.00009` = `~$0.05`.
   - `300` Booking.com reviews on Free = `$0.005` + `300 × $0.0008` = `~$0.25`.
   - Warn if estimated cost is `>$5`, require confirmation `>$20`, and set any run budget cap at least `$0.05`.
4. **Analyze and deliver structured guest insights:**
   - Read platform-specific fields directly:
     - **Airbnb:** `rating_overall`, `comment_text`, `comment_translated`, `listing_title`, `created_at`.
     - **Expedia:** `summary`, `sentiments`, `review`, `managementResponses`, `tripSummary`.
     - **Agoda:** `rating`, `formattedRating`, `checkInDateMonthAndYear`, `helpfulVotes`, `providerId`.
   - Deliver: (a) dataset item count + run/dataset link, (b) top recurring praise vs. complaint themes by traveler type/season, (c) multi-OTA score comparison, and (d) host/management reply rate.

## Calling Actors — choose your interface

### Option A: Apify CLI (recommended for portability)

    # Example: Expedia reviews with photos
    apify actors call "azzouzana/expedia-scraper" \
      -i '{"startUrl":"https://www.expedia.com/Paris-Hotels-Hotel-Eiffel-Turenne.h194232.Hotel-Information","maxItems":50,"sortBy":"most_recent"}' \
      --json \
      --user-agent apify-awesome-skills/apify-hotel-guest-reviews \
      2>/dev/null

    # Fetch Actor input schema before calling
    apify actors info "azzouzana/booking-reviews-scraper" --input --json \
      --user-agent apify-awesome-skills/apify-hotel-guest-reviews 2>/dev/null

    # Fetch dataset items
    apify datasets get-items DATASET_ID --format json \
      --user-agent apify-awesome-skills/apify-hotel-guest-reviews 2>/dev/null

### Option B: Apify MCP connector

Hosted MCP server at <https://mcp.apify.com>.

## Troubleshooting

- **Empty dataset (`0` items):** Confirm `startUrl` / `target` points directly to a property page (not a city search page unless using `searchLocation` on Hotels.com) and relax narrow filters (`reviewsWithPhotos`, `timesOfYear`, `minRating`/`maxRating`, `dateFrom`).
- **Unexpected extra charge on Hotels.com:** `azzouzana/hotels-com-reviews-scraper` also bills a `property-review-summary` event (`$0.0015` Free / `$0.001` Gold) when summary mode is enabled; keep `maxHotelsPerSearch` small when using `searchLocation`.
- **Transient HTTP `403`/`429` blocks:** Wait 2-5 minutes and retry; failed/empty rows are not billed per-review.
- For detailed cost guardrails and error recovery, see [references/gotchas.md](references/gotchas.md).
