# 如何把 eBay 多站点成交记录接入数据仓库

**SEO 摘要：** 数据平台和 BI 团队可用 Bodapi eBay Average Selling Price API 分别查询目标 eBay 站点的已售商品，再把成交价、货币、成色与日期保存到仓库。本文说明站点隔离、数据建模与采集请求。

需要对比不同市场的品牌或经销商，常常需要把分散的 eBay 成交记录放进统一的数据仓库。Bodapi 的搜索接口以 JSON 返回已售商品记录，可作为团队自建市场数据管道的输入。采集方可以对每个站点重复调用，再由自己的 ETL 流程完成清洗和报表。

## 按站点发起独立查询

GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) 支持 `site` 参数。公开文档列出 `EBAY_US` 和 `EBAY_GB`。可为每个目标站点使用相同的关键词和筛选逻辑，并把站点作为请求元数据保存。

```bash
export BODAPI_API_KEY="your_api_key"
curl -G 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search' \
  --data-urlencode 'query=brand model 256gb' \
  --data-urlencode 'site=EBAY_GB' \
  --data-urlencode 'condition=used' \
  --data-urlencode 'date_from=2026-12-01' \
  --data-urlencode 'date_to=2026-12-21' \
  -H "X-Bodapi-Key: $BODAPI_API_KEY"
```

接口要求 `query`，还支持类别、价格范围、排除词、日期和分页参数。调用需在 `X-Bodapi-Key` 头中传入 Bodapi API Key。

## 仓库表结构保留原始口径

搜索示例响应包括顶层 `site`、`page`、`count` 和 `results`。商品记录示例包含 `item_id`、`title`、`sale_price`、`currency`、`shipping_price`、`condition`、`date_sold` 和 `buying_format`。

建议在仓库中保存以下信息：

- 原始响应 JSON，便于字段变化时重新处理。
- 站点、关键词、类别和请求筛选条件。
- 采集时间与请求页码。
- 商品 ID、售价、货币、运费、成色和售出日期。

站点与 `item_id` 可组成便于识别的记录键。不同站点记录的 `currency` 可能不同，因此先保留原币种。若 BI 要展示统一币种，应由团队连接经过选择的汇率来源，并明确换算日期。Bodapi 的示例响应不提供外部汇率换算字段。

## 让采集作业可维护

将每个站点和商品关键词作为一项作业，配合 `page` 与 `limit` 请求分页数据。先用较小的页数验证数据模型，再依据计划额度扩展采集范围。搜索端点当前标注每次调用 1 credit；失败或空结果都应写入任务日志，避免把“无数据”与“采集任务未执行”混为一谈。

类别 ID 同样需要按站点分别查询。GET [`/v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) 接收必填 `query`，返回叶子类别 ID；文档说明类别 ID 与站点相关。不要在跨站点采集任务中复用一个类别 ID，除非已经按目标站点查询确认。

## 目标客户与使用团队

- **数据平台团队：** 把 eBay 已售记录作为可追溯的数据源接入仓库。
- **品牌经销商：** 在同一报告中按站点查看同款商品的成交信息。
- **BI 团队：** 构建含成交日期、售价、运费和成色维度的内部报表。
- **市场研究公司：** 为分析师提供按站点和关键词筛选的数据集。

该产品定位为已售商品数据。它不应被描述为 eBay 全站、订单或在售库存接口。采集计划、额度和价格请参考[官方计划页](https://bodapi.com/apis/ebay-average-selling-price/plans)。

查看 [产品页](https://bodapi.com/apis/ebay-average-selling-price)、[搜索端点文档](https://bodapi.com/apis/ebay-average-selling-price/v1/search)或[联系 Bodapi](https://bodapi.com/contact)。eBay 商标属于其所有者；Bodapi 与 eBay 无隶属或背书关系。
