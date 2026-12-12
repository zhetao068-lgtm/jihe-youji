# 相似三角形的边长减半，面积为什么变成四分之一

几何有迹 · 2026-12-12

在「三角形相似 · AA、SAS 与 SSS」中点击「三角形中位线」，会看到 $AD:AB=0.5:1$，面积比为 $0.25:1$。再看「例题位置」，边长比显示 $0.67:1$，面积比显示 $0.44:1$。画出两条对应的高，就能解释第一个读数。保留比例的精确值，还能复核第二个读数。[体验版模型目录](../CATALOG.md)

English summary — Derive the square law for similar-triangle areas and compare the rounded readouts for the exact ratio 2/3 and the slider value 0.67.

## 推导底边和高的比例

令 $D$ 在 $AB$ 上，$E$ 在 $AC$ 上，且 $DE\parallel BC$。由平行线的同位角相等，$\angle ADE=\angle ABC$，$\angle AED=\angle ACB$，因此 $\triangle ADE\sim\triangle ABC$。按顶点 $A,D,E$ 和 $A,B,C$ 的顺序写对应边，可得 $k=AD/AB=DE/BC$。[《几何原本》第六卷命题 2](https://mathcs.clarku.edu/~djoyce/java/elements/bookVI/propVI2.html)

从 $A$ 向 $BC$ 作垂线，垂足为 $H$，这条垂线与 $DE$ 交于 $H'$。图中 $\triangle ADH'$ 和 $\triangle ABH$ 都有直角，又共用顶点 $A$ 的夹角，因此相似。从这两个直角三角形得到 $AH'/AH=AD/AB=k$。面积公式里，底边和高各提供一个比例 $k$。[《几何原本》第六卷命题 19](https://mathcs.clarku.edu/~djoyce/java/elements/bookVI/propVI19.html)

$$
\frac{S_{\triangle ADE}}{S_{\triangle ABC}}
=\frac{\tfrac12\, DE\cdot AH'}{\tfrac12\, BC\cdot AH}
=\frac{DE}{BC}\cdot\frac{AH'}{AH}=k^2 .
$$

![平行截线 DE 在三角形 ABC 内截出小三角形 ADE。A 到两条底边的垂足分别为 H′ 和 H。图中截线取中位线位置，小三角形的底和高分别是大三角形的一半。](images/31-similar-triangle-area-ratio.png)

## 观测两个显示为 0.67 的系数

2026-12-12 在隔离环境核对了体验版的九组绘图参数。由实际绘出的两个三角形计算底、高和面积，所得比例与公式一致。下表保留应用显示的近似值。核对所用的生成页面与 V1.2.0 公开 APK 的页面内容一致。[V1.2.0 体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| 设置 | 实际参与计算的 $k$ | 边长比读数 | 面积比读数 |
| --- | ---: | ---: | ---: |
| 滑块下限 | $0.17$ | 0.17∶1 | 0.03∶1 |
| 三角形中位线 | $1/2$ | 0.5∶1 | 0.25∶1 |
| 例题位置 | $2/3$ | 0.67∶1 | 0.44∶1 |
| 滑块调到 0.67 | $0.67$ | 0.67∶1 | 0.45∶1 |
| 滑块上限 | $0.93$ | 0.93∶1 | 0.86∶1 |

「例题位置」用 $2/3$ 求平方，得到 $4/9$，显示为 0.44。滑块取 $0.67$ 时，平方为 $0.4489$，显示为 0.45。两次边长比都舍入为 0.67，面积比仍按各自的内部数值计算。

## 验证范围与计划

体验版的滑块范围为 $0.17\le k\le0.93$，步长为 $0.01$。本次验证覆盖参数计算、绘图坐标和显示值。纸笔练习可以先从精确面积比 $9:25$ 反求边长比 $3:5$，再说明为什么两个对应的高也成 $3:5$。后续可在手机上分别点击「例题位置」和拖到 0.67，核对触控操作后出现的读数。
