# 3.23.5 相对 3.23.3

对照：`BNApp64.apk`（3.23.3，universal）→ `BNApp64.apk`（3.23.5，universal）。  
「这句是新的」在 3.18.4 / 3.19.5 / 完整 3.19.8 / 3.20.1 / 3.20.3 / 3.20.5 / 3.20.6 / 3.21.6 / 3.22.3 / 3.22.4 / **3.23.3** 上整包对过（dex + 完整 arsc + assets，UTF-8 和 UTF-16LE）。  
**两边包装相同。** `versionCode` 从 `100302303` 到 `100302305`。`100302304` 不在磁盘上。

## 产品

1. **美国 bStock 订单簿分成标准档和跨市场 XOR**  
   `US bStocks trading offers two orderbook modes.`  
   标准档：`仅显示来自币安现货撮合引擎的深度数据——与其他所有现货交易对一致。`  
   XOR：`将标准订单簿与来自美股市场交易场所（NYSE ArcaBook 及 BOATS）的额外流动性汇总`。数据由 ICE Data Services 提供。切换模式会一起改订单簿、最新价、24 小时数据、K 线和成交。限价单和市价单可能在美国股票交易场所成交。  
   界面句：`跨市场订单`、`跨市场订单 (XOR)`、`跨市场订单条款`、`已切换至 XOR 模式`、`已切换至标准模式`。  
   `ICE Data Services`、`NYSE ArcaBook` 这两个词 3.23.3 就有。新的是 `BOATS`、XOR 模式，以及上面这套汇总句。  
   新类：`BStockXorKlineWsDataSource`、`BStockXorDepthPo`、`BStockXorTickerPo`、`BStockXorKlinePo`、`BStockXorAggTradePo`。  
   字段 `isBStockXor`、`isBStocksXorOrder`。行情数据类型 `dataType=sor`。  
   四条公开 `/bapi/sor/v1/public/sor/market/*`。空参要 `symbol`，`AAPL` / `NVDA` / `BTCUSDT` 都是 `Invalid symbol`。见 [apis.md](apis.md)。
2. **股票股息率和派息率的说明句**  
   `股息率 TTM`、`股息收益率（年末）`、`派息率 (LFY)`、`派息比率 (上一財政年度)`。  
   公式写明：过去 12 个月每股股息 / 最新股价；上一财年股息总额 / 上一财年每股收益；某年股息总额 / 该年最后一个交易日收盘价。简体和繁体都有。  
   旁边还有合约或正股持仓的价格口径：买一卖一中间价，缺一边就用另一边和最新价比较；成本价用移动加权平均，卖出不改单位成本。未实现盈亏公式写了乘数，通常 1 份合约 = 100 股。  
   类名 `DividendDetail` 是旧的。新的是这套说明句。短标签 `买价 / 卖价`、`现价 / 成本` 也只在这一包。
3. **港股午休撤单要等到 12:30**  
   `HKEX` 这个词 3.23.3 就有。新的是规则句：香港时间 12:00 到 12:30 提交的撤单，交易所从 12:30 起确认。没成交的单通常也在 12:30 后确认取消。状态句 `您的取消請求正在處理中，目前狀態為「待取消」。`
4. **链上提现限额页**  
   可以设单笔限额和 24 小时限额。限额不能超过 KYC 和 VIP 里较低的那个。单笔不能超过 24 小时限额。关掉以前上调过的 24 小时限额，会退回当前 VIP / KYC 的默认值。滚动 24 小时，从最早一笔提现起满 24 小时释放。  
   裸键 `withdrawal_limits_title`、`withdrawal_limits_per_transaction_limit` 在 3.23.3、3.22.4、3.20.6 都没有。同一段里还有启用、范围、剩余额度、确认变更。
5. **聊天引用，最多 5 条**  
   `最多可添加 5 条引用，请先移除一条。`  
   `%d 条引用`、`添加至聊天`、`以上内容由“%s”分支产生`、`不认同建议`、`事实错误`、`太绕，看不懂`、`答的不是我问的`。  
   语音：`点击输入或按住说话`，失败时 `语音输入不可用。请重试。`  
   长文只留前 500 个字符。
6. **子账户不能自己切到 ADGM**  
   `您当前使用的是子账户，无法切换至 ADGM。请切换至母账户后重试。`  
   键 `uc-switch-to-adgm-need-master-body` 只在这一包。删户键 `account-deletion-not-allowed-99090106` 在 3.22.4 就有，不是这版新的。

另外，`/bapi/accounts/v2/public/country/list` 这版才进包。公开 GET 返回 241 个国家，字段有 `code`、`en`、`cn`、`mobileCode`。短链 `https://app.binance.com/uni-qr/XB3YT8Ad` 只在这一包，看不出落地页。

## 从包里去掉的

Manifest 相对 3.23.3 **没有**增减 Activity。没有消失的旧 `/bapi/`。

`mp-bids` 那个内置小程序（`7w9dcecw3ejUBkzRwYdZ95`）换了两个 chunk：去掉 `2686.qjs`、`7735.qjs`、`__common.qjs`、`nezha-i18n-data_en-TR.json`，加上 `4928.qjs`、`8111.qjs`。这是资源重组，不当成功能下线。

## 基础设施

- 小程序运行时仍 **5.16.7**。三个内置 MP id 不变。
- Flutter package 仍 12。相对 3.23.3 没有增减。
- 权限仍 **48**。`BLUETOOTH_PRIVILEGED` 是 3.23.3 就有的。
- arm64 so 仍 76 个。`libd243.so`、`libd985ae.so` 换上，`libc8b6.so`、`libd530a4.so` 换下。哈希名轮换，不是新原生库。
- `res/raw/` 大约 160 个哈希文件换名。
- DEX 全量 CRC 会变，是 R8 重打包。
- `agentic-oauth-trade-limit-daily` 这组键 3.23.3 就有，不是这版的新限额产品。

参数见 [params.md](params.md)。类名见 [surface.md](surface.md)。接口见 [apis.md](apis.md)。
