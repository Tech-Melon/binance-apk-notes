# 3.23.3 参数和字段

裸键 / deeplink 参数在 3.18.4→3.22.4 所有包做了整包字节搜索（UTF-8 和 UTF-16LE）。  
「新」= 磁盘上只有 3.23.3 有。中文译文本身不算字段，只记裸键、开关和查询参数。  
R8 签名整段、日志键 `reason=` / `color=` / `engine=` / `roomId=` 不记。

## 新 deeplink 与查询参数

| deeplink | 参数 | 指向 |
|---|---|---|
| `bnc://app.binance.com/markets/markets?at=tradfi&type=hkStocks` | `at=tradfi`、`type=hkStocks` | 行情页按 TradFi / 港股分类 |
| `bnc://app.binance.com/funds/universalHistory?history_type=STOCK&tab=tokenConversion&filterType=hk` | `history_type=STOCK`、`tab=tokenConversion`、`filterType=hk` | 港股代币化转换历史 |
| `bnc://app.binance.com/equity/recurringBuyTrade?assetCode=` | `assetCode=`（如 `EQ_HK_00700` / `EQ_PANW`） | 美股 / 港股定投下单 |
| `bnc://app.binance.com/chat/chatroom?sessionId=` | `sessionId=` | C2C 聊天室 |
| `bnc://app.binance.com/content/sheet?startPagePath=` | `startPagePath=` | 内容面板 |
| `bnc://app.binance.com/mp/app?appId=EWSZjYdUJN6JrkbGuZSLtZ&startPagePath=…&startPageQuery=fiat=ARS` | `fiat=ARS` | Yield 小程序页（appId 新） |

资产码格式 `EQ_HK_<代码>`（港股，实打确认 `EQ_HK_00700`）相对旧包的 `EQ_<美股代码>` 是新增前缀族。

## 确认新增的产品字段 / 裸键

| 键 | 像什么 |
|---|---|
| `agentic-oauth-trade-limit-daily` / `-single` / `-unlimited` | Agentic 账户交易限额：每日 / 单笔 / 无限额。`每日 00:00 UTC 重置` |
| `agentic-oauth-trade-limit-title` / `-daily-tip` / `-single-tip` | 同上标题与说明 |
| `account-deletion-checkbox-1/2/3` / `account-deletion-confirm-title` / `account-deletion-not-allowed-369006` / `-99090108` | 关闭账户确认（Alpha 未结单 / 事件合约禁用等拦截） |
| `NONKYC_RECEIVE_DAILY_LIMIT_EXCEED_REJECTION_v2` | 非 KYC 每日收款限额 |
| `isStampDuty` / `ls`（lot size）/ `mno` / `tz` | 港股交易所信息字段（实打 `get-exchange-info` 返回） |

说明：以上多数裸键来自 universal 才带的 i18n JSON，中间 base 包不带中文，无法逐版定位；只能确认磁盘所有包都没出现过。

## 确认新增的开关

没有干净的新 `*Enabled` 裸键能和产品一一对应。期权 / bStocks 的开关走的是接口（`tokenized/config`、`notify-preference`）和文案里的"启用"按钮，不是包内常量开关。

## 旧键勿当成新

- `Options (Coming soon)` / `Covered Call` / `Cash-Secured Put` 这些英文串是旧的（3.21.6 起），新的只是对应中文。
- `REQUEST_INSTALL_PACKAGES`、几万条中文 locale 键：universal 本来就有，相对 3.22.4 base 多出来是包装。
- `reason=` / `color=` / `roomId=` 等日志键不进本表。

## 调试 / 状态串

`AGenUI disabled: SO load failed`、`不含 arm64-v8a` 这类在 3.20.3 就踩过的 so 日志，universal 包里带 so，不代表新逻辑。R8 签名整段不记。
