# Find eBay category IDs before comparing sold listings

**SEO description:** eBay category IDs vary by marketplace. Bodapi's GET `/v1/categories` looks up leaf category IDs by name, which you can pass to sold-item search to organize comparable eBay sales by category.

A broad search for “phones” or “cameras” can return listings across several product groups. Looking up the category ID for the target marketplace first gives your eBay sold-listing search a more specific filter. The Bodapi eBay Average Selling Price API documents [`GET /v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) and [`GET /v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) for this workflow.

## What does the category endpoint return?

`/v1/categories` requires `query` and accepts an optional `site`, which defaults to `EBAY_US`. It looks up leaf categories by name and orders them by sales volume. Its response example includes `site`, `count`, `total`, and a `categories` array. Each category entry includes `name`, parent `group`, and `categoryId`.

Category IDs are marketplace-specific. If you plan to search one eBay site, look up the category on that same site rather than assuming the ID is shared everywhere.

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/categories' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'query=cell phones' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

The docs include category entries such as `Cell Phones & Smartphones` with a `categoryId`. Read the applicable ID from a request for the marketplace you intend to analyze.

## Pass the category ID to sold-item search

Once you have an ID, pass it to `/v1/search` as `category`. Combine it with a product keyword, price range, and condition filter:

```bash
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search' \
  --data-urlencode 'query=iphone 14 pro' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'category=9355' \
  --data-urlencode 'condition=used' \
  --data-urlencode 'min_price=200' \
  --data-urlencode 'max_price=800' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

`9355` appears in the official `/v1/search` response example and is shown here to illustrate the parameter format. For a live query, look up the appropriate ID for the selected site. The search response example includes transaction and filter details such as `sale_price`, `shipping_price`, `condition`, `date_sold`, and `buying_format`.

## Use cases for category-aware research

A cross-border seller can look up category IDs on different eBay sites and organize sold-item research by marketplace. A software team can add category lookup to a product-import flow before searching by category and keyword. A market researcher can record the category name, site, and search filters together to make reviews more consistent.

A category filter does not guarantee that every result is a close match. Review titles, exact models, conditions, and shipping costs before comparing transactions.

## Authentication, credits, and FAQs

Both endpoints require the `X-Bodapi-Key` header. The categories docs currently list one credit per call, and search is also listed at one credit per call. Check the [official plans page](https://bodapi.com/apis/ebay-average-selling-price/plans) for current prices and allowances.

**Is `query` required?** Yes. Both the category and search endpoints require `query`.

**Does the endpoint return the most specific categories?** The docs describe the response as leaf category IDs.

**Are category IDs universal across eBay sites?** No. The documentation says IDs are marketplace-specific.

Test online: [categories playground](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) · [search playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search). See the [product page](https://bodapi.com/apis/ebay-average-selling-price) or [contact Bodapi](https://bodapi.com/contact). eBay is a trademark of its owner. Bodapi is not affiliated with or endorsed by eBay.
