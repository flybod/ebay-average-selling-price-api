# How to price eBay listings with sold comps

**SEO description:** Use completed eBay sales as a reference when pricing inventory. The Bodapi eBay Average Selling Price API searches sold listings by keyword, category, marketplace, and filters so sellers can build a more relevant pricing review.

An active listing shows what a seller is asking. A completed sale shows a recorded transaction. For sellers comparing similar products, sold listings offer a practical input for a pricing review. The [Bodapi eBay Average Selling Price API](https://bodapi.com/apis/ebay-average-selling-price) searches sold items and documents fields such as sale price, shipping price, condition, sale date, and buying format.

## Pricing questions sold listings can support

A refurbished-electronics seller can compare models and conditions. A collectibles shop can filter out damaged items before reviewing comparable sales. An ecommerce team can connect search results to an internal dashboard and revisit price ranges as inventory changes.

The results are research inputs, not automatic price recommendations. Sellers still need to account for acquisition cost, marketplace fees, taxes, shipping costs, and their inventory targets.

## Filter for comparable items

GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) requires `query`. Optional query parameters include `site`, `category`, `condition`, `min_price`, `max_price`, `date_from`, `date_to`, `exclude`, `page`, and `limit`. For a used-phone search, a model phrase, category ID, price band, and exclusion terms such as `broken cracked` can narrow the comparison set.

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search' \
  --data-urlencode 'query=iphone 14 pro' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'category=9355' \
  --data-urlencode 'condition=used' \
  --data-urlencode 'exclude=broken cracked' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

The documented search response includes a `results` array with fields such as `sale_price`, `shipping_price`, `condition`, `date_sold`, `buying_format`, `title`, and item links. Review the title, condition, and shipping charge before treating an item as comparable. A broad keyword can return products with different capacities, specifications, or damage descriptions.

## Add sold comps to a pricing workflow

1. Build a keyword for the specific product model or SKU.
2. Select the marketplace and category.
3. Apply date, condition, and price filters.
4. Store the returned sales records in an internal analysis tool.
5. Set a listing price using the comparable sample, costs, and target margin.

The endpoint documentation lists `page` and `limit` with defaults of 1 and 240. Send the required `X-Bodapi-Key` header. Keep the key in a server-side environment variable rather than a public client or repository.

## Plans and testing

The Bodapi plans page currently lists a BASIC trial lasting 31 days with 10 credits. Paid plans are PRO, ULTRA, and MEGA; check the [official pricing page](https://bodapi.com/apis/ebay-average-selling-price/plans) for current amounts and allowances. The search endpoint documentation lists a cost of one credit per call. You can test a request in the [online playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search).

## Frequently asked questions

### Does this API return active listing prices?
The product's search documentation describes sold listings. Current active listings are not the core data described for this endpoint.

### Can I filter by eBay category?
Yes. Use [`/v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) to look up leaf category IDs by name, then pass the relevant ID to search. Category IDs are marketplace-specific.

### Does the API recommend a final price?
The public docs describe transaction records and item details. Your pricing decision should combine comparable sales with costs, product specifications, and business goals.

Explore the [product page](https://bodapi.com/apis/ebay-average-selling-price), [search docs](https://bodapi.com/apis/ebay-average-selling-price/v1/search), or [contact Bodapi](https://bodapi.com/contact). eBay is a trademark of its owner. This article is an independent product overview and is not affiliated with or endorsed by eBay.
