# 3.24.1 页面和客户端表面

Manifest 的 Activity 对过 3.23.5、3.23.3、3.22.4、3.20.6。类名再搜裸名字。  
R8 签名里出现旧类，不算新页面。这一版 Manifest **新增 7 个 Activity、删除 3 个 Activity**。

## Manifest 新增的 Activity

| 类 | 做什么 |
|---|---|
| `com.plutus.stock.collection.StockCollectionActivity` | 股票主题组合 / 合集页（对应 TradFi 篮子与精选主题） |
| `com.binance.c2c.migration.assets.MakerMigrateAssetsActivity` | C2C 广告方资产一键迁移至独立 C2C 资金账户 |
| `com.binance.c2c.p2pfunds.detail.P2PFundsCoinDetailActivity` | C2C 资金账户币种详情页 |
| `com.binance.c2c.p2pfunds.settings.P2PFundsSettingsActivity` | C2C 资金账户设置页 |
| `com.binance.c2c.chat_new.imagebrowser.ChatImageBrowserActivity` | C2C 新聊天图片浏览器 |
| `com.binance.c2c.chat_new.quickreply.edit.QuickReplyEditActivity` | C2C 聊天快捷回复编辑页 |
| `com.binance.c2c.chat_new.quickreply.manage.QuickReplyManageActivity` | C2C 聊天快捷回复管理页 |

## 裸类名确认是新的

这些不在 3.23.5、3.23.3、3.22.4、3.20.6 里：

| 类名 | 做什么 |
|---|---|
| `BStocksAssetMarketViewModel` | bStocks 资产行情 ViewModel |
| `StockDividendActivity` / `StockDividendFragment` / `StockDividendRepository` | 美股股息排行榜页面与数据仓库 |
| `StockRankingsActivity` | 股票榜单页 |
| `MakerMigrationOutcome` / `MakerMigrationConfirmResp` / `MakerMigrationPreviewResp` | C2C 商家资金迁移预览/确认模型 |
| `P2PFundsFragment` / `P2PFundsPnlResp` / `P2PFundsPnlTrend` | C2C 资金账户总览与盈亏趋势 |

`StockTransferUploadBridge`、`MigrationPromptVariant` 的裸名字在 3.23.3 / 3.23.5 已有，不是新的。

## Manifest 去掉的 Activity

- `.pay.wallet.activity.BiometricSettingActivity`（配合 Binance Pay 8 条 `payment/auth/*` 接口一起移除）
- `com.binance.c2c.trade_express.new_ui.FiatExpressConfirmActivity`
- `com.binance.flutter.dev.FlutterDemoActivity`

## 域名、小程序与依赖

| 字符串 | 旧 | 新 |
|---|---|---|
| `S5n3rA8g9sWpUfVc6FAGYG` | 无 | 有。TradFi 财富小程序（`pages/holdings/index`、`pages/wealth/index`） |
| `https://static.sumsub.com` | 无 | 有。Sumsub 静态资源域（`com.sumsub` 本体旧包已有）；另新增 `assets/sns_commit_hash.txt`（`08290d08a`） |
| `assets/setting_search_items.json` | 无 | 有。设置页本地搜索与可见性索引 |
| `android.permission.INSTALL_PACKAGES` | 无 | 有。Manifest 权限 48 → 49 |
| `https://bsc-mainnet.nodereal.io/v1/ecfb…` / `https://eth-mainnet.nodereal.io/v1/1dc0…` | 有 | 已删除（含硬编码 API Key） |
| `https://plus.google.com/` | 有 | 已删除 |
| 小程序运行时 | 5.16.7 | **5.17.0**（新增 `renderer-service-hummer-chart.{js,qjs}`） |
| Flutter package | 12 | 12（新增 `NativeAssetsManifest.json`、`stretch_effect.frag`、`content_red_packet_risk_reject.svg` 等 5 个文件） |
| `lib/arm64-v8a` | 76 | 76。`liba6c4.so`、`libd1e471.so` 换上，`libd243.so`、`libd985ae.so` 换下 |

`Bzp9defeaRgNqhgV4wEG5C` 小程序 id 与 `de/authada/` 依赖在旧包已有；后者本版调整内部路径（29 → 28 文件）。`assets/config_language.json` 文案项目号仍为 `BINANCE_APP_80306b0de`。

## 这轮没有单独立项的

- 内置 MP `cH6sYTb5RTJEkpuwrbn7zm` 移除了 `res/pages/test/*` 测试页并轮换 3 个 standalone chunk（`308/449/998.qjs` 换下 `129/212/534.qjs` 与 `__common.qjs`）
- `res/raw/` 哈希轮换（新增 885 / 移除 683）
- `META-INF/services/` 混淆服务名对调（6 对）
- 服务端开关的当前值
