# 3.23.3 相对 3.22.4

对照：`币安 3.22.4.apk`（Play base）→ `BNApp64.apk`（**universal**）。同包装基准另取 3.20.6 universal。  
「这句是新的」在 3.18.4 / 3.19.5 / 完整 3.19.8 / 3.19.8 base / 3.20.1 / 3.20.3 / 3.20.5 / 3.20.6 / 3.21.6 / 3.22.3 / **3.22.4** 上整包对过（dex + 完整 arsc + assets，UTF-8 和 UTF-16LE）。  
`versionCode` 从 `100302204` 到 `100302303`。中间的 3.22.5–3.23.2 磁盘上没有。

## 读这版的前提：包装换了

3.22.4 是 Play base，3.23.3 是 universal。相对 3.22.4 的差集里，76 个 so、91 MB 完整 arsc、几万条中文都是**包装回归**，不是这版加的功能。干净的产品证据是 ASCII 层——`/bapi/` 路径、Manifest Activity、deeplink、域名——这些在 base 和 universal 里都不被裁。中文文案只能确认"磁盘上任何一个包都没出现过"，但因为上一份 universal（3.20.6）早于期权功能、中间的 base 包不带中文，**具体哪一版本地化的无法从包里定位**。

## 产品

1. **美股期权正式本地化上线（明文「美股期权」首次进包）**  
   明文 `美股期权`、`交易美股期权——现已上线币安`、`开通美股期权账户`、`美股期权实时报价`、`美股期权行权` 在此前所有包里都没有，这版第一次出现。英文 `Options (Coming soon)` / `Trade U.S. Stock Options` / `Covered Call` 从 3.21.6 就在，是旧串；新的是中文本地化那一整套。  
   功能面：欧式期权（`币安期权是一种欧式期权…`）、看涨 / 看跌（`预期价格上涨可买入看涨期权（Call），预期下跌可买入看跌期权（Put）`）、备兑看涨 / 现金担保看跌抵押品与风险提示、到期自动平仓 / 强平、报价延迟 15 分钟与实时报价开关、行权后标的美股由 **Alpaca Securities** 托管、订单路由到美国期权交易所。  
   接口：`/bapi/equity/v1/friendly/equity/option/get-option-quote`、`/bapi/equity/v1/public/equity/option/chain-symbols`（实打需带参，返 `000002`）。见 [apis.md](apis.md)。
2. **港股（HK stocks）行情上线，实打成功**  
   新 Activity `com.finance.marketdetail.feature.business.hkstock.HkStockMarketDetailActivity`。deeplink `bnc://app.binance.com/markets/markets?at=tradfi&type=hkStocks`。  
   一批 `/bapi/equity/v1/.../equity-hk/...` 接口。公开 GET 实打 200：`get-exchange-info`、`get-symbols` 返回腾讯 `00700`（`EQ_HK_00700`、印花税 `isStampDuty`、每手 `100`、币种 `HK$`）。文案 `股票/ETF 在當前交易日的總成交額 (HK$)`、港交所 T+2 结算、`為符合監管要求，您需要先開立港股帳戶…才能將 bStock 兌換為股票`。
3. **TradFi 永续合约 + Pre-IPO + 适当性问卷**  
   明文 `Pre-IPO`、`Pre-IPO 公司`、`TradFi 永续合约问卷`、`TradFi 协议` 首次进包。风险披露长句、`币安 FZE` 监管主体、`ETD 保证金`、适当性问卷（股票类衍生品 / 商品类 / Pre-IPO 多语种 `Do you understand that…`）。  
   deeplink `markets?at=tradfi`。接口见 apis：`equity/merge/order|trade/history`。
4. **bStocks 代币化 24/7**  
   `启用后，您购买的任何符合条件的股票将…自动代币化为 bStocks…可在现货市场 24/7 全天候交易`、`《BStocks（转换）产品条款》`、`剩余 bStocks 余额`、`交易 bStock`。  
   接口 `/bapi/equity/v1/private/equity-hk/tokenized/mint|redeem|convert/history`、`asset/v2/friendly/asset/asset/get-tokenised-asset`。
5. **Binance AI Pro 全量（不再是 coming soon）**  
   `全新币安 AI Pro`、`体验升级后的全新币安 AI Pro`、`使用币安 AI Pro 解锁所有模型 / 更多功能`、`切换回旧版 AI Pro`。日文同套。`Binance AI Pro is coming soon` 旧句从 3.17.1 起就有，这版是正式版文案。
6. **WalletConnect（含 Pay）**  
   明文 `WalletConnect`、`通过 WalletConnect 来连接钱包` 首次进包。host `https://api.pay.walletconnect.com`。so `libuniffi_yttrium_wcpay.so`（3.20.6 是 `libuniffi_yttrium.so`，没有 wcpay）。
7. **C2C 聊天室 / 好友 / 入群申请**  
   新 Activity `ChatRoomEntryActivity`、`FriendRequestsActivity`、`JoinRequestsActivity`（`com.binance.c2c.chat_new.*`）。deeplink `bnc://app.binance.com/chat/chatroom?sessionId=`。文案 `%1$s 个新的入群申请`、`%1$s 邀请您加入群组`。接口 `c2c/v2/friendly/c2c/adv/detail-with-advertiser`、`c2c/v2/private/c2c/adv/risk-check`。
8. **Launchpool × 赚币 BNB、Alpha、Meme、OTC、VIP 理财、Yield Arena 等运营面**  
   `申购赚币产品的 BNB 可以获得 Launchpool 奖励`、`Alpha 股票`、`Alpha Limit` 集合竞价、`Meme 排行`、`OTC 交易助手 / 销售交易员`、`VIP 理财`、多条交易大赛（期权 25,000 USDT、TradFi 250,000 USDC、合约+TradFi+bStock 最高 200 万美金）。奖池数字每期会变，只记结构不逐条当新产品。

## 从包里去掉 / 替换的

相对 3.22.4 base 和 3.20.6 universal **都**消失的（gone-from-both，排除包装）：

- 美股下单接口从 v2 升到 v3：`equity/v2/private/equity/order/history|open-orders`、`equity/v2/private/equity/trade/history` 没了，换 `equity/v3/private/equity/order/open-orders` + `equity/merge/*`。
- 期权链 `equity/v1/friendly/equity/option/chain` → `chain-symbols`。
- 导航 `fe/mimir/v2/*/get-nav-tabbar` → `v3`（实打 200）。`get-trade-guide-status` 没了。
- 合约 / 交割 coin-swap 系列全没：`future/order/coin-swap(-fee)`、`delivery/order/coin-swap(-fee)`、`common/coin-swap-assets`。对应 Activity `DeliveryAssetConvert(Succeed)Activity`、`FutureAssetConvert(Succeed)Activity` 一并移除。
- `For You(B9)` 文案没了（3.20.3 起的首页动态卡片入口）。
- 法币 `fiatpayment/eternal/open-account`、提现问卷 `apex/feedback/*WithdrawQuestionnaire`、`WithdrawalFeedbackActivity` 移除。
- host `app.ondo.finance/legal-documentation?asset=nvdaon…`（Ondo 代币化美股法律文件）这版不在。

新 Activity（相对 3.22.4 / 3.22.3 / 3.20.6 都没有，Manifest 层不受包装影响）：HK 行情、C2C 三个聊天页、`TokenDetailHostActivity`、KYC 证件扫描 `BlinkIdHostActivity` / `BlinkIdScanActivity` / uqudo `NFCActivity` / `CircleFlashLivenessActivity`、`NezhaPageSoftCloseActivity0-4`、androidx `FingerprintDialogActivity` / media3 `BluetoothValidationActivity`。详见 [surface.md](surface.md)。

## 基础设施

- 小程序运行时 **5.16.4 → 5.16.7**（相对 3.20.6 也是升）。内置 MP 仍 3 个，id 不变。
- Flutter package **15 → 12**，去掉 `fluttertoast`、`media_kit`、`wakelock_plus`（相对 3.20.6 也是去掉这三个）。
- 权限 48。相对 3.20.6 universal 多 `BLUETOOTH_PRIVILEGED`；相对 3.22.4 base 多的 `REQUEST_INSTALL_PACKAGES` 是 universal 本来就有的，属包装。
- so 76 个，和 3.20.6 同数。相对 3.20.6 换了 `libBlinkID.so`、`libcsgface_v5.so`、`libuniffi_yttrium_wcpay.so`，其余是哈希名轮换，不当业务。
- DEX 30 个（3.20.6 是 28）。DEX 全量 CRC 变是 R8 重打包，不当业务重写。
