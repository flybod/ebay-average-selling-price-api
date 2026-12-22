# 如何用 eBay 已售商品数据为商品定价

**SEO 摘要：** 用近期 eBay 成交记录了解同类商品的实际成交价。Bodapi eBay Average Selling Price API 可按关键词、类别、站点和价格条件搜索已售商品，帮助卖家整理定价参考。

仅看仍在售的挂牌价，容易把卖家的期望价格误当成市场成交水平。定价时，已完成交易的商品更适合作为参考。Bodapi 的 [eBay Average Selling Price API](https://bodapi.com/apis/ebay-average-selling-price) 按关键词搜索售出商品，并公开展示了成交价、运费、商品状况、售出日期和交易方式等响应字段。

## 哪些定价问题适合用成交记录回答？

二手电子产品卖家可以比较不同容量或成色的成交记录。收藏品商家可以排除损坏品后，查看符合目标条件的商品。电商运营团队也可以把 API 返回的记录接入内部看板，定期复核目标商品的价格区间。

这些数据适合作为研究输入，不会自动决定利润率或建议售价。卖家仍需结合采购成本、平台费用、税费、物流成本和库存周转目标来计算报价。

## 用搜索筛选接近的可比商品

GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) 要求提供 `query`。可选参数包括 `site`、`category`、`condition`、`min_price`、`max_price`、`date_from`、`date_to`、`exclude`、`page` 和 `limit`。例如，搜索二手手机时，可用型号关键词、类别 ID、价格范围和 `exclude=broken cracked` 排除明显不符合条件的记录。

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

搜索示例返回 `results` 列表，包含 `sale_price`、`shipping_price`、`condition`、`date_sold`、`buying_format`、`title` 和商品链接等字段。分析时应同时检查商品标题、成色与运费，避免把不同规格或损坏品混入比较。

## 把 API 接入定价流程

1. 为具体型号或 SKU 组合关键词。
2. 用站点和类别限制市场范围。
3. 设定日期、成色和价格筛选条件。
4. 将返回的成交记录保存到内部分析工具。
5. 根据可比商品样本、成本和目标利润决定售价。

搜索端点的文档示例提供了 `page` 和 `limit` 参数，默认值分别列为 1 和 240。API 调用需携带 `X-Bodapi-Key`。把密钥放在服务端环境变量中，不要嵌入前端页面或公开代码。

## 试用与费用

Bodapi 的计划页目前列出 BASIC 31 天试用、10 个 credits。付费方案包括 PRO、ULTRA 和 MEGA，具体额度与月费请查看[官方计划页](https://bodapi.com/apis/ebay-average-selling-price/plans)。查询端点文档标注每次调用消耗 1 credit。开始前也可在[在线 Playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search) 中试请求。

## 常见问题

### API 返回的是当前挂牌价吗？
不是。该产品的搜索说明聚焦 eBay 已售商品；当前在售商品不属于该端点说明的核心数据。

### 可以按类别查找商品吗？
可以。可先用 [`/v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) 按类别名称查找叶子类别 ID，再把所选站点对应的 ID 传给搜索端点。类别 ID 与市场站点相关。

### 这个 API 会直接给出建议售价吗？
公开文档描述的是成交记录和交易信息。定价策略需要由使用方结合成本、产品规格与经营目标制定。

查看 [产品详情](https://bodapi.com/apis/ebay-average-selling-price)、[API 文档](https://bodapi.com/apis/ebay-average-selling-price/v1/search) 或[联系 Bodapi](https://bodapi.com/contact)。eBay 是其所有者的商标；本文所述产品由 Bodapi 提供，与 eBay 无隶属或背书关系。
