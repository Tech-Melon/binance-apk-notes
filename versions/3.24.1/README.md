# 3.24.1

> 一句话：和 3.23.5 一样是 **universal**。TradFi 全面扩面：赚币首页 v4 新增 `TRAD_FI` 分区（含股票/ETF 篮子、`TRAD_FI_MASTER` 大师持仓、已上架的 `TRAD_FI_ETF`），双币投资支持传统金融资产，新增港股 bStocks 24/7、买股自动 1:1 代币化、美股股息排行（实打 200 只）与 OTC 股票；同时新增 C2C 独立资金账户及商家一键迁移（2027-01-18 停用旧资金账户）、追价限价单、钱包 Meme 模式与批量加账户、网格追加投资。Manifest 新增 7 个 Activity、删 3 个，小程序运行时升到 5.17.0，权限多出 `INSTALL_PACKAGES`。

| 项 | 3.23.5 universal | 3.24.1 universal |
|---|---|---|
| 对照文件 | `BNApp64.apk` | **`BNApp64 (1).apk`** |
| 体积 | 308.71 MB | **301.92 MB** |
| SHA256 | `49bb7ab1…009986b` | `2fad3ec72839746edccde18be17abc7fb147564657f06fb28501d5671a69775f` |
| versionCode | 100302305 | **100302401** |
| DEX | 30（294.07 MB） | **29**（260.97 MB） |
| 权限 | 48 | **49**（新增 `android.permission.INSTALL_PACKAGES`） |
| arm64 so | 76 | **76**。两个哈希名对调，没有新的具名 so |
| `resources.arsc` | 91.45 MB | **93.02 MB** |
| 小程序运行时 | 5.16.7 | **5.17.0**（新增 `renderer-service-hummer-chart`） |
| 内置 MP | 3 | 3，id 不变 |
| Flutter package | 12 | **12** |

两边都是 universal，`versionCode` 从 `100302305` 跨进 `100302401`，文件和字符串差集可以当产品候选。DEX 比上一版少了 1 个且未压缩体积缩了约 33 MB，属代码精简与重打包。

明文 `美股期权`、`Pre-IPO`、`WalletConnect`、`Futures Account Migration`、`HKEX`、`Cross-Market Order (XOR)`、`BOATS`、`股息率 TTM` **还在**；旧词 `Alpha 股票` 这版从包里去掉了。`Binance Music`、`secret menu`、`Continue to X`、黄布 **仍没进包**。`isOpenClawMode`、`com.sumsub`、`Blue Ocean`、`FINRA`、`HKSCC`、巴西 2026-11-30 迁移截止日都是旧词，不记作这版新增。

**本版没有：** 隐藏彩蛋、黄布、`Continue to X`、`Binance Music`、`secret menu`。

- [相对 3.23.5](changelog.md) · [对照长文](../../compare/3.23.5-3.24.1.md)
- [文案](copy.md) · [接口](apis.md) · [参数](params.md) · [页面](surface.md) · [彩蛋](easter.md)
