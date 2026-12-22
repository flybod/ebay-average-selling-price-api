# Build an eBay category-to-sales data collection workflow

**SEO description:** Sourcing, brand distribution, and cross-border ecommerce teams can look up eBay category IDs with Bodapi `/v1/categories`, then collect matching sold-item records with `/v1/search`. This guide covers the technical path from a product-candidate list to an API queue.

Sourcing teams often work with long candidate SKU lists. Looking up sold items in a browser one at a time makes the filters difficult to reproduce. Turning candidates into structured search jobs and collecting JSON through REST calls makes product research easier to run in batches.

## Step 1: Look up a category ID for the site

The [`GET /v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) endpoint finds leaf category IDs by name. It requires `query` and accepts an optional `site`, which defaults to `EBAY_US`. Category IDs are marketplace-specific, so look up the category on the target eBay site before using it.

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/categories' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'query=cell phones' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

The response example shows category objects with `name`, `group`, and `categoryId`. Store the selected category ID with the site and query in your sourcing-job configuration.

## Step 2: Collect sold items with product filters

GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) requires `query`. It also supports category, site, condition, price range, date, exclusion, and pagination parameters.

```bash
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search' \
  --data-urlencode 'query=iphone 14 pro' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'category=9355' \
  --data-urlencode 'condition=used' \
  --data-urlencode 'min_price=200' \
  --data-urlencode 'max_price=800' \
  --data-urlencode 'exclude=broken cracked' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

`9355` appears as an example category value in the search docs to illustrate its position. Production jobs should use the lookup for the target site. The response example includes item title, `sale_price`, `currency`, `condition`, `date_sold`, `shipping_price`, buying format, and item link.

## Step 3: Turn product candidates into a job queue

For each candidate, store internal SKU, search phrase, site, category ID, condition, price band, exclusion terms, page cap, and job status. A worker reads each task, sends the API request, and writes the returned items to a staging table. Analysts can then check whether records match the product specifications before a candidate moves to procurement review.

Do not treat the number of search results as a demand forecast. Records can vary by specification, bundle, condition, and damage. Apply business rules and manual review. The API returns sold-item search results; it does not evaluate supplier costs or gross margin for a buyer.

## Customer teams for this workflow

- **Cross-border sourcing teams:** Batch-screen candidate categories and product phrases.
- **Brand distributors:** Search comparable sold records before buying or replenishing stock.
- **Wholesale and import teams:** Compare eBay transaction samples with supplier quotes.
- **Sourcing software vendors:** Add category lookup and sold-item search to a research module.

## Usage and security

Categories and search are currently listed at one credit per call. A candidate may require a category lookup and multiple searches, so estimate usage from the number of SKUs and pages. See the [official plans page](https://bodapi.com/apis/ebay-average-selling-price/plans) for current quotas and monthly prices. Send the API key in the `X-Bodapi-Key` header and store it server-side.

Start testing: [categories docs](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) · [search docs](https://bodapi.com/apis/ebay-average-selling-price/v1/search) · [product page](https://bodapi.com/apis/ebay-average-selling-price) · [contact Bodapi](https://bodapi.com/contact). eBay is a trademark of its owner. Bodapi is not affiliated with or endorsed by eBay.
