# 用 Find Sold Items 汇总 eBay 已售商品与价格区间

**SEO 摘要：** Bodapi 的 POST `/v1/findcompleteditems` 按关键词查找 eBay 已完成交易商品。端点说明提到平均价、最低价、最高价和单件商品信息，适合希望一次请求获取成交记录摘要的研究流程。

当分析人员需要汇总某个商品关键词对应的已完成交易时，Bodapi eBay Average Selling Price API 提供 `POST /v1/findcompleteditems`。端点介绍说明它会返回找到的已完成商品，并包括平均价格、最低价格、最高价格、响应 URL 和逐件商品信息与价格。

## 请求参数与认证

[`POST /v1/findcompleteditems`](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems) 使用 `application/json` 请求体，并要求 `X-Bodapi-Key` 请求头。文档列出的请求字段包括 `aspects`、`site_id`、`keywords`、`max_pages`、`category_id`、`remove_outliers`、`excluded_keywords` 和 `max_search_results`。页面将这些字段列为非必填；除 `aspects` 是 array 外，类型标注为 string。

下面的示例使用最简关键词请求。更多筛选值和字段类型应以端点文档为准。

```bash
export BODAPI_API_KEY="your_api_key"
curl -X POST 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/findcompleteditems' \
  -H 'Content-Type: application/json' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY" \
  -d '{"keywords":"iphone 14"}'
```

## 响应可以支持哪些研究？

文档的端点说明提及平均价格、最低价格、最高价格和商品明细。响应示例展示了 `site`、`results`、`success`、`warning` 和 `products`，其中产品记录包括 `title`、`item_id`、`currency`、`condition`、`date_sold`、`sale_price`、`shipping_price`、`buying_format` 及商品链接。示例并未展示平均价、最低价、最高价或响应 URL 对应的 JSON 字段名称。集成时可在[官方 Playground](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems)检查实际响应结构。

示例警告指出 `aspects` 不受支持，会被忽略，因为已完成交易记录不保存 item specifics。不要依赖该字段过滤已售商品。

## 常见应用流程

运营人员可按产品关键词请求已完成交易记录，再将返回的商品信息保存到内部报表中。通过 `sale_price`、`shipping_price`、`condition` 和 `date_sold` 等响应示例字段，团队可以在内部比较产品价格和交易时间。最终定价仍需结合产品规格、成本、费用及商品状态。

API 调用目前标注为 1 credit。Bodapi 的套餐和价格可能调整，请以[产品计划页](https://bodapi.com/apis/ebay-average-selling-price/plans)为准。认证密钥应保存于服务端环境变量或密钥管理系统，不要提交到 GitHub。

## 常见问题

**端点是否一定返回平均价、最低价和最高价？** 端点说明明确提到这些汇总值，但文档示例未展示其 JSON 字段。调用前应在 Playground 确认实际响应格式。

**`aspects` 是否可用于筛选已售商品？** 文档示例显示该参数会被忽略，并解释已完成交易不保存 item specifics。

**与 GET `/v1/search` 有何区别？** `/v1/search` 提供多个查询参数，包括 `site`、`condition`、价格和日期筛选；`/v1/findcompleteditems` 是 POST JSON 请求，端点说明提到均价与价格区间汇总。按所需筛选方式和响应格式选择。

查看 [Bodapi 产品页](https://bodapi.com/apis/ebay-average-selling-price)、[Find Sold Items 文档](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems)或[联系 Bodapi](https://bodapi.com/contact)。eBay 商标属于其所有者；Bodapi 与 eBay 无隶属或背书关系。
