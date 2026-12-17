# 3.24.1 参数和字段

键名在 3.24.1、3.23.5、3.23.3、3.22.4、3.20.6 五个包上做了整包字节搜索（dex + 完整 arsc + assets，UTF-8 和 UTF-16LE）。  
「新」= 这些包里只有 3.24.1 有。  
这是安装包里的字符串键，不是服务端开关的当前值。

## 确认新增的产品字段

| 键 | 像什么 |
|---|---|
| `tradFiTabInfo` | 赚币首页 v4 新增的 TradFi 标签数据块（实打已返回） |
| `basketAssets` / `basketName` / `basketType` | TradFi 股票/ETF 篮子资产、名称与类型 |
| `bStockSymbol` | bStocks 现货交易对符号（如 `NVDABUSDT`） |
| `dividendAsset` | 股息标的资产 |
| `tradFiEntityIsAe` | 当前 TradFi 业务主体是否为阿联酋（ADGM/AE） |
| `tradFiIsOtc` | TradFi 标的是否为 OTC 股票 |
| `futuresTradFiBlocked` | TradFi 合约是否受地区/合规拦截 |
| `chaseBasePrice` / `chaseBasePriceLabel` / `chasePrice` | 追价限价单基准价、标签与当前追价 |
| `chaseDistanceOption` / `chaseMaxDistance` / `chase_limit_order` | 追价距离选项、最大追价距离与订单标识 |
| `gridDensityEnumName` / `originalGridCount` | 策略网格密度枚举与初始网格数 |
| `a2ui_landing_subpage` / `a2ui_report_subpage` | AI Landing / 报告的 A2UI 子页面标识 |
| `WITHDRAW_BCB_RESOLUTION_FREEZE_v1` | 巴西央行 BCB 第 584/2026 号决议 24 小时提现冻结码 |
| `WITHDRAW_ONCHAIN_BRIDGE_FREEZE_AMOUNT_v1` | Base 跨链桥充值仅限 Base 提现冻结码 |
| `WITHDRAW_ADCB_INBOUND_FREEZE_AMOUNT_v1` | 阿联酋 ADCB 渠道首充 24 小时冻结码 |
| `ADGM_TNC_SIGN_BLOCK_CASE` | 账户受限时阻断签署 ADGM 条款的风控码 |

## 确认新增的开关

| 键 | 像什么 |
|---|---|
| `isHkStockNewsTabEnabled` | 港股详情页资讯 Tab 开关 |
| `showOTCButton` | 展示 OTC 交易入口按钮 |
| `showTokenizeButton` | 展示股票 1:1 代币化为 bStocks 按钮 |
| `showBasketTag` / `showStockTag` | 展示篮子标签 / 股票标签 |
| `skipLoadingIfStockSigned` | 已签署股票协议时跳过加载态 |
| `claw_access` | 出现在 `assets/setting_search_items.json`（`custom:claw_access`）与 `classes24.dex`，用于控制 AI 设置分组可见性 |
| `custom_tab_enabled` | `assets/setting_search_items.json` 自定义底部 Tab 设置入口开关 |
| `ai_chat_access` | `assets/setting_search_items.json` AI 聊天偏好设置入口开关 |
| `androidEnableLiveAvatarPrefetch` | 直播头像预拉取开关 |

## 查询参数

| 参数 | 用在哪 | 对照 |
|---|---|---|
| `a2uiSubpage` | `bnc://app.binance.com/ai/landing?a2uiSubpage=` | 3.24.1 首次出现 |
| `category=entryCard` | `bnc://app.binance.com/ai/landing?source=inline_crypto_tracker_landing_ranklist&category=entryCard` | 整条 deeplink 仅 3.24.1 |
| `pm=tCommodities` | `bnc://app.binance.com/markets/markets?at=spot&pm=tCommodities` | `tCommodities` 词旧，这条现货商品市场直达 deeplink 仅 3.24.1 |
| `startPageQuery=dGFiPWV0Zg`（`tab=etf`） | 赚币首页 v4 实打返回的 `S5n3rA8g9sWpUfVc6FAGYG` 小程序链接 | 服务端随 v4 接口下发 |

## 看起来像新、其实是旧的

- `isOpenClawMode` / `OpenClaw`（3.20.6 起就有；这版新的是 `claw_access`）
- `isOtc`、`tradFiIsAdr`、`tradFiPreferOptionsTab`、`chaseType`（3.23.3 / 3.23.5 就有）
- `currentBaskets`、`newGridCount`、`origGridCount`、`maxTrailingGridCount`（3.20.6 起就有）
- `android_jarvis_daily_market_news_enabled`、`android_jarvis_weekly_report_enabled`、`android_jarvis_price_alert_enabled`、`android_jarvis_indicator_alert_enabled`、`android_jarvis_voice_consent_enabled`、`android_themis_nezha_tool_enable`（3.20.6 起就有，这版只是被收录进 `assets/setting_search_items.json`）
- `uc-switch-to-brazil-need-master-body`（3.23.5 就有）
- `jarvis_setting_asr_model`（3.20.6 起就有）

## 调试字段

`hasMegliveDataPath=`、`megliveDataLength=`、`insightSupported=true but insight is null (未就绪 / apex 未透传)` 是日志。  
R8 签名整段不记。
