# Load eBay sold-item data from multiple sites into a warehouse

**SEO description:** Data platform and BI teams can query target eBay sites with the Bodapi eBay Average Selling Price API, then store sale price, currency, condition, and date in a warehouse. This guide covers site separation, data modeling, and requests.

Comparing brands and distributors across markets often requires putting eBay transactions into one data warehouse. Bodapi's search endpoint returns sold-item records as JSON and can serve as an input to a team's own market-data pipeline. The collector can make separate calls per marketplace, while an internal ETL process handles transformation and reporting.

## Make a separate request for each site

GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) accepts `site`. The public documentation lists `EBAY_US` and `EBAY_GB`. Apply the same keyword and filter logic to each target site, and store the site as request metadata.

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search' \
  --data-urlencode 'query=brand model 256gb' \
  --data-urlencode 'site=EBAY_GB' \
  --data-urlencode 'condition=used' \
  --data-urlencode 'date_from=2026-12-01' \
  --data-urlencode 'date_to=2026-12-21' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

The endpoint requires `query` and also documents category, price-range, exclusion, date, and pagination parameters. Send the Bodapi API key in the `X-Bodapi-Key` header.

## Preserve the original reporting context

The search response example includes top-level `site`, `page`, `count`, and `results`. Example item records include `item_id`, `title`, `sale_price`, `currency`, `shipping_price`, `condition`, `date_sold`, and `buying_format`.

A warehouse model can retain:

- The raw JSON response for reprocessing if fields change.
- Site, keyword, category, and request filters.
- Collection time and requested page.
- Item ID, sale price, currency, shipping, condition, and sale date.

Use site together with `item_id` as a practical record identifier. Preserve each record's original `currency`, which can differ across sites. If BI needs a common currency, connect a separately selected FX source and define the conversion date. The Bodapi example response does not include external currency conversion.

## Keep the collection job maintainable

Represent each marketplace and product keyword as a job, then use `page` and `limit` for paginated requests. Validate the data model with a small page cap before expanding the collection. Search is currently listed at one credit per call. Log failed and empty-result jobs separately so the reporting layer can distinguish no matching records from a collection run that did not complete.

Category IDs also require a site-specific lookup. GET [`/v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) requires `query` and returns leaf category IDs. The documentation says category IDs are marketplace-specific. Do not reuse an ID across sites unless it has been looked up for the target marketplace.

## Customer teams for this workflow

- **Data platform teams:** Add traceable eBay sold-item records as a warehouse source.
- **Brand distributors:** Compare transactions for a product across sites in one report.
- **BI teams:** Build internal reports by sale date, price, shipping, and condition.
- **Market research firms:** Provide analysts with datasets filtered by site and keyword.

The product is documented for sold-item data. Do not describe it as an all-eBay, order, or active-inventory endpoint. See the [official plans page](https://bodapi.com/apis/ebay-average-selling-price/plans) for current collection costs and prices.

Read the [product page](https://bodapi.com/apis/ebay-average-selling-price), [search endpoint docs](https://bodapi.com/apis/ebay-average-selling-price/v1/search), or [contact Bodapi](https://bodapi.com/contact). eBay is a trademark of its owner. Bodapi is not affiliated with or endorsed by eBay.
