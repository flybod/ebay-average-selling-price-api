# Integrate eBay sold-item data into ecommerce software reports

**SEO description:** Ecommerce SaaS providers, agencies, and market-data services can integrate the Bodapi eBay Average Selling Price API into a backend, collect sold-item records by customer search criteria, and map JSON responses to their reporting interface.

Teams building ecommerce tools for brands and distributors often need to connect a customer's product catalog with market transactions. The Bodapi eBay Average Selling Price API provides a GET search endpoint and a POST Find Sold Items endpoint. An integration can store filters, make requests, and process the returned JSON for an internal report or analysis UI.

## Choose the endpoint for the report

Use [`GET /v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) when customers need filters for site, category, price, or date. It requires `query` and supports `site`, `category`, `condition`, `min_price`, `max_price`, `date_from`, `date_to`, `exclude`, `page`, and `limit`.

If the product requests completed items by keyword and needs price summaries, evaluate [`POST /v1/findcompleteditems`](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems). Its description mentions average, minimum, and maximum prices plus individual item details. The response example does not show the actual JSON field names for those summary values, so inspect the playground before locking a product mapping.

## Collect server-side and return your own data model

For the POST endpoint, the docs list optional JSON fields such as `keywords`, `site_id`, `max_pages`, `category_id`, `remove_outliers`, `excluded_keywords`, and `max_search_results`. `aspects` is typed as an array; the other listed fields are typed as strings. A minimal example can send only a keyword:

```bash
export BODAPI_API_KEY="your_api_key"
curl -X POST 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/findcompleteditems' \
  -H 'Content-Type: application/json' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY" \
  -d '{"keywords":"brand model sku123"}'
```

Keep the API key on the server. The customer browser should call your application backend rather than receiving the Bodapi credential. Your backend can map customer-authorized keywords and sites to requests, then transform the response into your own field structure.

## A practical integration sequence

1. Receive model, SKU, and approved search terms from a customer catalog.
2. Store the customer's target site and filters.
3. Call Bodapi server-side with the `X-Bodapi-Key` header.
4. Record request time, status, credit usage, and a response sample.
5. Validate the actual JSON and map fields to your product schema.
6. Show the source fields and collection time in the customer report.

Do not describe the API as a real-time alert or automatic push service. Bodapi's public docs describe on-demand REST requests. Scheduling, tenant isolation, caching, and notifications are responsibilities of your application. The endpoints are currently listed at one credit per call; estimate use by frequency and customer count, then review the [plans page](https://bodapi.com/apis/ebay-average-selling-price/plans).

## Which companies should evaluate this integration?

- **Ecommerce SaaS and seller software:** Add eBay transaction records to a brand user's product view.
- **Agencies and managed-service providers:** Include sold-item research in internal client reports.
- **Market-data services:** Use search results as one input to a research product.
- **Custom development teams:** Connect a distributor's SKU catalog to eBay market research.

The documented `/v1/search` response example includes sale price, currency, shipping, condition, sale date, and buying format. Compare each field with the official docs and playground response before choosing your product schema.

## Pre-launch checks

Test requests in the [search playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search) or [Find Sold Items playground](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems). Check authentication, credits, response fields, and error status handling. See the [product page](https://bodapi.com/apis/ebay-average-selling-price) or [contact Bodapi](https://bodapi.com/contact). eBay is a trademark of its owner. Bodapi is not affiliated with or endorsed by eBay.
