# 用 eBay 类别与成交数据建立选品采集流程

**SEO 摘要：** 采购、品牌分销与跨境选品团队可先用 Bodapi `/v1/categories` 查找站点类别 ID，再通过 `/v1/search` 收集对应类目的已售商品记录。本文介绍从商品候选表到 API 采集队列的技术步骤。

采购团队经常面对很长的候选 SKU 清单。逐个在浏览器里查 eBay 已售商品，不容易复现筛选条件。把候选商品转换成结构化查询任务，再通过 REST API 收集 JSON 记录，可以让产品研究过程更适合批量执行。

## 第一步：从类别名称查到站点类别 ID

类别端点 [`GET /v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) 按名称查找叶子类别 ID。它要求 `query`，可选 `site`，默认值为 `EBAY_US`。类别 ID 与站点相关，因此先针对目标 eBay 站点查询，再使用结果。

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/categories' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'query=cell phones' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

响应示例中的类别对象包含 `name`、`group` 和 `categoryId`。把选择的类别 ID、站点和查询词一起写进采购任务配置。

## 第二步：使用类别和产品条件采集已售商品

GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) 需要 `query`。它还支持类别、站点、成色、价格区间、日期、排除词以及分页参数。

```bash
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search' \
  --data-urlencode 'query=iphone 14 pro' \
  --data-urlencode 'site=EBAY_US' \
  --data-urlencode 'category=9355' \
  --data-urlencode 'condition=used' \
  --data-urlencode 'min_price=200' \
  --data-urlencode 'max_price=800' \
  --data-urlencode 'exclude=broken cracked' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

`9355` 是搜索文档示例中的类别值，用于说明参数位置。生产任务应使用目标站点的查询结果。API 响应示例包含商品标题、`sale_price`、`currency`、`condition`、`date_sold`、`shipping_price`、交易方式和商品链接。

## 第三步：把候选商品做成任务队列

为每个待评估商品保存：内部 SKU、搜索关键词、站点、类别 ID、成色、价格范围、排除词、页数上限和任务状态。工作进程读取任务后发出 API 请求，将返回的商品记录写入临时数据表。分析人员可据此检查样本是否与候选商品规格相符，再决定是否进入采购评估。

不要把搜索结果数量直接当成需求预测。记录中可能存在规格、套装、成色和损坏情况差异；需要根据业务规则清洗并人工复核。API 返回的是已售商品搜索结果，不会替采购团队评估供货成本或毛利。

## 适用客户

- **跨境选品团队：** 批量筛选候选类目和商品关键词。
- **品牌经销商：** 在采购或补货前检索同类商品的已售记录。
- **批发与进口团队：** 将 eBay 成交样本与供应商报价结合分析。
- **选品 SaaS 厂商：** 把类别查询和售出商品搜索接入研究模块。

## 用量与安全

类别和搜索端点当前都列为每次调用 1 credit。一个候选产品可能需要一次类别查询和多次搜索请求，规划队列时应估算页数与 SKU 数量。套餐额度和月费请查看[官方计划页](https://bodapi.com/apis/ebay-average-selling-price/plans)。API Key 通过 `X-Bodapi-Key` 头发送，并应保存在服务端。

开始试用：[类别文档](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) · [搜索文档](https://bodapi.com/apis/ebay-average-selling-price/v1/search) · [产品页](https://bodapi.com/apis/ebay-average-selling-price) · [联系 Bodapi](https://bodapi.com/contact)。eBay 商标属于其所有者；Bodapi 与 eBay 无隶属或背书关系。
