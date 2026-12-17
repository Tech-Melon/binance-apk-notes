# 币安 App 版本笔记

非官方对照笔记。记录每个 Android 版本相对上一版 **多了什么产品、文案、接口**。  
不含安装包、不含密钥、和币安无关联。

## 版本

| 版本 | 对照 APK | 相对上一版 | 笔记 |
|---|---|---|---|
| 3.17.1 | `BNApp64.apk` | 基线 | [versions/3.17.1](versions/3.17.1/README.md) |
| 3.18.4 | `binance-3-18-4.apk` | 人脸核验 + 股票划转 + 小程序 5.15 | [versions/3.18.4](versions/3.18.4/README.md) · [对照](compare/3.17.1-3.18.4.md) |
| 3.19.5 | `BNApp64_V3.19.5.apk` | 美股开卖文案 + 预测市场进广场 + 跟单自管 | [versions/3.19.5](versions/3.19.5/README.md) · [对照](compare/3.18.4-3.19.5.md) |
| 3.19.8 | `BNApp64_V3.19.8.apk` | 美股期权交易 UI + 期权链接口 | [versions/3.19.8](versions/3.19.8/README.md) · [对照](compare/3.19.5-3.19.8.md) |
| 3.20.1 | `币安 3.20.1.apk`（Play base，尚无 BNApp64） | AOR 路由 + 成本价改版 + 消息请求 + Flutter Square | [versions/3.20.1](versions/3.20.1/README.md) · [对照](compare/3.19.8-3.20.1.md) |
| 3.20.3 | `币安 3.20.3.apk`（Play base，尚无 BNApp64） | 美股定投 + For You/B9 + Jarvis 语音 + 行情简报播放 | [versions/3.20.3](versions/3.20.3/README.md) · [对照](compare/3.20.1-3.20.3.md) |
| 3.20.5 | `币安 3.20.5.apk`（Play base，尚无 BNApp64） | 钱包统一安全升级 + 批量恢复 + 预测事件接口 + 期权报价单设备 | [versions/3.20.5](versions/3.20.5/README.md) · [对照](compare/3.20.3-3.20.5.md) |
| 3.20.6 | `BNApp64 (2).apk`（universal，3.19.8 后第一份完整包） | 无新页面/新接口；完整包补回旧功能译文；4 句播放器限制英文 | [versions/3.20.6](versions/3.20.6/README.md) · [对照](compare/3.20.5-3.20.6.md) |
| 3.21.6 | `币安 3.21.6.apk`（Play base，上一版手头是 3.20.6 universal） | 美股期权开卖文案 + 备兑/现金担保 + Meme Rush + 资金账户迁移 | [versions/3.21.6](versions/3.21.6/README.md) · [对照](compare/3.20.6-3.21.6.md) |
| 3.22.3 | `币安 3.22.3.apk`（Play base，上一版 3.21.6 也是 Play base） | 美股正股可买 + 期权适当性评估 + P2P 返现和 C2C 路径 | [versions/3.22.3](versions/3.22.3/README.md) · [对照](compare/3.21.6-3.22.3.md) |
| 3.22.4 | `币安 3.22.4.apk`（Play base，上一版 3.22.3 也是 Play base） | 巴西合约迁 ADGM + 美股费用冻提现 + 聊天室警告 | [versions/3.22.4](versions/3.22.4/README.md) · [对照](compare/3.22.3-3.22.4.md) |
| 3.23.3 | `BNApp64.apk`（universal，3.20.6 后第一份完整包） | 美股期权本地化上线 + 港股行情实打 + TradFi 永续/Pre-IPO + bStocks 代币化 + WalletConnect | [versions/3.23.3](versions/3.23.3/README.md) · [对照](compare/3.22.4-3.23.3.md) |
| 3.23.5 | `BNApp64.apk`（universal，上一版 3.23.3 也是 universal） | bStock 跨市场 XOR 订单簿 + 股息率 + 链上提现限额 | [versions/3.23.5](versions/3.23.5/README.md) · [对照](compare/3.23.3-3.23.5.md) |
| 3.24.1 | `BNApp64 (1).apk`（universal，上一版 3.23.5 也是 universal） | TradFi 理财篮子/双币 + 港股 bStocks/股息榜/OTC + C2C 资金账户迁移 + 追价限价 + Meme 模式 | [versions/3.24.1](versions/3.24.1/README.md) · [对照](compare/3.23.5-3.24.1.md) |

## 每版里有什么

```text
versions/<版本>/
  README.md       一页看懂
  changelog.md    相对上一版
  copy.md         文案（新 / 旧 / 没进包）
  apis.md         接口（全量路径 + 实打）
  params.md       字段、开关、查询参数
  surface.md      页面、类名、域名、依赖
  easter.md       彩蛋和误判
```

`params.md` 和 `surface.md` 从 3.20.1 起写。3.19.8 及更早没有这两页。下一版复制 [`versions/_template`](versions/_template/README.md)。

## 不是什么

- 不是官方更新日志
- 不托管 APK
- 字符串差集不等于功能一定上线（有 feature flag / 区域）
- 「仅新窗口」不等于新句子，资源表重建会制造假新增
