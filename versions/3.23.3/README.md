# 3.23.3

> 一句话：这是 3.20.6 之后**第一份 universal 完整包**（`BNApp64.apk`），上一版 3.22.4 是 Play base。相对 3.22.4 多出来的 76 个 so、完整中文、91 MB arsc 全是**包装**，不是新功能。真正的产品面看 ASCII 层（接口 / Activity / deeplink）和已本地化的中文：**美股期权正式本地化上线**（明文「美股期权」首次进包），**港股行情接口上线并实打成功**，TradFi 永续合约 + Pre-IPO + 适当性问卷，bStocks 代币化 24/7，Binance AI Pro 全量，WalletConnect（含 Pay），C2C 聊天室 / 好友 / 入群申请，Launchpool × 赚币 BNB。

| 项 | 3.22.4 Play base | 3.23.3 universal | 3.20.6 universal（同包装基准） |
|---|---|---|---|
| 对照文件 | `币安 3.22.4.apk` | **`BNApp64.apk`** | `BNApp64 (2).apk` |
| 体积 | 271.60 MB | **309.95 MB** | 306.82 MB |
| SHA256 | `41258c20…947fb5ce` | `4c240c058a4da73141fbf18c4c3c8a35fbb0e65fa1931b012e40530443ef3660` | — |
| versionCode | 100302204 | **100302303** | — |
| DEX | 25（231.32 MB） | **30**（未压缩 293.76 MB） | 28（255.98 MB） |
| 权限 | 46 | **48** | 47 |
| arm64 so | 0 | **76** | 76 |
| `resources.arsc` | 7.44 MB | **91.24 MB** | 87.52 MB |
| 小程序运行时 | 5.16.4 | **5.16.7** | 5.16.4 |
| 内置 MP | 3 | 3，id 不变 | 3 |
| Flutter package | 15 | **12** | 15 |

**包装提醒。** 3.22.4、3.22.3、3.21.6 都是 Play base，上一份 universal 是 3.20.6（2026-09）。所以相对 3.22.4 的 so、完整中文、完整 arsc 差集不是产品变化。so / Flutter 包 / 权限的真对照只能和 3.20.6 做；中文文案因为中间的 base 包不带中文、3.20.6 又早于期权功能，**无法精确定位每句的引入版本**，只能确认"磁盘上任何包都没有过"。

真对照 3.20.6：权限多 `BLUETOOTH_PRIVILEGED`（配 `androidx.media3` 蓝牙校验页）；so 换了 `libBlinkID.so`、`libcsgface_v5.so`、`libuniffi_yttrium_wcpay.so`（WalletConnect Pay），其余哈希名轮换；小程序运行时 5.16.4 → **5.16.7**；Flutter 去掉 `fluttertoast` / `media_kit` / `wakelock_plus`。

明文 `美股期权`、`WalletConnect`、`Pre-IPO`、`备兑`、`现金担保` **首次进包**。`Binance Music`、`secret menu`、`Continue to X`、黄布 **仍没进包**。`Options (Coming soon)`、`Covered Call` / `Cash-Secured Put` 英文、`you found` 仍是旧串。

**本版没有：** 隐藏彩蛋、黄布、`Binance Music`、`secret menu`。so / 中文 / 完整 arsc 相对 3.22.4 的差集都是包装。

- [相对 3.22.4](changelog.md) · [对照长文](../../compare/3.22.4-3.23.3.md)
- [文案](copy.md) · [接口](apis.md) · [参数](params.md) · [页面](surface.md) · [彩蛋](easter.md)
