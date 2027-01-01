---
name: apify-b2b-saas-reviews
description: >-
  Extract and compare B2B software, SaaS, and vendor company reviews across G2,
  Capterra, TrustRadius, Trustpilot, Sitejabber, and Glassdoor. Use when a user
  asks to analyze product pros and cons, mine competitor switching triggers,
  check 1-to-3 star complaints, audit vendor company culture on Glassdoor, or
  benchmark SaaS customer sentiment.
author: "azzouzana (links use the author's Apify affiliate code; routed Actors are built by the author)"
author_url: https://apify.com/azzouzana?fpr=cbgdsf&fp_sid=awesomeskills
metadata:
  category: data-extraction
  keywords: "g2 reviews, capterra reviews, trustradius, trustpilot, sitejabber, glassdoor reviews, saas reviews, b2b software sentiment, competitor pain points"
---

# B2B SaaS & Software Reviews Intelligence

Compare verified user reviews, pros/cons, star ratings, NPS signals, and vendor company reviews across **G2**, **Capterra**, **TrustRadius**, **Trustpilot**, **Sitejabber**, and **Glassdoor** using Apify Actors.

Disclosure: links use the author's Apify affiliate code (`?fpr=cbgdsf&fp_sid=awesomeskills`); all six routed `azzouzana/*` Actors are built by the author.

## Example prompts

Prompts this skill handles:

- "Pull the last 90 days of 1-to-3 star G2 reviews for HubSpot and summarize the top migration complaints."
- "Compare Notion vs. Coda across G2 and Capterra for ease of use, value for money, and customer support."
- "Extract Trustpilot and Sitejabber reviews for Shopify Plus to check verified customer issues and vendor replies."
- "Pull TrustRadius product ratings and review counts for 3 enterprise BI tools."
- "Audit Glassdoor employee reviews, leadership ratings, and pros/cons for a B2B SaaS vendor before signing."

Refuse and redirect (out of scope):

- **Job postings, salaries, and DACH/regional employer boards** (Kununu, Indeed, TeamBlind, Glassdoor Jobs) -> use `apify-jobs-data` instead.
- **Mobile app store reviews** (Google Play, Apple App Store) -> use `apify-app-store-intelligence` instead.
- **Local restaurants, hotels, or maps reviews** -> use `apify-google-maps-leads` or `apify-hotel-price-research` instead.
- **Hiring, tenancy, credit, or legal decisions about an individual reviewer** -> refuse; use only for aggregate product/vendor research.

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
| **G2** | [`azzouzana/g2-scraper`](https://apify.com/azzouzana/g2-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.001`/review (`$1.00/1K`) | `$0.005` start + `$0.0007`/review (`$0.70/1K`) | Enterprise pros/cons (`whatDoYouLike`, `whatDoYouDislike`), `nps`, `company_segment_label` |
| **Capterra** | [`azzouzana/capterra-reviews-scraper`](https://apify.com/azzouzana/capterra-reviews-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.001`/review (`$1.00/1K`) | `$0.005` start + `$0.0007`/review (`$0.70/1K`) | Sub-ratings (`easeOfUseRating`, `valueForMoneyRating`, `customerSupportRating`), `prosText`, `consText`, `incentivized` |
| **TrustRadius** | [`azzouzana/trustradius-reviews-scraper`](https://apify.com/azzouzana/trustradius-reviews-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0006`/item (`$0.60/1K`) | `$0.005` start + `$0.0004`/item (`$0.40/1K`) | Mid-market/enterprise `trScore`, `starRating`, `totalReviews`, vendor metadata |
| **Trustpilot** | [`azzouzana/trustpilot-scraper`](https://apify.com/azzouzana/trustpilot-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.04` start + `$0.001`/review (`$1.00/1K`) | `$0.01` start + `$0.0004`/review (`$0.40/1K`) | Domain-wide customer trust, `reviewIsVerified`, `replyText`, country/language filters |
| **Sitejabber** | [`azzouzana/sitejabber-reviews-scraper`](https://apify.com/azzouzana/sitejabber-reviews-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0006`/review (`$0.60/1K`) | `$0.0035` start + `$0.0004`/review (`$0.40/1K`) | SMB/consumer SaaS ratings, `companyRating`, `reviewText`, brand search queries |
| **Glassdoor** | [`azzouzana/glassdoor-scraper`](https://apify.com/azzouzana/glassdoor-scraper?fpr=cbgdsf&fp_sid=awesomeskills) | `$0.005` start + `$0.0009`/review (`$0.90/1K`) | `$0.005` start + `$0.0007`/review (`$0.70/1K`) | Vendor company culture & leadership (`ratingOverall`, `ratingSeniorLeadership`, `pros`, `cons`, `advice`) |

## Workflow

1. **Pick the right platform(s) and scope:**
   - For deep SaaS feature & support comparisons, route to `azzouzana/g2-scraper` + `azzouzana/capterra-reviews-scraper` (+ `azzouzana/trustradius-reviews-scraper` for enterprise `trScore`).
   - For billing, cancellation, or support-reply audits by domain, add `azzouzana/trustpilot-scraper` or `azzouzana/sitejabber-reviews-scraper`.
   - For B2B vendor due diligence (internal stability, leadership, engineering culture), add `azzouzana/glassdoor-scraper`.
2. **Build valid inputs using live schemas (always cap `maxItems` / `maxReviewsPerProfile`):**
   - **G2 (`azzouzana/g2-scraper`):** pass `productUrl` (e.g. `https://www.g2.com/products/hubspot-crm/reviews`), `maxItems` (e.g. `100`), `sortOrder`, optional `starFilterCondition` + `starFilterValue`, and `lookbackDays`.
   - **Capterra (`azzouzana/capterra-reviews-scraper`):** pass `profileUrls` (array of Capterra review URLs), `sortOrder`, and `maxReviewsPerProfile`.
   - **TrustRadius (`azzouzana/trustradius-reviews-scraper`):** pass `profileUrls` and `maxReviewsPerProfile`.
   - **Trustpilot (`azzouzana/trustpilot-scraper`):** pass `company` (domain or Trustpilot URL), `maxItems`, optional `filterStars`, `filterLanguages`, `filterVerifiedOnly`, `filterRepliesOnly`, `searchKeywords`.
   - **Sitejabber (`azzouzana/sitejabber-reviews-scraper`):** pass `queries` or `startUrls` and `maxItemsPerQuery`.
   - **Glassdoor (`azzouzana/glassdoor-scraper`):** pass `company` (company name or Glassdoor Reviews URL), `maxReviews`, optional `starLimit` + `stars`, and `lookbackDays`.
3. **Estimate cost before running and confirm if high:**
   - Example: `200` G2 reviews on the Free plan costs around `$0.21` (`$0.005` start + `200 × $0.001`).
   - `500` Trustpilot reviews on the Free plan costs around `$0.54` (`$0.04` start + `500 × $0.001`).
   - Warn the user if estimated cost exceeds `$5`, and require explicit confirmation above `$20`. Set a run budget cap (`--max-total-charge-usd` or UI limit) above `$0.05` if needed.
4. **Normalize and deliver structured insights:**
   - Read platform-specific fields directly:
     - **G2:** `title`, `rating`, `product_name`, `company_segment_label`, `nps`, `whatDoYouLike`, `whatDoYouDislike`, `published_at`, `reviewUrl`.
     - **Capterra:** `title`, `overallRating`, `easeOfUseRating`, `valueForMoneyRating`, `customerSupportRating`, `prosText`, `consText`, `incentivized`, `writtenOn`.
     - **TrustRadius:** `name`, `starRating`, `trScore`, `totalReviews`, `vendor`, `categories`, `reviewsUrl`.
     - **Trustpilot:** `businessUnit`, `reviewTitle`, `reviewRating`, `reviewText`, `reviewIsVerified`, `reviewerCountryCode`, `replyText`, `reviewPublishedDate`.
     - **Sitejabber:** `companyName`, `companyRating`, `rating`, `title`, `reviewText`, `authorName`, `publishedAt`.
     - **Glassdoor:** `summary`, `pros`, `cons`, `advice`, `ratingOverall`, `ratingSeniorLeadership`, `ratingCultureAndValues`, `jobTitle`, `reviewDateTime`.
   - Deliver: (a) dataset count & Apify run/dataset link, (b) top recurring praise vs. complaint themes with exact quote counts, (c) segment/sub-rating breakdown (e.g., SMB vs. Enterprise, Support vs. Value), and (d) note any `incentivized` or unverified review share.

## Calling Actors — choose your interface

### Option A: Apify CLI (recommended for portability)

    # Example: G2 low-star recent reviews
    apify actors call "azzouzana/g2-scraper" \
      -i '{"productUrl":"https://www.g2.com/products/hubspot-crm/reviews","maxItems":50,"sortOrder":"most_recent"}' \
      --json \
      --user-agent apify-awesome-skills/apify-b2b-saas-reviews \
      2>/dev/null

    # Fetch Actor input schema before calling
    apify actors info "azzouzana/capterra-reviews-scraper" --input --json \
      --user-agent apify-awesome-skills/apify-b2b-saas-reviews 2>/dev/null

    # Fetch dataset items
    apify datasets get-items DATASET_ID --format json \
      --user-agent apify-awesome-skills/apify-b2b-saas-reviews 2>/dev/null

### Option B: Apify MCP connector

Hosted MCP server at <https://mcp.apify.com>.

## Troubleshooting

- **Empty dataset (`0` items):** Verify the exact product URL slug (`g2.com/products/<slug>/reviews` or `capterra.com/p/<id>/<slug>/reviews/`) and confirm filters (`lookbackDays`, `starFilterValue`, `filterVerifiedOnly`) are not overly narrow.
- **Wrong Trustpilot input:** `azzouzana/trustpilot-scraper` expects `company` (domain like `shopify.com` or Trustpilot URL), not `startUrls`.
- **Unexpected actor-start cost on tiny Trustpilot runs:** `azzouzana/trustpilot-scraper` charges `$0.04` per run start on the Free plan (`$0.01` Gold); batch multiple review filters in a single run or use `maxItems` sensibly instead of firing many 1-item runs.
- For detailed cost guardrails and error recovery, see [references/gotchas.md](references/gotchas.md).
