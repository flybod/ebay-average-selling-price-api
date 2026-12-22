# eBay Average Selling Price API

Find recently sold eBay listings by keyword, marketplace, category, price, date, and condition. This repository introduces the Bodapi eBay Average Selling Price API and includes five practical promotional articles in Chinese and English.

[Product page](https://bodapi.com/apis/ebay-average-selling-price) · [API docs](https://bodapi.com/apis/ebay-average-selling-price/v1/search) · [Plans](https://bodapi.com/apis/ebay-average-selling-price/plans) · [Sign up](https://bodapi.com/register)

## What the API does

The product documents three endpoints: **GET `/v1/categories`** looks up leaf category IDs by name; **GET `/v1/search`** searches sold listings with query and filters; **POST `/v1/findcompleteditems`** returns completed items and, per its description, average, minimum and maximum prices.

Calls use the `X-Bodapi-Key` header. The key is managed in the Bodapi dashboard. Use an environment variable and keep the key on your server.

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search' \
  --data-urlencode 'query=iphone 14 pro' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'category=9355' \
  --data-urlencode 'min_price=200' \
  --data-urlencode 'max_price=800' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

The search response example includes fields such as `title`, `item_id`, `sale_price`, `currency`, `condition`, `date_sold`, `shipping_price`, `buying_format`, and item links. Check each endpoint's current docs for its full schema and request requirements.

## Article directory

- [Chinese articles](docu/zh/README.md)
- [English articles](docu/en/README.md)
- [Bilingual index](docu/README.md)
- [Technical data-collection guides](docu/technical/README.md)

## Plans and onboarding

The product plan page currently lists a 31-day BASIC trial with 10 credits, PRO at $75/month with 2,000 credits, ULTRA at $180/month with 10,000 credits, and MEGA at $360/month with 50,000 credits. Check the [official plans page](https://bodapi.com/apis/ebay-average-selling-price/plans) for current terms before choosing a plan. The product page lists full endpoint access for each plan and one concurrent request.

Create an account at [Bodapi](https://bodapi.com/register), create or view an API key in the dashboard, and test requests in the endpoint playground. For custom requirements, use the official [contact page](https://bodapi.com/contact).

## 中文说明

Bodapi 的 eBay Average Selling Price API 用于按关键词搜索近期售出的 eBay 商品，并支持站点、类别、价格、日期及商品状况等筛选。产品文档列出三个端点：类别 ID 查询、售出商品搜索，以及 Find Sold Items。

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。上方示例展示了搜索请求；请把密钥保存在服务端环境变量中，不要提交到仓库。

产品计划页面目前列出 BASIC 31 天试用、10 个 credits；PRO 为每月 75 美元、2,000 credits；ULTRA 为每月 180 美元、10,000 credits；MEGA 为每月 360 美元、50,000 credits。套餐详情可能调整，请以[官方计划页](https://bodapi.com/apis/ebay-average-selling-price/plans)为准。

开始使用：[产品页](https://bodapi.com/apis/ebay-average-selling-price) · [API 文档](https://bodapi.com/apis/ebay-average-selling-price/v1/search) · [注册](https://bodapi.com/register) · [联系 Bodapi](https://bodapi.com/contact)

## Source and trademarks

Product details in this repository are based on Bodapi's public product, endpoint, and pricing pages, reviewed on 2026-12-22. Endpoint schemas, credits, and plans can change; refer to the official docs before integrating. eBay is a trademark of its respective owner. This repository is an independent overview and is not affiliated with or endorsed by eBay.
