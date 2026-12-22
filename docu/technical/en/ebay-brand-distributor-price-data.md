# How brands and distributors collect eBay sold-price data

**SEO description:** Brand ecommerce teams and authorized distributors can collect eBay sold-item records by SKU, site, condition, and date with the Bodapi eBay Average Selling Price API, then connect sale price, shipping, and transaction timing to internal competitor research.

Brand distributors need a repeatable way to review sales for their products on eBay. Manual searches can answer one-off questions, but they do not create a consistent dataset. The Bodapi eBay Average Selling Price API searches sold items through REST requests, making it suitable for integration into internal tools and reports.

## Build a list of comparable product keywords

Turn catalog model numbers, capacities, variants, and key specifications into search phrases. Use one query per product rather than combining several unrelated models. For refurbished or used goods, use `condition` to separate item states. The `exclude` parameter can remove results with terms such as `broken` or `parts`.

GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) requires `query` and supports `site`, `category`, `condition`, `date_from`, `date_to`, `min_price`, `max_price`, `exclude`, `page`, and `limit`. The request below illustrates collection for one model:

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search' \
  --data-urlencode 'query=brand model sku123' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'condition=used' \
  --data-urlencode 'date_from=2026-11-01' \
  --data-urlencode 'date_to=2026-12-21' \
  --data-urlencode 'exclude=broken parts' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

The dates illustrate request syntax. Choose a collection window based on the business question and the data available through the API.

## Map records to a distributor catalog

The documented search response example includes `title`, `item_id`, `sale_price`, `currency`, `condition`, `date_sold`, `shipping_price`, `buying_format`, and item links. Data engineers can map the keyword, site, and internal SKU to the catalog, then link results to product master data.

Do not match SKUs from titles alone. Titles can describe different capacities, bundles, carrier locks, or damage. Narrow the result set with model terms, then apply rules or manual review to candidate matches. Include shipping and currency when reviewing sale prices.

## From collection job to competitor dashboard

1. Export SKU, brand, model, and target marketplace from the product catalog.
2. Convert each SKU into a controlled search phrase and filter set.
3. Call the endpoint server-side with the `X-Bodapi-Key` header.
4. Save request filters, collection time, and raw response.
5. Load sold-item records into an internal database for SKU-level review.

A team can schedule its own collection job, but Bodapi's endpoint docs do not describe this as a real-time alert service. The integrator manages collection frequency, change thresholds, and notifications. Search is currently listed at one credit per call; check the [official plans page](https://bodapi.com/apis/ebay-average-selling-price/plans) for current quotas.

## Which customers benefit from this workflow?

- **Brand ecommerce teams:** Maintain sold-item comparables by model.
- **Brand distributors and wholesalers:** Review transactions before sourcing or promotion decisions.
- **Pricing-intelligence teams:** Add sale price, condition, and transaction date to competitor datasets.
- **Retail software teams:** Include eBay sales as one source in multichannel product analysis.

If products are managed by category instead of individual SKU, use [`/v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) to look up leaf category IDs on the target site, then pass an ID to search. Category IDs are marketplace-specific.

Test: [search playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search) · Plans: [Bodapi pricing](https://bodapi.com/apis/ebay-average-selling-price/plans) · [Contact Bodapi](https://bodapi.com/contact). eBay is a trademark of its owner. Bodapi is not affiliated with or endorsed by eBay.
