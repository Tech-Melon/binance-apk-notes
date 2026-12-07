# 3.23.5 接口

Host：`https://www.binance.com`  
头：`Accept: application/json`，`lang: en`，`clienttype: android`，`User-Agent: Binance/3.23.5 (Android)`

路径来自 dex + 完整 arsc + 小配置 assets 的差集，再在旧包里做整文件字节搜索。下面 5 条在 3.18.4 到 3.23.3 都没有。没有删掉的旧 `/bapi/`。

## 实打

| 方法 | 路径 | 鉴权 | 含义 | 实打 |
|---|---|---|---|---|
| GET | `/bapi/sor/v1/public/sor/market/ticker` | public | bStock XOR 行情。客户端用 `dataType=sor` | 无 `symbol`：400 `000002 symbol is required`。`symbol=AAPL` / `NVDA` / `BTCUSDT` / `AAPLUSDT` / `AAPLUSDC`：200 `000002 Invalid symbol` |
| GET | `/bapi/sor/v1/public/sor/market/depth` | public | XOR 深度 | 无 `symbol`：400 `000002 symbol is required`。`symbol=AAPL&limit=5`：200 `000002 Invalid symbol` |
| GET | `/bapi/sor/v1/public/sor/market/klines` | public | XOR K 线 | `symbol=AAPL&interval=1m&limit=2`：200 `000002 Invalid symbol` |
| GET | `/bapi/sor/v1/public/sor/market/agg-trades` | public | XOR 归集成交 | `symbol=AAPL&limit=2`：200 `000002 Invalid symbol` |
| GET | `/bapi/accounts/v2/public/country/list` | public | 国家列表 | 200 `000000`。241 条。样例字段 `code`、`code2`、`en`、`cn`、`mobileCode`、`countryImageUrl`、`bizType` |

SOR 这四条是活的，但包里没有给出能通过的 symbol。上面五个试过的都不认。不编一个能打通的交易对。

## 全量新 /bapi/

- `/bapi/sor/v1/public/sor/market/agg-trades`
- `/bapi/sor/v1/public/sor/market/depth`
- `/bapi/sor/v1/public/sor/market/klines`
- `/bapi/sor/v1/public/sor/market/ticker`
- `/bapi/accounts/v2/public/country/list`

`https://app.binance.com/uni-qr/XB3YT8Ad` 是新短链，不是 `/bapi/`。
