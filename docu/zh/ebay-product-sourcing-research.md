# 用 eBay 成交记录筛选跨境选品

**SEO 摘要：** 跨境电商选品需要知道产品是否有实际成交，以及成交价大致分布。Bodapi eBay Average Selling Price API 可搜索 eBay 已售商品，按关键词、站点、类别和筛选条件整理成交记录。

选品表里写着市场规模，不代表目标产品一定卖得出去。查看真实的已售商品记录，可以帮助运营团队先回答更具体的问题：相似商品近期是否有成交？成色或型号不同，成交记录有什么差异？已售商品的价格和运费大致处于什么范围？Bodapi 的 [eBay Average Selling Price API](https://bodapi.com/apis/ebay-average-selling-price) 为这些研究流程提供可调用的数据接口。

## 从成交记录开始，而非单看挂牌价

GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) 按关键词搜索已售商品。响应示例包含商品标题、售出日期、售价、货币、运费、成色、交易方式和商品链接。团队可把这些字段导入表格或内部数据管道，再按产品型号、状态或价格范围分组。

例如，选品人员要评估二手相机镜头，可以针对型号搜索，限制目标站点，排除“broken”或“for parts”等词，并按成交价区间查看记录。结果可帮助发现可比商品和样本差异，但并不直接代表未来需求或利润。

## 让比较条件保持一致

选品分析的质量取决于比较对象。搜索参数允许团队传入 `site`、`category`、`condition`、`date_from`、`date_to`、`min_price`、`max_price` 和 `exclude`。这些条件用于缩小检索范围。建议把每次分析的关键词、站点和筛选设置一并保存，便于不同团队成员复现结果。

API 调用需要 Bodapi API Key：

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

示例日期仅展示日期参数的格式，不代表 API 固定保留该日期范围的数据。应根据所需研究窗口设置实际日期。

## 把 API 结果接入选品评估

一种实用流程是先从候选商品清单生成关键词，再为每个商品请求一组筛选一致的已售记录。随后分析团队把成交价格与采购报价、平台成本和预计物流费用放在一起，决定是否进入人工评估。自动化可减少重复查找步骤，但最终选品仍需检查规格是否一致以及记录是否具有代表性。

对于类别名称不清楚的商品，可先调用 [`/v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories)。它按类别名称返回 eBay 叶子类别 ID，并按销售量排序。类别 ID 对应具体站点，因此应在目标站点上查询。

## 计划、测试与后续步骤

每个端点的 credit 消耗列在其文档中。Bodapi 的 [计划页](https://bodapi.com/apis/ebay-average-selling-price/plans) 当前列出 BASIC 试用为 31 天、10 个 credits；PRO、ULTRA、MEGA 的月费和 credits 也以该页面为准。先在[搜索 Playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search)试请求，再决定计划与集成方式。

### 常见问题

**这能预测某款产品会不会畅销吗？** 端点提供已售商品记录。销量预测需要结合更长周期的记录、成本、竞争和供应情况。

**能否查询类别 ID？** 可以。使用 `/v1/categories` 的必填 `query` 参数，可选 `site`，默认站点为 `EBAY_US`。

**能否定时生成选品报告？** 你可以把 API 调用安排在自己的数据流程中。实际频率和用量应按接口 credit 成本和套餐额度规划。

查看 [产品介绍](https://bodapi.com/apis/ebay-average-selling-price)、[端点文档](https://bodapi.com/apis/ebay-average-selling-price/v1/search)或[联系 Bodapi](https://bodapi.com/contact)。eBay 商标属于其所有者；Bodapi 与 eBay 无隶属或背书关系。
