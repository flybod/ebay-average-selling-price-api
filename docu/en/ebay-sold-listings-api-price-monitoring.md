# Build a price-monitoring workflow with the eBay sold listings API

**SEO description:** Integrate eBay sold-item search into a price-monitoring workflow with the Bodapi eBay Average Selling Price API. This guide covers GET `/v1/search`, authentication, filters, response fields, and a cURL example.

When a team checks sold listings manually, repeated competitor research consumes operations time. The Bodapi eBay Average Selling Price API exposes REST endpoints to search eBay sold items by keyword and narrow results with marketplace, category, price, date, and condition parameters. Product teams and software developers can use the returned records in internal monitoring tools.

## How the search endpoint works

[`GET /v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) requires the `query` parameter. Other documented query parameters include `page`, `limit`, `site`, `date_from`, `date_to`, `exclude`, `category`, `condition`, `min_price`, and `max_price`. Authentication uses the required `X-Bodapi-Key` header.

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search' \
  --data-urlencode 'query=iphone 14 pro' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'category=9355' \
  --data-urlencode 'condition=used' \
  --data-urlencode 'min_price=200' \
  --data-urlencode 'max_price=800' \
  --data-urlencode 'exclude=broken cracked' \
  --data-urlencode 'page=1' \
  --data-urlencode 'limit=240' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

The documented example response contains top-level `page`, `site`, `count`, tokenized `query`, `exclude`, `filters`, and `results` fields. An example result includes `title`, `item_id`, `sale_price`, `currency`, `condition`, `date_sold`, `shipping_price`, `buying_format`, and item links. Use the endpoint's current response example and playground to confirm the schema for your integration.

## Connect results to price monitoring

A common setup stores the API key on the server and keeps search conditions in configuration. A scheduled job reads the conditions, makes the request, and writes selected fields to a database. Your internal dashboard can then compare sales for the same model over time or show sale price alongside shipping. The integration owner defines any price-change rules; the endpoint documentation does not promise notifications or automatic alerts.

Use `page` and `limit` for paginated searches. The endpoint docs list defaults of 1 for `page` and 240 for `limit`. The endpoint is currently listed at one credit per call. Check the [plans page](https://bodapi.com/apis/ebay-average-selling-price/plans) for current credit and plan details.

## Category IDs and authentication

Category IDs are marketplace-specific. If you need to find the right category, first call [`GET /v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) with its required `query` parameter. The optional `site` parameter defaults to `EBAY_US`.

Store API keys in a backend secret manager or environment variable. Do not commit them to GitHub or embed them in browser code. The documented response-code list includes 401, 402, 403, 422, 423, 429, and 502. Handle authentication, credit, validation, rate-limit, and upstream errors in your client.

## Start integrating

Create or view an API key in your Bodapi account, then validate the request in the [search endpoint playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search). The BASIC trial is currently listed as 31 days with 10 credits. See the [official plans page](https://bodapi.com/apis/ebay-average-selling-price/plans) for current monthly prices and quotas.

### Frequently asked questions

**Can I search active eBay inventory?** The endpoint description covers sold listings. This article does not describe it as an active-inventory endpoint.

**Does `/v1/search` return an average price?** Its public example focuses on `results` and individual transactions. If you need a summary that includes average, minimum, and maximum prices, review the description for [`/v1/findcompleteditems`](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems).

**How can I discuss custom requirements?** Use the [Bodapi contact page](https://bodapi.com/contact) to describe the marketplace, fields, and workflow you need.

Read the [Bodapi eBay Average Selling Price product page](https://bodapi.com/apis/ebay-average-selling-price). eBay is a trademark of its owner. Bodapi is not affiliated with or endorsed by eBay.
