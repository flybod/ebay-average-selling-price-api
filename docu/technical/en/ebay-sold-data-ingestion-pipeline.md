# Technical guide: Ingest eBay sold-item data with a REST API

**SEO description:** Data engineering teams can collect eBay sold-item records through the Bodapi eBay Average Selling Price API, then load its JSON responses into an internal warehouse. This guide covers authentication, pagination, fields, and error handling.

For brands, distributors, and market-intelligence products that collect eBay data, manually copying search results is hard to reuse. Bodapi exposes REST endpoints that return sold-listing search results as JSON. Developers can schedule server-side collection and map the returned records to an internal data model.

## Define the collection scope

Start with product keywords, eBay sites, categories, and conditions. GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) requires `query` and documents parameters such as `site`, `category`, `condition`, `min_price`, `max_price`, `date_from`, `date_to`, `exclude`, `page`, and `limit`. Category IDs are marketplace-specific. If the right ID is unclear, call [`/v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) first.

Authentication uses the `X-Bodapi-Key` request header. Store the API key in a server-side environment variable or secret manager, not in browser code or a Git repository.

## Python pagination example

The example below reads the key from an environment variable, requests pages for one filter set, and writes returned `results` to a JSON Lines file. `MAX_PAGES` caps the collection, making it easier to estimate usage before deployment.

```python
import json
import os
import requests

API_KEY = os.environ["BODAPI_API_KEY"]
ENDPOINT = "https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search"
MAX_PAGES = int(os.getenv("MAX_PAGES", "3"))

with open("ebay-sold-items.jsonl", "w", encoding="utf-8") as output:
    for page in range(1, MAX_PAGES + 1):
        params = {
            "query": "iphone 14 pro",
            "site": "EBAY_US",
            "condition": "used",
            "page": page,
            "limit": 240,
        }
        response = requests.get(
            ENDPOINT,
            params=params,
            headers={"X-Bodapi-Key": API_KEY},
            timeout=30,
        )
        response.raise_for_status()
        payload = response.json()
        records = payload.get("results", [])
        if not records:
            break
        for record in records:
            output.write(json.dumps(record, ensure_ascii=False) + "\n")
```

This code demonstrates paginated requests; it does not imply a guaranteed retention period or fixed result count. For production, set a maximum page count, request timeouts, and error logging. Handle documented status codes such as 401, 402, 403, 422, 423, 429, and 502. A client may use bounded backoff for transient failures; avoid unlimited retries.

## Make records useful downstream

The search response example includes fields such as `title`, `item_id`, `sale_price`, `currency`, `condition`, `date_sold`, `shipping_price`, `buying_format`, and item links. A warehouse can retain the raw JSON along with collection time, marketplace, and search filters. For later analysis, identify records using both site and item ID, and preserve the original currency instead of adding values from different currencies directly.

The endpoint is currently listed at one credit per call. Estimate usage from the number of keywords, sites, and pages, then compare it with the [official plans](https://bodapi.com/apis/ebay-average-selling-price/plans). Validate requests and responses in the [search playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search) before deployment.

## Which customer teams can use this workflow?

- **Data engineering teams:** Build a reusable path from API requests to a data warehouse.
- **Brands and distributors:** Archive sold-item comparables for target SKUs.
- **Market-intelligence products:** Show sale prices, conditions, and transaction dates in an internal analysis UI.
- **Ecommerce software vendors:** Integrate eBay sold-item data into a research product.

The endpoint describes sold-listing search. If the requirement is active inventory, orders, or seller-account data, first confirm that a matching product or endpoint is available.

See the [product overview](https://bodapi.com/apis/ebay-average-selling-price), [search endpoint docs](https://bodapi.com/apis/ebay-average-selling-price/v1/search), or [contact Bodapi](https://bodapi.com/contact). eBay is a trademark of its owner. Bodapi is not affiliated with or endorsed by eBay.
