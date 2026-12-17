# 画布缩放后，拖动怎样定位同一个数学点

几何有迹 · 2026-12-17

在「单动点与同高三角形面积」中，$BP=4$ 对应画布坐标 $(270,332)$。同一个点在大小不同的画布上会落到不同的触点坐标。应用要把触点位置换回画布坐标，再计算 $BP$。[垂足在底边延长线上的面积例子](35-common-height-on-an-extended-base.md)

English summary — Map pointer coordinates back through the SVG viewport transform, then verify scaling, padding, and a press offset using a geometric model.

## 推导从触点反算画布坐标

触点事件的 `clientX` 和 `clientY` 以页面视口为基准。SVG 在自己的 `viewBox` 中绘图。浏览器给出的坐标变换包含缩放和画布位置等信息。应用用它的逆变换，把触点坐标换回 SVG 坐标。[CSSOM View 的 clientX 与 clientY](https://www.w3.org/TR/cssom-view-1/#extensions-to-the-mouseevent-interface) · [SVGGraphicsElement 的 getScreenCTM](https://www.w3.org/TR/SVG2/types.html#InterfaceSVGGraphicsElement)

在等比缩放的例子里，设缩放倍率为 $s$，绘制区域的左上角在视口中的坐标为 $(L,T)$。对触点 $(u,v)$，SVG 坐标为

$$
(X,Y)=\left(\frac{u-L}{s},\,\frac{v-T}{s}\right).
$$

假设把 $640\times414$ 的图放进左上角为 $(16,90)$、大小为 $320\times280$ 的框里。图居中等比缩小后高 207，上侧留白为 $(280-207)/2=36.5$。此时 $s=0.5$，$L=16$，$T=126.5$。触点 $(151,292.5)$ 反算为 $(270,332)$。在同高三角形模型中，起点 $B$ 的画布横坐标是 86，每个长度单位对应 46 个画布单位，因此 $BP=(270-86)/46=4$。[SVG 视框的缩放和平移规则](https://www.w3.org/TR/SVG2/coords.html#ComputingAViewportsTransform)

## 观测六组拖动情形

2026-12-17 用与 V1.2.0 公开 APK 页面一致的构建输入，在隔离环境执行了按下、反算坐标及移动逻辑。测试提供不同的视口变换和触点，各组都从 $BP=2$ 开始。[下载 V1.2.0 体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| 视口与拖动设置 | 移动时的触点 | 反算出的 SVG 触点 | 最终 $BP$ |
| --- | --- | --- | ---: |
| $640\times414$，等大绘制 | $(290,432)$ | $(270,332)$ | 4 |
| $320\times280$，上下留白 | $(151,292.5)$ | $(270,332)$ | 4 |
| $740\times414$，左右留白 | $(355,382)$ | $(270,332)$ | 4 |
| 窄框内偏按圆点 | $(154,290.5)$ | $(276,328)$ | 4 |
| 等大绘制，拖过端点 $C$ | $(658,432)$ | $(638,332)$ | 10 |
| 移动时取不到变换矩阵 | $(290,432)$ | — | 2 |

偏按的情形里，按下时记录的「从触点到点心」位移为 $(-6,4)$。移动回调把这段位移加到反算坐标 $(276,328)$，点心仍到达 $(270,332)$。拖过右端点时，位置参数被限制在 $BP=10$。

## 验证范围与计划

这里用人工设置的变换和触点核对缩放、留白、偏按及端点。后续可在手机横屏和竖屏下分别把 $P$ 拖到 $BP=4$，再比较读数和实际手指落点。双指拖动时怎样为每个触点分配控点，在另一篇文章中单独验证。[双指拖动的控点分配](11-multitouch-pointer-lifecycle.md)
