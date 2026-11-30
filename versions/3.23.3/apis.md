# 3.23.3 接口

Host：`https://www.binance.com`  
头：`Accept: application/json`，`lang: en`，`clienttype: android`，`User-Agent: Binance/3.23.3 (Android)`

路径来自 dex + 完整 arsc + 小配置 assets 的差集，再在 3.18.4→3.22.4 的所有包里整文件字节搜索。`/bapi/` 是 ASCII，base 和 universal 都不裁，可以直接比。  
private 未登录按 `100001005` 理解。缺参按 `000002` 理解。

## 实打（2026-11-30）

| 方法 | 路径 | 状态 | 返回 |
|---|---|---|---|
| GET | `/bapi/equity/v1/public/equity-hk/symbol/get-exchange-info` | **200** | `00700` / `EQ_HK_00700`，`isStampDuty:true`，每手 `ls:100`，`tz:UTC` |
| GET | `/bapi/equity/v1/public/equity-hk/symbol/get-symbols` | **200** | `EQ_HK_00700` `TENCENT`，`isin KYG875721634`，含价格 |
| GET | `/bapi/equity/v1/friendly/equity-hk/market/get-latest-quote?symbol=00700` | **200** | `{"hide":true,"data":null}`（闭市 / 隐藏） |
| GET | `/bapi/equity/v1/public/equity/recurring/recommendations` | **200** | 美股定投榜 `PANW` / `CRWD`，含 `dcaReturn1y` |
| GET | `/bapi/fe/mimir/v3/public/get-nav-tabbar` | **200** | 底部导航配置 `navBar[]` |
| GET | `/bapi/equity/v1/public/equity/option/chain-symbols` | 400 | `000002 illegal parameter`，要带参 |
| GET | `/bapi/equity/v1/friendly/equity/option/get-option-quote?symbol=AAPL` | 400 | `000002 illegal parameter` |
| GET | `/bapi/equity/v1/private/equity-hk/order/open-orders` | 401 | `100001005 Please log in first.` |

港股行情确认是真上线：公开接口能拿到港交所证券 `00700` 的交易所信息、符号表和报价壳。写操作没有打。

## 全量新 /bapi/

每条都在旧包字节搜索里确认过。按业务分组。

### 美股期权 / 美股 / 港股（equity）

- `/bapi/equity/v1/friendly/equity/option/get-option-quote` — 期权报价（缺参 000002）
- `/bapi/equity/v1/public/equity/option/chain-symbols` — 期权链符号（缺参 000002）
- `/bapi/equity/v1/friendly/equity/market/get-depth` — 盘口深度
- `/bapi/equity/v3/private/equity/order/open-orders` — 美股当前委托（v2 已删）
- `/bapi/equity/v1/private/equity/merge/order/history` · `/merge/trade/history` — 合并委托 / 成交
- `/bapi/equity/v1/public/equity/recurring/recommendations` — 定投推荐（实打 200）
- 港股 `equity-hk`：
  - `/bapi/equity/v1/public/equity-hk/symbol/get-exchange-info`（200）、`/get-symbols`（200）
  - `/bapi/equity/v1/friendly/equity-hk/symbol/get-symbols-by-param` · `/get-symbols-index` · `/search`
  - `/bapi/equity/v1/friendly/equity-hk/market/get-latest-quote`（200）
  - `/bapi/equity/v1/private/equity-hk/order/place` · `/preview` · `/cancel` · `/cancel-all` · `/detail` · `/filled-list` · `/max-quantity` · `/open-orders`（401）
  - `/bapi/equity/v1/private/equity-hk/wss/token` — 行情推送 token
  - bStocks 代币化：`/bapi/equity/v1/private/equity-hk/tokenized` · `/tokenized/config` · `/tokenized/mint` · `/tokenized/redeem` · `/tokenized/convert/history` · `/tokenized/convert/queryStatus`
- `/bapi/asset/v2/friendly/asset/asset/get-tokenised-asset` — 代币化资产（旧是 `v2/public`）

### 赚币 / 财报 / 导航

- `/bapi/earn/v1/private/finance-earn/ars-yields/history/subscription` · `/redemption` · `/reward` — 理财历史收益（ARS）
- `/bapi/fe/chimera/earnings/private/v1/earnings/takeaway` · `/earnings/timeline` — 财报要点 / 时间线
- `/bapi/fe/mimir/v3/private/get-nav-tabbar` · `/v3/public/get-nav-tabbar`（200）— 底部导航 v3
- `/bapi/bigdata/v1/friendly/bigdata/search/ai-report/check-equity` — AI 研报查股

### 钱包 / Alpha / Web3（defi wallet-direct buw）

- `/bapi/defi/v1/private/alpha-trade/notify-preference/query` · `/update` — Alpha 交易通知偏好
- `/bapi/defi/v1/{private,public}/wallet-direct/buw/wallet/market/token/tag/count`
- `/bapi/defi/v1/{private,public}/wallet-direct/buw/wallet/market/token/trade-history/list`
- `/bapi/defi/v1/public/wallet-direct/buw/wallet/app/token/detail/tab/support/chain`
- `/bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/dev/created/tokens/info`
- `/bapi/defi/v1/private/wallet-direct/buw/wallet/token/holders/following-summary`
- `/bapi/defi/v3/{private,public}/wallet-direct/buw/wallet/token/traders/pnl-top-list`
- `/bapi/defi/v5/{private,public}/wallet-direct/buw/wallet/token/holders/ranking-list`（旧是 v3）
- `/bapi/defi/v1/private/wallet-direct/buw/sign-delegate/batch/authorize/curve` · `/sign-delegate/public-key/curve`
- `/bapi/defi/v1/friendly/wallet-direct/tracker/wallet/address/followings`

### C2C / OTC / 资产 / 合规 / apex

- `/bapi/c2c/v2/friendly/c2c/adv/detail-with-advertiser` · `/c2c/v2/private/c2c/adv/risk-check`
- `/bapi/convert/v1/private/vip-otc/vip/rfq/spot/tickets` · `/tickets/detail/poll` — VIP OTC 现货 RFQ
- `/bapi/asset/v1/private/asset-service/dust-convert/batch/convert` · `/batch/queryConvertibleAssets` — 小额资产批量兑换
- `/bapi/compliance/v1/private/compliance/user/getEntityTag` — 实体标签
- `/bapi/apex/v1/private/apex/asset/stock-hk/history` · `/stock-hk/subtypes` — apex 港股资产
- `/bapi/apex/v2/private/apex/marketing/withdraw/address-info`（旧是 v1）
- `/bapi/demotrading/v2/private/future/order/cancel-algoOrders`、`/bapi/futures/v2/private/future/order/cancel-algoOrders`、`/bapi/futures/v2/private/delivery/order/cancel-algoOrders` — 条件单取消升到 v2

## 从包里删 / 替换的 /bapi/

相对 3.22.4 base 和 3.20.6 universal **都**消失（排除包装）：

- 美股下单降级消失：`equity/v2/private/equity/order/history` · `/open-orders` · `equity/v2/private/equity/trade/history` →（v3 + merge）
- `equity/v1/friendly/equity/option/chain` →（`chain-symbols`）
- `fe/mimir/v2/{private,public}/get-nav-tabbar` →（v3）；`fe/mimir/v1/private/get-trade-guide-status` 删
- 合约 / 交割换币全删：`futures/v1/private/future/order/coin-swap` · `/coin-swap-fee`、`delivery/order/coin-swap` · `/coin-swap-fee`、`future/portfolio/strategy/place-strategy-order`、`{future,delivery}/common/coin-swap-assets`
- `demotrading/v1/private/future/order/cancel-algoOrders`、`futures/v1/private/delivery/order/cancel-algoOrders` →（v2）
- `apex/v1/private/apex/feedback/getWithdrawQuestionnaire` · `/recordWithdrawQuestionnaire`、`apex/v1/private/apex/marketing/withdraw/address-info` →（v2）
- 法币：`fiat/v1/private/fiatpayment/eternal/open-account`、`/user-blacklist-filter`、`fiat/v2/private/fiatpayment/apply-tag` · `/apply-world-check`、`fiat/v3|v4/private/fiatpayment/get-user-kyclimit-and-available`
- `asset/v2/public/asset/asset/get-tokenised-asset` →（`v2/friendly`）
- `defi/v3/public/wallet-direct/buw/wallet/token/holders/ranking-list` →（v5）

## 非 /bapi/ 变化

- 新 host：`https://api.pay.walletconnect.com`（WalletConnect Pay）、`https://blinkid-ota.microblink.com` · `https://models.cdn.microblink.com/resources`（BlinkID 证件扫描）
- 删：`https://app.ondo.finance/legal-documentation?asset=nvdaon…`（Ondo 代币化美股法律文件）
