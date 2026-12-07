# 3.23.5

> 一句话：和 3.23.3 一样是 **universal**。bStock 订单簿多了跨市场 XOR：标准档只看币安现货撮合，XOR 把 NYSE ArcaBook 和 BOATS 的流动性叠进去。同时多了股息率 / 派息率说明、链上提现限额页、聊天引用（最多 5 条）。没有新 Activity。

| 项 | 3.23.3 universal | 3.23.5 universal |
|---|---|---|
| 对照文件 | `BNApp64.apk` | **`BNApp64.apk`** |
| 体积 | 309.95 MB | **308.71 MB** |
| SHA256 | `4c240c05…43ef3660` | `49bb7ab1ff6c0f837170933e169454e37b73008babc9b5e169a9a1fbc009986b` |
| versionCode | 100302303 | **100302305** |
| DEX | 30（293.76 MB） | **30**（294.07 MB） |
| 权限 | 48 | **48**，相对上一版无增减 |
| arm64 so | 76 | **76**。两个哈希名对调，没有新的具名 so |
| `resources.arsc` | 91.24 MB | 91.45 MB |
| 小程序运行时 | 5.16.7 | **5.16.7** |
| 内置 MP | 3 | 3，id 不变 |
| Flutter package | 12 | **12** |

两边都是 universal。`versionCode` 从 `100302303` 到 `100302305`，中间的 `100302304` 磁盘上没有。文件和字符串差集可以当产品候选。

明文 `美股期权`、`Pre-IPO`、`WalletConnect`、`Futures Account Migration`、`HKEX` **还在**。`Binance Music`、`secret menu`、`Continue to X`、黄布 **仍没进包**。`ICE Data Services` 和 `NYSE ArcaBook` 这两个名字 3.23.3 就有，这版新的是把它们和 `BOATS` 收成 XOR 订单簿。

**本版没有：** 新的 Manifest Activity、隐藏彩蛋、黄布、`Binance Music`、`secret menu`。

- [相对 3.23.3](changelog.md) · [对照长文](../../compare/3.23.3-3.23.5.md)
- [文案](copy.md) · [接口](apis.md) · [参数](params.md) · [页面](surface.md) · [彩蛋](easter.md)
