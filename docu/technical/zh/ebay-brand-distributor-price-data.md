# 品牌与经销商如何采集 eBay 成交价做竞品分析

**SEO 摘要：** 品牌运营团队和授权经销商可用 Bodapi eBay Average Selling Price API 按 SKU、站点、成色和日期收集 eBay 已售商品记录，再把成交价、运费与交易时间接入内部竞品分析流程。

品牌经销商需要定期判断自有商品在 eBay 市场上的成交情况。手动搜索可以解决临时问题，却难以形成可重复的数据记录。Bodapi 的 eBay Average Selling Price API 支持通过 REST 请求搜索已售商品，适合把竞品研究流程接入内部工具或报表。

## 先建立可比商品关键词清单

将品牌目录中的型号、容量、版本和关键规格整理成搜索词。一个产品一个查询条件，避免把多个不同型号塞进同一关键词。对翻新或二手商品，可用 `condition` 区分商品状态；也可使用 `exclude` 排除描述中包含“broken”或“parts”等词的结果。

GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) 要求 `query`，支持 `site`、`category`、`condition`、`date_from`、`date_to`、`min_price`、`max_price`、`exclude`、`page` 和 `limit`。下面的请求展示一个型号的采集方法：

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search' \
  --data-urlencode 'query=brand model sku123' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'condition=used' \
  --data-urlencode 'date_from=2026-11-01' \
  --data-urlencode 'date_to=2026-12-21' \
  --data-urlencode 'exclude=broken parts' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

日期仅为请求格式示例。实际采集周期应由业务需要和 API 可用数据共同决定。

## 把结果映射到经销商的商品目录

搜索响应示例中每条售出商品包括 `title`、`item_id`、`sale_price`、`currency`、`condition`、`date_sold`、`shipping_price`、`buying_format` 和商品链接。数据工程人员可用关键词、站点和 SKU 建立内部映射，再将记录关联到自有商品主数据。

不要只用标题自动匹配 SKU。标题可能包含不同容量、附件组合、锁网状态或损坏说明。可先通过型号关键词缩小范围，再将候选记录交给规则或人工核对。分析报价时应同时检查运费和货币字段。

## 从采集任务到竞品看板

1. 从商品目录导出 SKU、品牌、型号和目标站点。
2. 将每个 SKU 转换成受控搜索词及筛选条件。
3. 服务端使用 `X-Bodapi-Key` 请求搜索接口。
4. 保存请求条件、采集时间和原始响应。
5. 将成交记录写入内部数据库，供运营团队按 SKU 查看。

团队可以配置定时运行采集程序，但 Bodapi 文档未将此端点描述为实时告警服务。监测频率、变化阈值和通知渠道应由集成方在自己的系统中管理。搜索调用目前标注为每次 1 credit，套餐额度以[官方计划页](https://bodapi.com/apis/ebay-average-selling-price/plans)为准。

## 哪些客户适合这种流程？

- **品牌方电商团队：** 按产品型号维护已售商品可比样本。
- **品牌经销商与分销商：** 在采购或促销复盘前查看成交记录。
- **价格情报团队：** 将成交价、商品状态和交易日期纳入竞品数据集。
- **零售软件团队：** 把 eBay 成交数据作为多渠道商品分析的一个来源。

如需按类别而非单个 SKU 管理商品，可先用 [`/v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) 查询目标站点的叶子类别 ID，再把 ID 传给搜索接口。类别 ID 与站点相关。

测试：[搜索 Playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search) · 计划：[Bodapi 价格页](https://bodapi.com/apis/ebay-average-selling-price/plans) · [联系 Bodapi](https://bodapi.com/contact)。eBay 商标属于其所有者；Bodapi 与 eBay 无隶属或背书关系。
