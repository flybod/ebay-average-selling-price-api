# 先查类别 ID，再比较同类 eBay 成交数据

**SEO 摘要：** eBay 类别 ID 会因站点而异。Bodapi 的 GET `/v1/categories` 可按名称查找叶子类别 ID，再把 ID 传给售出商品搜索 API，帮助团队按产品类别整理成交记录。

搜索“手机”或“相机”等宽泛关键词，结果可能混入多个品类。先查到目标站点的类别 ID，再用类别和关键词一起搜索，可以让 eBay 成交数据的分析条件更清楚。Bodapi eBay Average Selling Price API 提供 [`GET /v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) 和 [`GET /v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) 两个端点来完成这个流程。

## 类别查询端点会返回什么？

`/v1/categories` 需要 `query` 参数，可选 `site` 参数，默认站点为 `EBAY_US`。端点查找按名称匹配的叶子类别，并按销售量排序。响应示例含 `site`、`count`、`total` 和 `categories` 列表；列表项包含类别 `name`、上级 `group` 和 `categoryId`。

类别 ID 与站点相关。要搜索某个市场的商品，先在同一个站点查询类别 ID，不要假设其他站点的编号相同。

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/categories' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'query=cell phones' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

文档示例会返回诸如 `Cell Phones & Smartphones` 及其 `categoryId` 的类别条目。实际 ID 应从目标站点请求响应中读取。

## 把类别 ID 用于已售商品搜索

取得 ID 后，将它作为 `category` 参数传入 `/v1/search`，并搭配商品关键词、价格范围和成色条件：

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

`9355` 是官方 `/v1/search` 响应示例中的类别 ID，仅用于展示参数格式。正式请求应按目标站点从类别端点查找适用 ID。搜索响应示例包含成交记录和筛选信息，字段包括 `sale_price`、`shipping_price`、`condition`、`date_sold` 和 `buying_format`。

## 适用的业务场景

跨境卖家可在不同 eBay 站点分别查找类别 ID，以站点维度整理目标品类的已售商品。软件团队可将类别查询加入商品导入流程，之后根据类别和产品关键词发起搜索。市场研究人员也可把类别名、站点和搜索条件记录在一起，提高复核的一致性。

类别筛选不会消除所有不匹配商品。仍应检查标题、具体型号、成色和运费，确认成交记录适合比较。

## 认证、费用与常见问题

两个端点都要求通过 `X-Bodapi-Key` 请求头认证。类别查询文档目前标注每次调用 1 credit，搜索端点也是每次调用 1 credit。具体套餐额度与价格以[官方计划页](https://bodapi.com/apis/ebay-average-selling-price/plans)为准。

**`query` 是必填项吗？** 是。类别端点要求 `query`，搜索端点要求 `query`。

**只返回最细类别吗？** 文档说明返回叶子类别 ID。

**类别 ID 对所有站点通用吗？** 不是。官方文档明确指出类别 ID 与站点相关。

在线测试：[类别 Playground](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) · [搜索 Playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search)。查看[产品页](https://bodapi.com/apis/ebay-average-selling-price)或[联系 Bodapi](https://bodapi.com/contact)。eBay 商标属于其所有者；Bodapi 与 eBay 无隶属或背书关系。
