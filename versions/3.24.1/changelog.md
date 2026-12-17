# 3.24.1 相对 3.23.5

对照：`BNApp64.apk`（3.23.5，universal）→ `BNApp64 (1).apk`（3.24.1，universal）。  
「这句是新的」在 3.18.4 / 3.19.5 / 完整 3.19.8 / 3.20.1 / 3.20.3 / 3.20.5 / 3.20.6 / 3.21.6 / 3.22.3 / 3.22.4 / 3.23.3 / **3.23.5** 上整包对过（dex + 完整 arsc + assets，UTF-8 和 UTF-16LE）。  
**两边包装相同。** `versionCode` 从 `100302305` 到 `100302401`。

## 产品

1. **TradFi 理财进入赚币首页 v4：股票/ETF 篮子、大师持仓、双币投资支持 TradFi**  
   - 赚币首页接口从 v3 升到 `/bapi/earn/v4/friendly/finance-earn/homepage/product/overview`，实打 200 返回 `tabList` 新增带 `NEW` 标的 `TRAD_FI`，下挂 `tradFiTabInfo`，包含三大类：`TRAD_FI_BASKET`（主题篮子，`display: false`）、`TRAD_FI_MASTER`（大师持仓，`display: false`）和已展示的 `TRAD_FI_ETF`（`display: true`，样例 `EWY`、`DRAM`），统一跳往新小程序 `S5n3rA8g9sWpUfVc6FAGYG`（`pages/wealth/index`、`pages/holdings/index`）。
   - Manifest 新增 `com.plutus.stock.collection.StockCollectionActivity`；文案新增 `大师持仓`、`在一个篮子中追踪知名投资者的核心持仓`、`股票和 ETF 组成的主题投资组合，一并买入。`、`精选 ETF，涵盖现金管理与收益策略。`。
   - 配套新增 3 条篮子接口：`/bapi/earn/v1/public/earn/tradfi/basket/equity/calendar/periods`（实打 200，返回 `currentPhase=PRE_MARKET` 及 12 天交易时段日历）、`/bapi/earn/v1/public/earn/tradfi/basket/project/options`（实打 200，当前空数组）、`/bapi/earn/v1/private/finance-earn/tradfi/basket/history/order`（要登录）。
   - 双币投资新增 `/bapi/earn/v1/friendly/pos/dc/tabs/list`（实打 200，当前 `["CRYPTO"]`），文案新增 `双币投资现已支持传统金融资产。机制保持不变：设置目标价格，选择结算日期，并赚取年利率。`，并补齐股票拆分、反向分割及股息处理期间暂停申购与按比例调整目标价/股数的规则句。
2. **股票与 bStocks 扩面：港股 bStocks 24/7、下单自动代币化、美股股息榜与 OTC 股票**  
   - **港股 bStocks 与港股规则**：`港股 bStocks 在现货市场 24/7 全天候交易，但流动性会随标的市场交易时段而变化。`；新增 `CCASS 交收日：%1$s`、港交所 T+2 结算与资金可用规则、香港税务局 IRD 印花税（不足 1 港元按 1 港元计）、AFRC / HKEX 交易征费说明。
   - **买股自动 1:1 代币化**：`启用后，您购买的任何符合条件的股票将在买入订单成交后自动代币化为 bStocks。随后，您可在现货市场 24/7 全天候交易。`，支持 1:1 免费双向转换。新增裸类 `BStocksAssetMarketViewModel` 和字段 `bStockSymbol`、`showTokenizeButton`。
   - **美股股息排行 & 股票事件横幅**：新增 `/bapi/equity/v1/public/equity/dividend-ranking`（实打 200，返回 **200 只美股**及 `ttmYield` / `ttmDPS` / `latestExDate`）和 `/bapi/equity/v1/public/equity/market-event/banner`（实打 200，当前空数组），配套裸类 `StockDividendActivity`、`StockDividendFragment`、`StockDividendRepository`、`StockRankingsActivity`。
   - **OTC 股票、夜盘并行与券商转仓**：新增 `美股场外交易 (OTC)`（仅支持限价单、K 线延迟 1 个交易日）、`交易所与 Blue Ocean 并行交易`（美东 21:00 起夜盘）、下单外汇参考汇率与缓冲预留说明，以及 `请向您的转入券商提交转入申请` / `请向您的转出券商提交转出申请`。
   - **中文备兑/现金担保期权上线句**：英文 `Covered Call` / `Cash-Secured Put` 在 3.21.6 就有，这版首次进包中文上线句 `备兑看涨期权和现金担保看跌期权现已上线`。
   - **首页热门标的与 iShares ETF**：新增 3 条公开热门榜 `/bapi/apex/v1/friendly/apex/homepage/{hot-bstocks,hot-crypto-contracts,hot-tradfi-contracts}`（均实打 200，各返回 10 个标的，如 `NVDABUSDT`、`SPCXBUSDT`、`CRCLBUSDT`、`SOXLUSDT`、`XAUUSDT`、`SKHYNIXUSDT`），以及私有接口 `/bapi/apex/v1/private/apex/b9/apex/homepage/etf/ishares/widget`。
3. **C2C 独立资金账户、商家资产迁移与新聊天能力**  
   - **C2C 资金账户切换**：文案明确 `现有资金账户将于 2027 年 1 月 18 日停用。请升级至广告方专属的 C2C 资金账户来进行 C2C 挂单及吃单交易。`，支持卖出广告关联资产一键迁移。
   - Manifest 配套新增 3 个 Activity：`MakerMigrateAssetsActivity`、`P2PFundsCoinDetailActivity`、`P2PFundsSettingsActivity`，以及新接口 `/bapi/asset/v3/private/asset-service/asset/get-p2p-asset`（要登录）和 `/bapi/c2c/v1/public/c2c/region/countries`（实打 200，212 个国家/地区）。
   - **商家风控与交易流程**：新增广告方要求 `下单前将进行人脸验证`、`利用商家保证金快速撤单`（冻结等值保证金 N 天解锁待售加密货币）、`仅显示神盾商家`；聊天新增 3 个 Activity（`ChatImageBrowserActivity`、`QuickReplyEditActivity`、`QuickReplyManageActivity`）、`在群组中添加好友` 和 `群聊黑名单`。
4. **交易工具：追价限价单、策略网格追加投资、止盈/止损预设与自动补仓**  
   - **追价限价单（Chase Limit Order）**：动态跟踪买一/卖一价，可设固定价差或百分比距离与 `最大追价距离`，`所有订单自创建时起 7 天内有效`。配套字段 `chaseBasePrice`、`chasePrice`、`chaseDistanceOption`、`chaseMaxDistance`、`chase_limit_order`。
   - **网格追加投资**：新增 `/bapi/futures/v1/private/strategy/grid/update-grid-investment`（写接口未实打），文案新增 `总投资额 = 初始投资额 + 追加投资额`、`追加投资金额不得超过 %1$s %2$s。` 及网格密度指标。
   - **交割条件单与保证金**：新增 `/bapi/futures/v1/private/delivery/order/algo-order`、`/bapi/margin/v1/public/margin/portfolio/retail-tiered-collateral-rate`（实打 200，12 档散户统一账户抵押率，含 `USD1`、`BFUSD`、`LDUSDT`、`RWUSD`、`BUIDLX`、`IBENJIX`），以及 `止盈/止损预设`、`全倉自動補倉` / `逐倉自動補倉`。
5. **钱包与 Meme 模式：独立 Meme 模式、大户均价点与批量加账户**  
   - 新增独立 **Meme 模式** 入口与引导句：`一键进入 Meme 模式。发现新上线项目，发掘潜力币。`、`中文 Meme`、`猫猫主题 Meme`、`股票 Meme 币`、`%1$sh 金狗`、`Meme 模式暂不支持交易此代币，请切换至钱包模式进行交易。`。
   - 新增 `/bapi/defi/v1/public/wallet-direct/buw/wallet/main-site/widget`（实打 200，返回 `memeRushWidget`、`topThemeCard`（首项即 `Stock Memes`）、`smySignalMarket`、`latestCalledToken`）及大户 K 线成本点 `/bapi/defi/v1/public/wallet-direct/buw/wallet/holders/kline/top/holders/avg/point`（对应文案 `前 100 名平均成本`）。
   - 新增批量多账户创建：`一次性向钱包添加多个账户。选择钱包并输入要添加的账户数量。`。
6. **AI / 广场 / 设置搜索 / 卡与合规**  
   - **AI（B9 / Mimir）**：新增 `/bapi/fe/mimir/v1/private/get-b9-portfolio-analysis`、`/bapi/fe/mimir/v1/private/get-b9-portfolio-news-detail`，新 deeplink `bnc://app.binance.com/ai/landing?a2uiSubpage=`，AI 对话支持排队发送（`%d 排队中 · 当前回复完成后按顺序发送`）。
   - **设置页本地搜索清单**：新增 `assets/setting_search_items.json`，收录全部设置项可见性规则，其中可见新键 `custom:claw_access`、`custom:custom_tab_enabled`、`custom:ai_chat_access`，并在 `excluded` 字段保留了中文研发注释（如 `jarvis_setting_asr_model` 和快捷提币标注“本期延后”）。
   - **广场双层导航**：`广场现在分为一级 Tab 和二级频道，切换频道即可直达你感兴趣的内容。`（支持长按一级 Tab 排序），Flutter 资源新增红包风控拦截图 `content_red_packet_risk_reject.svg`。
   - **Binance Card 绑 Google 钱包**：新增 `/bapi/card/v1/private/binance-card/cards/xpay/getNameOnCard` 与 Google Play Services 卡片 push provisioning 权限说明句。
   - **区域合规与风控新文案**：新增巴西 `币安 Rende+` 条款确认、`BCB 第 584/2026 号决议` 24 小时预防性提现冻结（`WITHDRAW_BCB_RESOLUTION_FREEZE_v1`）、Base 网络充值仅限 Base 提现冻结（`WITHDRAW_ONCHAIN_BRIDGE_FREEZE_AMOUNT_v1`）、ADCB 渠道充值 24 小时冻结（`WITHDRAW_ADCB_INBOUND_FREEZE_AMOUNT_v1`）以及 `ADGM_TNC_SIGN_BLOCK_CASE`。

## 从包里去掉的

- **Manifest 删除 3 个 Activity**：`.pay.wallet.activity.BiometricSettingActivity`、`com.binance.c2c.trade_express.new_ui.FiatExpressConfirmActivity`、`com.binance.flutter.dev.FlutterDemoActivity`。
- **Binance Pay 生物识别支付 auth 系列 8 条路径全部移除**：`/bapi/pay/v1/private/binance-pay/payment/auth/{deregister,event,init,query/status,register,sec-query/status,submit}` 及 `remittance/auth-submit-by-challenge`，与 `BiometricSettingActivity` 下线一致。
- **合规启动接口收编**：旧的 6 条独立检查接口（`complianceActionCheck`、`getIpNationCode`、`currency/compliance-setting`、`market/compliance-config`、`lang/guide`、`banner-compliance-check`）全部从包里移除，统一合并到新的 `/bapi/apex/v1/friendly/apex/marketing/app/compliance-startup-config`（实打 200 返回 5 个模块）。
- **其他清理**：去掉旧词 `Alpha 股票`；去掉 `get-b9-asset-report`、`b9/asset-analysis/holding-performance`、`b9/top-trader/{follow,unfollow}`、`defi/.../collect-transfer`、`earn/v3/.../overview`、`pos/dc/project/{list,projectDetail}`、`pos/dc/position/purchase`、`accounts/v1/public/account/all/countries`；去掉两条带硬编码 API Key 的 NodeReal RPC 地址、`https://plus.google.com/` 以及带固定 token 的 `fiat/prom/upload?token=...`。

## 基础设施

- 小程序运行时从 **5.16.7** 升至 **5.17.0**，新增 `renderer-service-hummer-chart.js` / `.qjs`。内置 3 个 MP id 不变，`cH6sYTb5RTJEkpuwrbn7zm` 移除了 `pages/test/*` 测试页并轮换 3 个 chunk。
- Flutter package 仍 12 个，新增 `NativeAssetsManifest.json`、`shaders/stretch_effect.frag` 等 5 个资源。
- 权限从 48 增至 **49**，多出 `android.permission.INSTALL_PACKAGES`。
- DEX 从 30（294.07 MB）缩减至 **29**（260.97 MB）；`resources.arsc` 从 91.45 MB 增至 93.02 MB。
- arm64 so 仍 76 个：`liba6c4.so`、`libd1e471.so` 换上，`libd243.so`、`libd985ae.so` 换下，属哈希名轮换。
- `assets/config_language.json` 文案项目号仍为 `BINANCE_APP_80306b0de`（未变）。
- Sumsub SDK 新增域名 `https://static.sumsub.com` 与 `assets/sns_commit_hash.txt`（`08290d08a`）；Authada 依赖调整内部路径（29→28 文件），两者本体均在旧包已有。

参数见 [params.md](params.md)。类名见 [surface.md](surface.md)。接口见 [apis.md](apis.md)。
