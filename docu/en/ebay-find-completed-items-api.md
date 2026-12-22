# Summarize completed listings with Find Sold Items

**SEO description:** Bodapi's POST `/v1/findcompleteditems` searches eBay completed items by keyword. Its endpoint description mentions average, minimum, and maximum prices along with individual product details for sales research workflows.

When analysts need a summary of completed transactions for a product keyword, the Bodapi eBay Average Selling Price API offers `POST /v1/findcompleteditems`. The endpoint description says it returns completed items found using keywords and includes average price, minimum price, maximum price, a response URL, and details and prices for individual items.

## Request parameters and authentication

[`POST /v1/findcompleteditems`](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems) accepts an `application/json` body and requires the `X-Bodapi-Key` header. The docs list these body fields: `aspects`, `site_id`, `keywords`, `max_pages`, `category_id`, `remove_outliers`, `excluded_keywords`, and `max_search_results`. The page marks them as optional; `aspects` is typed as an array and the remaining fields are typed as strings.

The cURL example below sends a minimal keyword request. Check the endpoint documentation for current field details and supported values.

```bash
export BODAPI_API_KEY="your_api_key"
curl -X POST 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/findcompleteditems' \
  -H 'Content-Type: application/json' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY" \
  -d '{"keywords":"iphone 14"}'
```

## What research can the response support?

The endpoint description mentions average, minimum, and maximum prices plus individual item details. Its response example shows `site`, `results`, `success`, `warning`, and `products`. Product entries include fields such as `title`, `item_id`, `currency`, `condition`, `date_sold`, `sale_price`, `shipping_price`, `buying_format`, and item links. The example does not show JSON field names for the average, minimum, maximum, or response URL. Check the [official playground](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems) to inspect the live response structure before building around those values.

The example warning says `aspects` is unsupported and ignored because item specifics are not stored with completed sales. Do not rely on this field to filter sold items.

## A practical workflow

An operations team can request completed transactions for a product keyword and store the returned records in an internal report. The documented example fields `sale_price`, `shipping_price`, `condition`, and `date_sold` can support internal comparisons of item prices and sale timing. Final pricing decisions still depend on product specifications, costs, fees, and condition.

The endpoint is currently listed at one credit per call. Bodapi plans and prices can change, so use the [official plans page](https://bodapi.com/apis/ebay-average-selling-price/plans) for current terms. Keep the API key in a server-side environment variable or secret manager. Do not commit it to GitHub.

## Frequently asked questions

**Does the endpoint return average, minimum, and maximum prices?** The endpoint description names these summary values, but its example does not show their JSON fields. Confirm the current response format in the playground before relying on a particular field name.

**Can I filter sold items with `aspects`?** The example response says this field is ignored and explains that item specifics are not stored with completed sales.

**How is this different from GET `/v1/search`?** `/v1/search` exposes several query filters, including `site`, `condition`, price, and date. `/v1/findcompleteditems` uses a POST JSON body, and its description mentions average and price-range summaries. Choose based on the filters and response format your workflow needs.

See the [Bodapi product page](https://bodapi.com/apis/ebay-average-selling-price), [Find Sold Items docs](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems), or [contact Bodapi](https://bodapi.com/contact). eBay is a trademark of its owner. Bodapi is not affiliated with or endorsed by eBay.
