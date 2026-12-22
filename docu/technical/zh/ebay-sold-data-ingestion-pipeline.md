# 技术指南：用 REST API 采集 eBay 已售商品数据

**SEO 摘要：** 数据工程团队可通过 Bodapi eBay Average Selling Price API 按关键词、站点和筛选条件采集 eBay 已售商品记录，再将 JSON 响应写入内部数据仓库。本文给出认证、分页、字段保存和错误处理方法。

对于需要持续采集 eBay 数据的品牌团队、经销商和市场情报平台，手动复制搜索结果难以复用。Bodapi 提供 REST 接口，可将已售商品搜索结果以 JSON 返回。开发者可在服务端安排采集任务，再按内部的数据模型保存结果。

## 采集前确定范围

先列出要追踪的商品关键词、eBay 站点、类别和条件。GET [`/v1/search`](https://bodapi.com/apis/ebay-average-selling-price/v1/search) 要求 `query`，并支持 `site`、`category`、`condition`、`min_price`、`max_price`、`date_from`、`date_to`、`exclude`、`page` 和 `limit` 等参数。类别 ID 与站点相关；不确定 ID 时可先调用 [`/v1/categories`](https://bodapi.com/apis/ebay-average-selling-price/v1/categories)。

认证通过 `X-Bodapi-Key` 请求头完成。把 API Key 存到服务端环境变量或密钥管理系统，不要放进浏览器代码或 Git 仓库。

## Python 分页采集示例

以下示例从环境变量读取密钥，对一组筛选条件逐页请求，并把 API 返回的 `results` 写入 JSON Lines 文件。采集上限由 `MAX_PAGES` 控制，便于在上线前估算用量。

```python
import json
import os
import requests

API_KEY = os.environ["BODAPI_API_KEY"]
ENDPOINT = "https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search"
MAX_PAGES = int(os.getenv("MAX_PAGES", "3"))

with open("ebay-sold-items.jsonl", "w", encoding="utf-8") as output:
    for page in range(1, MAX_PAGES + 1):
        params = {
            "query": "iphone 14 pro",
            "site": "EBAY_US",
            "condition": "used",
            "page": page,
            "limit": 240,
        }
        response = requests.get(
            ENDPOINT,
            params=params,
            headers={"X-Bodapi-Key": API_KEY},
            timeout=30,
        )
        response.raise_for_status()
        payload = response.json()
        records = payload.get("results", [])
        if not records:
            break
        for record in records:
            output.write(json.dumps(record, ensure_ascii=False) + "\n")
```

此代码展示分页请求方式，不代表接口保证特定保留周期或恒定的结果数量。生产采集应设置最大页数、请求超时和错误日志，并依据 API 文档处理 401、402、403、422、423、429 和 502 等状态码。对于临时性失败，可在客户端设置有上限的退避重试；不要无限重试。

## 让数据适合下游使用

搜索响应示例包含 `title`、`item_id`、`sale_price`、`currency`、`condition`、`date_sold`、`shipping_price`、`buying_format` 和商品链接等字段。数据仓库可同时保存原始 JSON、采集时间、请求站点和查询条件。后续分析时，建议以站点和商品 ID 共同识别记录，并保留原始货币字段，不要把不同货币的数字直接相加。

每次搜索请求当前标注为 1 credit。按关键词数量、站点数量和页数预估调用量，并对照[官方套餐页](https://bodapi.com/apis/ebay-average-selling-price/plans)。上线前先在[搜索 Playground](https://bodapi.com/apis/ebay-average-selling-price/v1/search)验证请求和响应。

## 适合哪些客户团队？

- **数据工程团队：** 建立从 API 到数据仓库的可复用采集流程。
- **品牌与经销商：** 定期归档目标 SKU 的已售商品可比记录。
- **市场情报产品：** 把成交价、成色和交易日期提供给内部分析界面。
- **电商软件供应商：** 将 eBay 已售商品数据集成到自有研究工具。

该端点说明的是已售商品搜索。若需求是采集当前在售库存、订单或卖家账户数据，应先确认是否有对应产品或接口。

查看 [产品介绍](https://bodapi.com/apis/ebay-average-selling-price)、[搜索端点文档](https://bodapi.com/apis/ebay-average-selling-price/v1/search)或[联系 Bodapi](https://bodapi.com/contact)。eBay 是其所有者的商标；Bodapi 与 eBay 无隶属或背书关系。
