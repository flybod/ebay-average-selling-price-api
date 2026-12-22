# 用 eBay 售出商品搜索 API 构建价格监控流程

**SEO 摘要：** 通过 Bodapi eBay Average Selling Price API，将已售商品搜索接入价格监控系统。本文说明 GET `/v1/search` 的认证方式、筛选参数、响应字段和基础 cURL 调用。

如果团队每次都手动搜索已售商品，复核竞争商品会占用重复的运营时间。Bodapi 的 eBay Average Selling Price API 提供 REST 端点，可用关键词搜索 eBay 已售商品，并通过站点、类别、价格、日期和成色等参数缩小结果范围。适合需要把成交记录导入内部监控工具的产品团队和软件开发者。

## 搜索端点如何工作

[`GET /v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) 的必填查询参数是 `query`。其余公开列出的参数包括 `page`、`limit`、`site`、`date_from`、`date_to`、`exclude`、`category`、`condition`、`min_price` 和 `max_price`。认证通过必填请求头 `X-Bodapi-Key` 完成。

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

接口文档的示例响应中，顶层包括 `page`、`site`、`count`、关键词分词后的 `query`、`exclude`、`filters` 和 `results`。单条结果示例包括 `title`、`item_id`、`sale_price`、`currency`、`condition`、`date_sold`、`shipping_price`、`buying_format` 和商品链接等字段。应以最新端点文档中的响应示例和 Playground 实际响应为准。

## 把响应接入价格监控

一种常见方案是在服务端保存 API Key，并把标准化搜索条件存入配置。任务运行时读取条件、发起请求，再将所需字段写入数据库。后续可以对相同型号的成交记录作时间比较，或在内部看板中查看成交价格与运费。价格变化的判断规则由接入方设定，API 文档未承诺提供通知或自动告警功能。

`page` 和 `limit` 可用于分页检索。端点文档将默认 `page` 列为 1、默认 `limit` 列为 240。单次调用目前标注为 1 credit。计划与余额可能变化，先检查[价格与套餐页](https://bodapi.com/apis/ebay-average-selling-price/plans)。

## 类别与认证注意事项

类别 ID 对应具体 eBay 站点。如果不清楚商品分类，可先请求 [`GET /v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories)，用必填参数 `query` 查找叶子类别 ID。此端点的 `site` 可选，默认 `EBAY_US`。

API Key 应放在后端密钥管理或环境变量中。不要把密钥提交到 GitHub，也不要写入浏览器端代码。错误响应代码列表包括 401、402、403、422、423、429 和 502；集成时应按 HTTP 状态处理认证、credits、参数校验、限流或上游错误。

## 开始集成

在 Bodapi 账户中创建或查看 API Key，然后先用[搜索端点 Playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search)验证参数。BASIC 试用当前列为 31 天、10 credits；完整月费与额度见[官方计划页](https://bodapi.com/apis/ebay-average-selling-price/plans)。

### 常见问题

**可以搜索当前在售的 eBay 商品吗？** 该端点说明的是已售商品搜索，本文不把它描述为当前库存或在售商品接口。

**API 是否直接返回均价？** `/v1/search` 的公开示例重点展示 `results` 和单条成交记录；若需要含均价、最低价和最高价的摘要，可查看 [`/v1/findcompleteditems`](https://bodapi.com/apis/ebay-average-selling-price/v1/findcompleteditems) 的产品说明。

**如何讨论自定义需求？** 通过[Bodapi 联系页面](https://bodapi.com/contact)说明所需站点、字段和调用流程。

产品详情：[Bodapi eBay Average Selling Price](https://bodapi.com/apis/ebay-average-selling-price)。eBay 商标属于其所有者；Bodapi 与 eBay 无隶属或背书关系。
