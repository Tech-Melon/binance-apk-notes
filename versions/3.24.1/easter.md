# 3.24.1 彩蛋

## 真彩蛋

没有。没有 secret menu、点 Logo、摇一摇解锁。

## 产品预告

- 赚币首页 v4（`/bapi/earn/v4/friendly/finance-earn/homepage/product/overview`）已实打返回 `TRAD_FI` 标签页，但其中 `TRAD_FI_BASKET`（股票/ETF 主题篮子）和 `TRAD_FI_MASTER`（大师持仓）当前 `display: false`，属于“客户端与服务端骨架已进包、等待开关放量”的产品预告面；`TRAD_FI_ETF` 已 `display: true`。
- 新加的 `assets/setting_search_items.json` 的 `excluded` 字段意外保留了研发中文注释，直接写明“快捷提币、免验证限额、单笔快捷限额、ASR Model（`jarvis_setting_asr_model`）”为**“本期延后”**。
- `Options (Coming soon)` 仍是更早版本就有的旧串，不是这版新预告。

## 运营句，不是彩蛋

- `交易指定 TradFi 永续合约，瓜分高达 200,000 USDC 奖池！`、`交易达标，100,000 USDC 奖池奖励等您来领！`、`ANT & NVDA 合约嘉年华`、`TradFi 合约交易赛 第 2 轮`、`EDEN, STRK & ZEC 交易赛`、`Altcoin 交易赛 第 1 轮` 均为常规合约竞赛文案。
- `一键进入 Meme 模式。发现新上线项目，发掘潜力币。`、`%1$sh 金狗`、`猫猫主题 Meme`、`股票 Meme 币` 均为钱包 Meme 模式产品与分类文案。

## 看起来像彩蛋、其实不是

| 东西 | 实际 |
|---|---|
| `custom:claw_access` / `isOpenClawMode` | AI 助手模式开关（`isOpenClawMode` 从 3.20.6 就有，这版新的是设置清单里的 `custom:claw_access`），不是隐藏彩蛋 |
| `assets/setting_search_items.json` 里的中文注释 | 研发编写设置搜索配置时的排除说明，并非面向用户的彩蛋 |
| `android.permission.INSTALL_PACKAGES` | 新增权限声明，普通非系统应用在 Android 上无法实际获授，多为依赖合并或配置引入 |
| `liba6c4.so` / `libd1e471.so` | 替换 3.23.5 的 `libd243.so` / `libd985ae.so`，仍为 76 个 so 的常规哈希轮换 |
| 安装包比 3.23.5 瘦了约 6.8 MB（DEX 30→29） | 仍为完整 universal 包，不是 Play 拆包 |
| `content_red_packet_risk_reject.svg` | 广场红包触发风控拦截时的提示插图，不是隐藏红包 |

## 没进包

`Continue to X`、yellow cloth、under the cloth。黄布继续盯远程小程序 / CMS / `getUserAppFeatures` v3。  
`Binance Music`、`secret menu` 仍没有。
