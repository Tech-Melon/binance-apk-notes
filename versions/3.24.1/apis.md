# 3.24.1 接口

Host：`https://www.binance.com`  
头：`Accept: application/json`，`lang: en`，`clienttype: android`，`User-Agent: Binance/3.24.1 (Android)`

路径来自 dex + 完整 arsc + 小配置 assets 差集，再在 3.18.4 到 3.23.5 共 13 个历史包里做整包字节归属。经核验，以下 **33 条** 为 3.24.1 确认新增（另有 2 条字符串差集 `/bapi/accounts/v1/private/account/user/order-confirm-statusV2` 与 `/bapi/fe/fiat/prom/upload` 在旧包中已存在，不计入新增；后者是本版移除了硬编码 `?token=...`）。所有写操作路径仅记录、未实打。

## 实打（公开与只读鉴权核验）

| 方法 | 路径 | 鉴权 | 含义 | 实打 |
|---|---|---|---|---|
| GET | `/bapi/apex/v1/friendly/apex/homepage/hot-bstocks` | friendly | 首页热门 bStocks | 200 `000000`。返回 `symbols`（10 条）：`NVDABUSDT`、`SOXSBUSDT`、`ANTBUSDT`、`SOXLBUSDT`、`SNDKBUSDT`、`SNXXBUSDT`、`SPCXBUSDT`、`CRCLBUSDT`、`QQQBUSDT`、`MUBUSDT` |
| GET | `/bapi/apex/v1/friendly/apex/homepage/hot-tradfi-contracts` | friendly | 首页热门 TradFi 合约 | 200 `000000`。返回 `symbols`（10 条）：`SOXLUSDT`、`XAUUSDT`、`NVDAUSDT`、`ANTUSDT`、`SNDKUSDT`、`MUUSDT`、`SNXXUSDT`、`SOXSUSDT`、`KORUUSDT`、`SKHYNIXUSDT` |
| GET | `/bapi/apex/v1/friendly/apex/homepage/hot-crypto-contracts` | friendly | 首页热门加密合约 | 200 `000000`。返回 `symbols`（10 条）：`BTCUSDT`、`ETHUSDT`、`FRAXUSDT`、`NOTUSDT`、`SOLUSDT` 等 |
| GET | `/bapi/apex/v1/friendly/apex/marketing/app/compliance-startup-config` | friendly | App 启动合规聚合配置 | 200 `000000`。5 个顶层模块：`complianceConfig`、`langGuide`、`currencyCompliance`、`ukBanner`、`globalBanner`（合并替代旧版 6 条独立合规接口） |
| GET | `/bapi/earn/v4/friendly/finance-earn/homepage/product/overview` | friendly | 赚币首页 v4（替 v3） | 200 `000000`。`tabList` 5 项含 `TRAD_FI`（tag `NEW`）；新增 `tradFiTabInfo` 含 `TRAD_FI_BASKET`（`display:false`）、`TRAD_FI_MASTER`（`display:false`）、`TRAD_FI_ETF`（`display:true`，样例 `EWY`/`DRAM`，指向小程序 `S5n3rA8g9sWpUfVc6FAGYG`） |
| GET | `/bapi/earn/v1/public/earn/tradfi/basket/equity/calendar/periods` | public | TradFi 篮子美股时段日历 | 200 `000000`。返回 `currentPhase`（`PRE_MARKET`）与 12 天 `days`（含 `OVERNIGHT_EARLY`、`PRE_MARKET`、`MARKET_OPEN`、`POST_MARKET`、`OVERNIGHT_LATE` 起止时间戳） |
| GET | `/bapi/earn/v1/public/earn/tradfi/basket/project/options` | public | TradFi 篮子项目选项 | 200 `000000`。当前返回空数组 `[]` |
| GET | `/bapi/earn/v1/friendly/pos/dc/tabs/list` | friendly | 双币投资 Tab 列表 | 200 `000000`。返回 `{"tabs": ["CRYPTO"]}` |
| GET | `/bapi/equity/v1/public/equity/dividend-ranking` | public | 美股股息排行榜 | 200 `000000`。返回 **200 条**，样例字段：`assetCode`（`EQ_NHTC`）、`symbol`、`name`、`logo`、`latestExDate`、`ttmYield`、`ttmDPS`、`isSpecial` |
| GET | `/bapi/equity/v1/public/equity/market-event/banner` | public | 股票市场事件横幅 | 200 `000000`。空参及 `symbol=AAPL` / `assetCode=EQ_AAPL` / `EQ_NVDA` 当前均返回 `[]` |
| GET | `/bapi/defi/v1/public/wallet-direct/buw/wallet/main-site/widget` | public | 主站钱包小组件 | 200 `000000`。返回 4 块：`memeRushWidget`、`topThemeCard`（3 条，首项 `Stock Memes` / `i18nKey=stock-meme`）、`smySignalMarket`（5 条）、`latestCalledToken`（2 条） |
| GET | `/bapi/defi/v1/public/wallet-direct/buw/wallet/holders/kline/top/holders/avg/point` | public | 钱包 K 线大户均价点 | 空参 400 `000002 illegal parameter`（需代币/链参数） |
| GET | `/bapi/margin/v1/public/margin/portfolio/retail-tiered-collateral-rate` | public | 散户统一账户分级抵押率 | 200 `000000`。返回 12 档，字段 `rank`、`type`、`assetNames`（含 `USD1`、`BFUSD`、`LDUSDT`、`RWUSD`、`BUIDLX`、`IBENJIX` 等）、`collaterals`（`tierFloor`、`tierCap`、`collateralRate`、`cum`） |
| GET | `/bapi/c2c/v1/public/c2c/region/countries` | public | C2C 国家/地区列表 | 200 `000000`。返回 **212 条**，字段 `code`、`code2`、`en`、`cn`、`mobileCode` |
| GET | `/bapi/asset/v1/public/asset/asset-filters` | public | 资产筛选配置 | 200 `000000`。空参返回 `[]` |
| GET | `/bapi/composite/v2/friendly/pgc/special/content/detail/{contentId}` | friendly | 广场专题内容详情 | 试 `contentId=1` 返回 200 `000000` |
| GET | `/bapi/composite/v3/friendly/pgc/user/client` | friendly | 广场用户信息 v3 | 空参 400 `000002 illegal parameter` |
| GET | 13 条只读 `private` 路径（见下方全量表） | private | 登录态业务查询 | 全部实打返回 401 `100001005`（要登录） |
| POST | 3 条写操作路径（`addSystemCalendar`、`delivery/order/algo-order`、`update-grid-investment`） | private | 写操作 | 未实打，仅留路径 |

### 缩略样例（`/bapi/earn/v4/friendly/finance-earn/homepage/product/overview` 的 `tradFiTabInfo`）

```json
{
  "name": "TRAD_FI",
  "deeplink": "bnc://app.binance.com/mp/web?appId=S5n3rA8g9sWpUfVc6FAGYG&startPagePath=cGFnZXMvd2VhbHRoL2luZGV4",
  "overviewList": [
    {"type": "TRAD_FI_BASKET", "display": false, "products": []},
    {"type": "TRAD_FI_MASTER", "display": false, "products": []},
    {"type": "TRAD_FI_ETF", "display": true, "products": [{"assetList": [{"asset": "EWY", "type": "STOCK"}], "minApr": "0.55950000"}]}
  ]
}
```

## 全量新 `/bapi/`（33 条）

- **TradFi / 赚币（6）**
  - `/bapi/earn/v4/friendly/finance-earn/homepage/product/overview`
  - `/bapi/earn/v1/public/earn/tradfi/basket/equity/calendar/periods`
  - `/bapi/earn/v1/public/earn/tradfi/basket/project/options`
  - `/bapi/earn/v1/private/finance-earn/tradfi/basket/history/order`（要登录）
  - `/bapi/earn/v1/friendly/pos/dc/tabs/list`
  - `/bapi/earn/v1/private/lending/daily/earn-entry/route`（要登录）
- **股票 / 行情 / 首页（9）**
  - `/bapi/equity/v1/public/equity/dividend-ranking`
  - `/bapi/equity/v1/public/equity/market-event/banner`
  - `/bapi/apex/v1/friendly/apex/homepage/hot-bstocks`
  - `/bapi/apex/v1/friendly/apex/homepage/hot-crypto-contracts`
  - `/bapi/apex/v1/friendly/apex/homepage/hot-tradfi-contracts`
  - `/bapi/apex/v1/private/apex/b9/apex/homepage/etf/ishares/widget`（要登录）
  - `/bapi/apex/v2/private/apex/b9/widget/favouritemore/search`（要登录）
  - `/bapi/apex/v3/private/apex/b9/widget/favouritemore`（要登录）
  - `/bapi/fe/chimera/kline/private/v1/kline/price-change-ranking`（要登录）
- **AI / B9 投资组合（2）**
  - `/bapi/fe/mimir/v1/private/get-b9-portfolio-analysis`（要登录）
  - `/bapi/fe/mimir/v1/private/get-b9-portfolio-news-detail`（要登录）
- **合规 / 资产 / C2C / 卡（8）**
  - `/bapi/apex/v1/friendly/apex/marketing/app/compliance-startup-config`
  - `/bapi/apex/v2/private/apex/asset/constraints/warn/tips`（要登录）
  - `/bapi/apex/v3/private/apex/marketing/app/wallet/deposit-withdraw/list`（要登录）
  - `/bapi/asset/v1/public/asset/asset-filters`
  - `/bapi/asset/v2/private/asset-service/portfolio/groups/sequence/get`（要登录）
  - `/bapi/asset/v3/private/asset-service/asset/get-p2p-asset`（要登录）
  - `/bapi/c2c/v1/public/c2c/region/countries`
  - `/bapi/card/v1/private/binance-card/cards/xpay/getNameOnCard`（要登录）
- **钱包 / 广场 / 合约与杠杆（8）**
  - `/bapi/defi/v1/public/wallet-direct/buw/wallet/main-site/widget`
  - `/bapi/defi/v1/public/wallet-direct/buw/wallet/holders/kline/top/holders/avg/point`
  - `/bapi/composite/v1/private/bigdata/finance/mini-app2/calendar/addSystemCalendar`（写操作，未实打）
  - `/bapi/composite/v2/friendly/pgc/special/content/detail/{contentId}`
  - `/bapi/composite/v3/friendly/pgc/user/client`
  - `/bapi/futures/v1/private/delivery/order/algo-order`（写操作，未实打）
  - `/bapi/futures/v1/private/strategy/grid/update-grid-investment`（写操作，未实打）
  - `/bapi/margin/v1/public/margin/portfolio/retail-tiered-collateral-rate`

## 换掉或去掉的旧 `/bapi/`（27 条）

- **合规启动 6 条合并为 `compliance-startup-config`**：`/bapi/apex/v1/friendly/apex/marketing/complianceActionCheck`、`getIpNationCode`、`/bapi/apex/v1/private/apex/marketing/currency/compliance-setting`、`/bapi/apex/v2/friendly/apex/market/compliance-config`、`/bapi/apex/v3/friendly/apex/marketing/app/lang/guide`、`/bapi/compliance/v1/friendly/compliance/market/banner-compliance-check`。
- **Binance Pay 生物识别支付 auth 8 条移除**：`/bapi/pay/v1/private/binance-pay/payment/auth/{deregister,event,init,query/status,register,sec-query/status,submit}`、`/bapi/pay/v1/private/binance-pay/remittance/auth-submit-by-challenge`。
- **版本升级替换（5）**：`earn/v3/.../overview` → `v4`、`apex/v1/.../asset/constraints/warn/tips` → `v2`、`apex/v2/.../b9/widget/favouritemore` → `v3`、`apex/v2/.../deposit-withdraw/list` → `v3`、`fiat/prom/upload?token=7d5f30a0d1641c0b6980aaf2556b32ce`（去硬编码 token）。
- **其他移除（8）**：`/bapi/accounts/v1/public/account/all/countries`、`/bapi/apex/v1/private/apex/b9/asset-analysis/holding-performance`、`/bapi/apex/v1/private/apex/b9/top-trader/{follow,unfollow}`、`/bapi/defi/v1/private/asset-service/wallet/collect-transfer`、`/bapi/earn/v1/friendly/pos/dc/project/projectDetail`、`/bapi/earn/v4/friendly/pos/dc/project/list`、`/bapi/earn/v4/private/pos/dc/position/purchase`、`/bapi/fe/mimir/v3/private/get-b9-asset-report`。
