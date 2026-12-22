# 电商软件如何把 eBay 已售数据接入客户报表

**SEO 摘要：** 电商 SaaS、代运营机构和市场数据服务商可以把 Bodapi eBay Average Selling Price API 集成到后台服务，按客户配置的关键词采集已售商品记录，再映射到自有报表或分析界面。

为品牌或经销商提供电商工具的团队，通常需要在客户的商品目录与市场成交记录之间建立数据流程。Bodapi 的 eBay Average Selling Price API 提供 GET 搜索端点和 POST Find Sold Items 端点。集成方可以根据界面需要，保存筛选条件、调用接口并处理 JSON 响应。

## 选择适合报表的端点

如果客户需要控制站点、类别、价格或日期筛选，可使用 [`GET /v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search)。它要求 `query`，并支持 `site`、`category`、`condition`、`min_price`、`max_price`、`date_from`、`date_to`、`exclude`、`page` 和 `limit`。

如果界面按关键词请求一组已完成交易并关注价格汇总，可评估 [`POST /v1/findcompleteditems`](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems)。端点说明提到平均价、最低价、最高价和逐件商品信息。它的响应示例没有展示均价等汇总字段的实际 JSON 名称，因此应先在 Playground 检查，再固定产品中的字段映射。

## 服务端收集并返回自有数据模型

对 POST 端点，文档列出 `keywords`、`site_id`、`max_pages`、`category_id`、`remove_outliers`、`excluded_keywords` 和 `max_search_results` 等可选 JSON 字段。所有字段中只有 `aspects` 标注为 array，其余标注为 string。示例请求可只传关键词：

```bash
export BODAPI_API_KEY="your_api_key"
curl -X POST 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/findcompleteditems' \
  -H 'Content-Type: application/json' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY" \
  -d '{"keywords":"brand model sku123"}'
```

API Key 必须保存在服务器端。客户浏览器只应调用你的应用服务，不应拿到 Bodapi 密钥。后端可以把客户授权的关键词和站点映射到请求，再将响应转换成产品自己的字段结构。

## 建议的数据集成步骤

1. 从客户商品目录接收型号、SKU 和可用搜索词。
2. 保存客户配置的目标站点与筛选条件。
3. 后端通过 `X-Bodapi-Key` 请求 Bodapi。
4. 记录请求时间、状态、credit 使用和响应样本。
5. 校验真实 JSON 后，将字段转换成产品 schema。
6. 在客户报表中呈现来源字段和数据时间。

不要把 API 描述成自动推送或实时告警服务。Bodapi 公开文档描述的是按需 REST 请求；定时采集、客户隔离、缓存和告警逻辑由你的应用负责。端点目前各列为每次调用 1 credit；请按照调用频率和客户数量估算用量，并查看[套餐页](https://bodapi.com/apis/ebay-average-selling-price/plans)。

## 哪些公司适合评估集成？

- **电商 SaaS 与卖家软件：** 为品牌用户补充 eBay 成交记录视图。
- **代运营与代理机构：** 在内部客户报告中整理目标商品的售出记录。
- **市场数据服务商：** 将搜索结果作为研究产品的一项数据输入。
- **定制开发团队：** 为品牌经销商连接内部 SKU 目录与 eBay 市场研究流程。

`GET /v1/search` 的响应示例包含售价、货币、运费、成色、售出日期和交易方式等字段。选择产品 schema 前，应逐项比对官方文档及 Playground 的当前响应。

## 上线前检查

在[搜索 Playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search)或[Find Sold Items Playground](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems)试请求。检查认证、credits、字段结构和失败状态。查看[产品页](https://bodapi.com/apis/ebay-average-selling-price)或向[Bodapi 咨询](https://bodapi.com/contact)。eBay 商标属于其所有者；Bodapi 与 eBay 无隶属或背书关系。
