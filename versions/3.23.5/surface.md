# 3.23.5 页面和客户端表面

Manifest 的 Activity 对过 3.23.3、3.22.4、3.20.6。类名再搜裸名字。  
R8 签名里出现旧类，不算新页面。这一版 **没有** 新增 Activity，也没有相对 3.23.3 删掉 Activity。

## Manifest 新增的 Activity

没有。

## 裸类名确认是新的

这些不在 3.23.3、3.22.4、3.20.6 里：

| 类名 | 做什么 |
|---|---|
| `com.finance.marketdetail.feature.business.spot.xor.BStockXorKlineWsDataSource` | XOR K 线的 WebSocket 源 |
| `com.finance.commonbusiness.feature.spot.data.po.BStockXorTickerPo` | XOR 24 小时行情。会转成旧的 `SpotAorTicker24hPo` |
| `com.finance.commonbusiness.feature.spot.data.po.BStockXorKlinePo` | XOR K 线 |
| `com.finance.spot.framework.network.data.BStockXorDepthPo` | XOR 深度 |
| `com.finance.spot.framework.network.data.BStockXorAggTradePo` | XOR 归集成交 |

`DividendDetail`、`SpotAorTicker24hPo` 的裸名字是旧的。

## Manifest 去掉的 Activity

相对 3.23.3：没有。

3.23.3 相对更早的包去掉的交割 / 合约兑换页、提现反馈页，不是这版新删的。

## 域名和依赖

| 字符串 | 旧 | 新 |
|---|---|---|
| `https://app.binance.com/uni-qr/XB3YT8Ad` | 无 | 有。短链，包里没有落地页说明 |
| `BOATS` | 无 | 有。和 NYSE ArcaBook 一起出现在 XOR 文案里 |
| `NYSE ArcaBook` / `ICE Data Services` | 3.23.3 有 | 还在 |
| 小程序运行时 | 5.16.7 | 5.16.7 |
| Flutter package | 12 | 12 |
| `lib/arm64-v8a` | 76 | 76。`libd243.so`、`libd985ae.so` 换上，`libc8b6.so`、`libd530a4.so` 换下 |

没有新的对外域名。接口仍打 `www.binance.com`。

## 这轮没有单独立项的

- 具名新产品文件：只有小程序 `7w9dcecw3ejUBkzRwYdZ95` 的两个新 chunk（`4928.qjs`、`8111.qjs`），换掉旧 chunk 和一份 `nezha-i18n-data_en-TR.json`
- `res/raw/` 哈希轮换大约 160 个
- `META-INF/services/` 混淆服务名对调
- 服务端 XOR 认哪些 symbol，包里没写
