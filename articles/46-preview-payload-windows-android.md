# Windows 和 Android 体验版怎样核对同一套课程

几何有迹 · 2026-12-24

老师用 Windows 备课，学生用 Android 完成同一项练习。以 V1.2.0 为例，可以从发布附件里的 Windows ZIP 和 Android APK 取出课程资源，核对两个版本实际装入的页面和交互脚本。[V1.2.0 发布与校验值](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

English summary — Compare the byte-for-byte lesson markup and JavaScript in the Windows and Android preview packages after accounting for their packaging.

## 推导怎样让两端的页面可以逐字节对照

先按公开清单核对两个下载文件的 SHA-256，再读取其中的课程资源。Windows 版把 HTML 与 JavaScript 存在程序的两个独立资源中，由 WebView2 接收本机资源响应。Android 版将 JavaScript 内联到 HTML，解开 GZIP 后把整个页面交给 WebView。两种写法分别对应 HTML 的外链脚本和内联脚本。[WebView2 本地内容文档](https://learn.microsoft.com/microsoft-edge/webview2/concepts/working-with-local-content) · [Android WebView 本地内容文档](https://developer.android.com/develop/ui/views/layout/webapps/load-local-content#loaddatawithbaseurl) · [WHATWG 的脚本元素规范](https://html.spec.whatwg.org/multipage/scripting.html#the-script-element)

在用于比对的 Android 页面副本中，将内联脚本替换为和 Windows 相同的外链标签，去掉封装时写入页面头部的内容安全策略和 referrer 声明。这样就能把还原后的两份 HTML 逐字节比较，也能直接核对两份脚本。再从内联脚本重新计算摘要，检查它与 Android 页面声明的值是否一致。[W3C《内容安全策略》第 6.7.3.3 节](https://www.w3.org/TR/CSP3/)

## 观测 V1.2.0 的发布附件

2026-12-24 核对了 Windows ZIP 和 Android APK，两个文件的摘要均与该版本的公开清单一致。对包内资源的读取和比较在隔离环境中完成，Windows 程序作为二进制资源载体读取。结果如下。[V1.2.0 Windows 和 Android 下载](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| 检查项 | Windows x64 | Android |
| --- | --- | --- |
| 公开下载文件 | ZIP，293,141 字节 | APK，49,492 字节 |
| 页面原始大小 | 20,727 字节，引用独立脚本 | 98,467 字节，解压后含内联脚本 |
| 采用同一种脚本引用形式的页面 | 20,727 字节 | 20,727 字节，与 Windows 页面逐字节一致 |
| 脚本 | 77,452 字节 | 77,452 字节，与 Windows 脚本逐字节一致 |

Android 页面声明的内联脚本摘要与实际脚本一致。校验方法还用了一份内存副本作对照。将页面副本中的一个字节换成另一个值，长度仍为 20,727 字节，比较报告了内容差异。

## 验证范围与计划

这组结果覆盖 V1.2.0 两个发布附件里的课程模板、样式和脚本内容。课堂体验还涉及宿主的触控、字体和本地存储。后续可在两端用同一组凸透镜参数操作各自的界面，再记录物距、像距和成像提示。[可复核的凸透镜范例](45-thin-lens-two-sharp-positions.md) · [离线页面的数据与权限边界](02-offline-webview.md)
