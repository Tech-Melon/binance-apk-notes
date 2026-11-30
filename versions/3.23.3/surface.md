# 3.23.3 页面和客户端表面

Manifest 的 Activity 对过 3.22.4、3.22.3、3.20.6。Activity 在 base 和 universal 的 Manifest 里都声明，不受 so / 裁包影响，可以直接比。  
R8 签名里出现旧类不算新页面。

## Manifest 新增的 Activity（相对 3.22.4 / 3.22.3 / 3.20.6 都没有）

### 产品相关

| 类名 | 做什么 |
|---|---|
| `com.finance.marketdetail.feature.business.hkstock.HkStockMarketDetailActivity` | **港股行情详情页**。配 `equity-hk` 接口、`markets?at=tradfi&type=hkStocks` deeplink |
| `com.binance.c2c.chat_new.chatroom.ui.ChatRoomEntryActivity` | C2C 聊天室入口 |
| `com.binance.c2c.chat_new.contact.friendrequest.FriendRequestsActivity` | 好友请求 |
| `com.binance.c2c.chat_new.groupchat.joinrequest.list.JoinRequestsActivity` | 入群申请列表 |
| `com.mpc.wallet.tokenDetails.host.TokenDetailHostActivity` | 钱包代币详情宿主 |

### KYC / 证件扫描（SDK）

| 类名 | 做什么 |
|---|---|
| `com.bandroid.kyc.blinkid.BlinkIdHostActivity` / `com.microblink.blinkid.ux.activity.BlinkIdScanActivity` | BlinkID 证件扫描。配 so `libBlinkID.so`、host `*.microblink.com` |
| `io.uqudo.sdk.reader.id.view.NFCActivity` | uqudo 证件 NFC 读取 |
| `com.face.csg.lv5.sdk.detect.color.CircleFlashLivenessActivity` | 炫彩活体检测。配 so `libcsgface_v5.so` |

### 框架 / 库

| 类名 | 做什么 |
|---|---|
| `com.nezha.android.activity.NezhaPageSoftCloseActivity0`–`4` | Nezha 跨端页容器，5 个软关闭变体 |
| `androidx.biometric.internal.ui.FingerprintDialogActivity` | androidx 指纹对话框 |
| `androidx.media3.session.BluetoothValidationActivity` | media3 蓝牙校验，配新权限 `BLUETOOTH_PRIVILEGED` |

## Manifest 去掉的 Activity（相对 3.22.4 和 3.20.6 都没有）

| 类名 | 原来做什么 |
|---|---|
| `com.finance.delivery.feature.converter.DeliveryAssetConvertActivity` / `…SucceedActivity` | 交割资产换币。配 `delivery/order/coin-swap` 接口一起删 |
| `com.finance.um.feature.funds.converter.FutureAssetConvertActivity` / `…SucceedActivity` | 合约资产换币。配 `future/order/coin-swap` 一起删 |
| `com.face.csg.lv5.nfc.guild.NFCDetectActivity` | 旧 csg NFC 检测，被 uqudo / BlinkID 取代 |
| `com.wallet.cheetah.withdrawal.external.WithdrawalFeedbackActivity` | 提现反馈问卷，配 `apex/feedback/*WithdrawQuestionnaire` 一起删 |

## so（对照 3.20.6 universal，76 vs 76）

| 新增 | 删除 |
|---|---|
| `libBlinkID.so`（BlinkID 证件） | `libuqudoRbChecker.so` |
| `libcsgface_v5.so`（人脸 v5） | `libcsgface.so`（旧人脸） |
| `libuniffi_yttrium_wcpay.so`（WalletConnect **Pay**） | `libuniffi_yttrium.so`（旧 yttrium） |
| `libbdpmerger.so` | `libsafexEx.so` |
| `libc8b6.so` / `libd530a4.so`（哈希名） | `liba13f47.so` / `libddd4.so`（哈希名） |

哈希名 so 轮换不当业务。有意义的是 BlinkID、csgface v5、yttrium wcpay 三项。

## 域名和依赖

| 字符串 | 旧 | 新 |
|---|---|---|
| `https://api.pay.walletconnect.com` | 无 | **这版进包**。配 WalletConnect Pay |
| `https://blinkid-ota.microblink.com` / `https://models.cdn.microblink.com/resources` | 无 | **这版进包**。BlinkID 模型 OTA |
| `https://app.ondo.finance/legal-documentation?asset=nvdaon…` | 3.20.6/3.22.4 有 | **这版没有** |
| 小程序运行时 | 5.16.4 | **5.16.7** |
| 内置 MP id | `7w9dcecw3ejUBkzRwYdZ95` / `LSxE9EYsfAGGN698m8Qubk` / `cH6sYTb5RTJEkpuwrbn7zm` | 不变，3 个 |
| Flutter package | 15 | **12**，去掉 `fluttertoast` / `media_kit` / `wakelock_plus` |
| `lib/arm64-v8a` | 3.22.4 base 0 | **76**（universal）。相对 3.20.6 同数，是包装回归 |

接口仍打 `www.binance.com`。

## 这轮不单独立项的

- 相对 3.22.4 的 76 个 so、91 MB arsc、几万条中文：包装回归，不是新功能
- `res/raw/` 哈希名轮换、`META-INF/services` R8 名、DEX 全量 CRC 变
- 服务端开关的当前值
