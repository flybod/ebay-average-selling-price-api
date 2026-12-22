# Use eBay sold listings for product sourcing research

**SEO description:** Research eBay product opportunities with completed sales instead of active asking prices alone. The Bodapi eBay Average Selling Price API searches sold listings by keyword, marketplace, category, and filters for sourcing workflows.

A market-size estimate does not tell a sourcing team whether similar items have actually sold. Completed listings help frame more specific questions: Are there recent transactions for comparable products? Do condition and model differences show up in the sale records? What price and shipping ranges appear in the returned sample? The [Bodapi eBay Average Selling Price API](https://bodapi.com/apis/ebay-average-selling-price) offers a request-based way to bring these records into a research workflow.

## Start with transactions, not asking prices

GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) searches sold listings by keyword. Its response example includes item title, sale date, sale price, currency, shipping price, condition, buying format, and item link. A team can load these fields into a spreadsheet or data pipeline, then group records by product model, condition, or price band.

For example, a sourcing analyst evaluating used camera lenses can search for a model, choose a marketplace, exclude terms such as `broken` or `for parts`, and review sales in a price range. The results can surface comparable records and differences within the sample. They do not by themselves establish future demand or profitability.

## Keep comparison filters consistent

A useful sourcing review depends on comparing like with like. Search parameters include `site`, `category`, `condition`, `date_from`, `date_to`, `min_price`, `max_price`, and `exclude`. Save the keyword, marketplace, and filters with each analysis so another team member can reproduce the search.

The API request requires a Bodapi API key:

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search' \
  --data-urlencode 'query=sony fe 24-70mm f2.8 gm' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'condition=used' \
  --data-urlencode 'date_from=2026-11-01' \
  --data-urlencode 'date_to=2026-12-21' \
  --data-urlencode 'exclude=broken for parts' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

The dates illustrate the documented date parameters. They are not a promise that the API retains records for a fixed period. Set a research window that fits your analysis.

## Connect the API to a sourcing scorecard

A practical workflow starts with a candidate-product list. Generate a keyword for each product and run a consistent search. Then compare the sold records with supplier quotes, marketplace costs, and estimated fulfillment expenses. Use the results to decide which candidates deserve a manual review. Automation can reduce repetitive lookup work, but analysts should still confirm product variants and sample relevance.

If the correct category is unclear, call [`/v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) first. It looks up eBay leaf category IDs by name and orders matches by sales volume. Category IDs are specific to a marketplace, so query the site you plan to analyze.

## Plans and testing

Endpoint credit costs appear in the endpoint documentation. The [Bodapi plans page](https://bodapi.com/apis/ebay-average-selling-price/plans) currently lists a 31-day BASIC trial with 10 credits, alongside PRO, ULTRA, and MEGA plans. Check that page for current monthly prices and quotas. Test a request in the [search playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search) before choosing an integration path.

### Frequently asked questions

**Can this API predict whether a product will sell well?** It returns sold-listing records. A sales forecast requires additional context such as time-series coverage, costs, competition, and supply.

**Can I find the right category ID?** Yes. The `/v1/categories` endpoint requires `query` and accepts an optional `site`, which defaults to `EBAY_US`.

**Can I run scheduled sourcing reports?** You can call the API from your own data workflow. Plan the schedule around endpoint credit costs and your plan quota.

Read the [product overview](https://bodapi.com/apis/ebay-average-selling-price), [search docs](https://bodapi.com/apis/ebay-average-selling-price/v1/search), or [contact Bodapi](https://bodapi.com/contact). eBay is a trademark of its owner. Bodapi is not affiliated with or endorsed by eBay.
