# 把图形、控点和读数一起纳入回归验证

几何有迹 · 2026-12-05

把「相邻两角的平分线」从「例题位置」切到「OP 竖直」，$\angle MON$ 两次都读作 $60^\circ$。$\angle MOP$ 会从 $22^\circ$ 变为 $45^\circ$，射线 $OP$ 的控点也会移动。只看 $60^\circ$ 这一项，漏掉控点或画错其中一条射线都可能无法发现。[相邻两角的平分线为何保持固定夹角](25-adjacent-angle-bisectors.md)

English summary — Compare matched input settings, SVG and handle markup, and readouts across two builds of an interactive geometry app.

## 用相同的输入取样

改版前后的页面分别从空白的浏览器会话打开。按相同顺序选模型和情形，再设置相同参数。以体验版的角平分线模型为例，初始转角是 $52^\circ$，另外抽取滑块下限 $8^\circ$、中点 $60^\circ$ 和上限 $112^\circ$。有情形选项的模型分别进入各选项，有额外滑块的模型还检查相应端点。这样每组结果都对应明确的输入。

每到一个位置，记录模型标题、SVG 图形内容、控点层、读数区，以及主滑块的下限、上限和当前值。浏览器以相同字段顺序把记录转成文本，再计算 SHA-256。改前与改后的记录按模型及输入配对，逐个比对摘要。若某版把滑块下限从 $8^\circ$ 改成 $0^\circ$，即使初始图形和读数碰巧一致，记录也会产生差异。这个例子说明了为何要把参数范围一起保存。[W3C Web Cryptography API 的 digest 方法](https://www.w3.org/TR/2017/REC-WebCryptoAPI-20170126/#SubtleCrypto-method-digest)

## 观测 V1.2.0 的改版前后结果

下表来自 2026-12-04 在 Microsoft Edge 中完成的改前改后对照。2026-12-05 复核了两版保存的摘要记录。每条记录在对应输入下匹配一次，合计 1,315 组。另按原题的正确答案逐条检查自测反馈。[V1.2.0 重构与验证记录](../docs/refactor.md) · [统计记录](../docs/refactor-verification.json)

| 交付版本 | 模型数 | 匹配的状态组数 | 通过正确答案检查的自测 |
| --- | ---: | ---: | ---: |
| 数理模型库 | 195 | 1,109 | 195 |
| 公开体验版 | 32 | 206 | 32 |

页面对按压、移动和释放的响应还依赖输入坐标转换与事件处理。V1.2.0 的记录另有 $390\times 844$ 视口下的触摸流程，在手拉手模型中模拟两根手指分别移动两个控点，检查两个参数是否都改变。[Playwright 的设备模拟](https://playwright.dev/python/docs/emulation) · [双指拖动的控点分配](11-multitouch-pointer-lifecycle.md)

## 验证范围与计划

这次比较覆盖两版中选定的场景和离散参数点。SVG 文本相同，支持在这些检查点确认几何元素和读数一致。样式、字体、视口变换和触摸事件另有各自的验证范围。例如同一 SVG 的用户坐标可经不同视口变换映射到不同屏幕坐标。[W3C SVG 的坐标与视口](https://www.w3.org/TR/SVG2/coords.html)

本次双指记录来自浏览器模拟。后续真机计划是在 Android 上分别记录两指按下、移动和释放后的控点位置，并复查屏幕旋转后的坐标映射。要用当前版本手工复核文中的角度例子，可从体验版搜索「相邻两角的平分线」，依次打开「例题位置」和「OP 竖直」，同时看图、控点和三项读数。[下载 V1.2.0 体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)
