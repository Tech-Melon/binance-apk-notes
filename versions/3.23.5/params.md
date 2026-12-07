# 3.23.5 参数和字段

键名在 3.23.5、3.23.3、3.22.4、3.20.6 上做了整包字节搜索（dex + 完整 arsc + assets，UTF-8 和 UTF-16LE）。  
「新」= 这些包里只有 3.23.5 有。  
这是安装包里的字符串键，不是服务端开关的当前值。

## 确认新增的产品字段

| 键 | 像什么 |
|---|---|
| `isBStockXor` | 当前交易对的 XOR 是否生效。日志写 `tradingMode == XOR` |
| `isBStocksXorOrder` | 这张单是不是 XOR 单 |
| `dataType=sor` | XOR 行情 REST 的数据类型。对应 `/bapi/sor/...` |
| `withdrawal_limits_title` | 提现限额页标题 |
| `withdrawal_limits_per_transaction_limit` | 单笔提现限额 |
| `uc-switch-to-adgm-need-master-body` | 子账户不能自己切到 ADGM |

同一段提现文案里还有 `withdrawal_limits_enable`、`withdrawal_limits_24h_limit`、`withdrawal_limits_scope_onchain`、`withdrawal_limits_remaining`。它们和标题写在同一块新文案里。整包单独搜过的是上面表里的两条。

## 确认新增的开关

没有新的 `*Enabled` 裸键。XOR 用的是 `isBStockXor`，不是 `*Enabled`。

## 查询参数

| 参数 | 用在哪 | 对照 |
|---|---|---|
| `symbol` | `/bapi/sor/v1/public/sor/market/*` | 缺了返回 `symbol is required`。`AAPL` 等五个值都是 `Invalid symbol` |
| `dataType=sor` | bStock XOR ticker REST | 只在 3.23.5 |
| `limit` / `interval` | depth、klines、agg-trades | 参数名旧。这版新的是挂到 sor 路径上 |

## 看起来像新、其实是旧的

- `agentic-oauth-trade-limit-daily`
- `agentic-oauth-trade-limit-unlimited`
- `account-deletion-not-allowed-99090106`
- `SpotAorTicker24hPo`

## 调试字段

`bstock xor depth result is null`、`bstockXorAggTrades not supported`、`symbol=` 后面的空结果，是日志。  
R8 签名整段不记。
