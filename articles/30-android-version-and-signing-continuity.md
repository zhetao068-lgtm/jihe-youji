# Android 体验版更新前怎样核对版本、应用 ID 和签名

几何有迹 · 2026-12-11

几何有迹连续两版 Android 体验包的文件名相同。核对它们能否按同一个应用的更新路径交付，需要从安装包读取版本序号、应用 ID 和签名证书。这里用公开的 V1.1.0 和 V1.2.0 两个安装包做一次文件级复核。[V1.1.0 发布页](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.1.0) · [V1.2.0 发布页](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

English summary — Inspect two public Android APKs for their version sequence, application ID, signing certificate, and published checksums before testing an in-place update.

## 推导从版本显示到更新身份

Android 包清单里，`versionName` 是显示给用户的版本名，`versionCode` 是用来比较版本先后的整数。Android 用内部序号防止常规安装降到更低的版本。应用 ID 标识设备上的应用。对这次沿用同一签名的体验包，可以核对两个包的应用 ID、签名证书和版本序号。[Android 版本字段](https://developer.android.com/studio/publish/versioning) · [Android 应用 ID](https://developer.android.com/build/configure-app-module#set-application-id) · [Android 应用签名](https://developer.android.com/studio/publish/app-signing)

先从各自的发布页取得 APK 和 `SHA256SUMS.txt`，把每份 APK 的 SHA-256 与对应发布页的清单比对。随后用 Android SDK Build Tools 的 `aapt2 dump badging 文件名.apk` 读取包清单，用 `apksigner verify --verbose --print-certs 文件名.apk` 验证包签名并读取签名证书的 SHA-256 摘要。两个 APK 的文件摘要对应各自的文件字节，证书摘要对应签名者的证书。[AAPT2 的 dump 子命令](https://developer.android.com/tools/aapt2#dump) · [apksigner 的 verify 选项](https://developer.android.com/tools/apksigner)

## 观测两个公开安装包

2026-12-11 重新下载两版体验 APK 及其校验表。两份 APK 的 SHA-256 均与各自的发布校验表相符，两个文件的摘要互不相同。

| 检查项 | V1.1.0 | V1.2.0 |
| --- | --- | --- |
| 清单版本名 `versionName` | 1.1.0 | 1.2.0 |
| 清单更新序号 `versionCode` | 2 | 3 |
| 清单最低 API | 26 | 26 |
| APK 签名验证 | v2、v3 通过 | v2、v3 通过 |

两份安装包的应用 ID 相同，签名证书的 SHA-256 摘要也相同。加上更新序号从 2 递增到 3，这三项静态结果符合本次同应用更新的核对目标。

## 验证范围与计划

这次观测范围是公开 APK 的文件完整性、清单和签名。真机验证可先在测试设备上安装 V1.1.0，建立一条模拟收藏和一份答题草稿，再覆盖安装 V1.2.0，检查能否启动并恢复这些测试记录。记录设备的 Android 版本，有助于把后续发现定位到实际覆盖的系统环境。

同一个版本发布时还会核对模型的绘制和交互结果。可参照[把图形、控点和读数一起纳入回归验证](26-dynamic-model-regression.md)。
