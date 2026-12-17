# 垂足在底边延长线上，动点面积怎样算

几何有迹 · 2026-12-17

在「单动点与同高三角形面积」中，$P$ 沿 $BC$ 移动，$A$ 到直线 $BC$ 的高 $AD$ 为 5。当 $BP=2$ 时，垂足 $D$ 在线段 $BP$ 的延长线上，$\triangle ABP$ 的面积读数是 5。把 $P$ 拖过 $D$ 后，仍能用同一个面积式计算。[体验版模型目录](../CATALOG.md)

English summary — Use the distance to the base line to compute the two triangle areas as a point passes the altitude foot.

## 推导垂足两侧的面积

已知 $BC=10$、$BD=4$。设 $x=BP$，先取 $0<x<10$。$BP$ 和 $PC$ 都在直线 $BC$ 上，所以从 $A$ 到这两条底边所在直线的距离都是 $AD=5$。同高三角形的面积分别随各自的底长成正比。[《几何原本》第六卷命题 1](https://mathcs.clarku.edu/~djoyce/java/elements/bookVI/propVI1.html)

$$
S_{\triangle ABP}=\frac52x,\qquad
S_{\triangle APC}=\frac52(10-x).
$$

还可以用切分面积验证。若 $0<x<4$，$P$ 在线段 $BD$ 内，$\triangle ABP$ 的面积等于 $\triangle ABD$ 减去 $\triangle APD$，即 $10-\tfrac52(4-x)=\tfrac52x$。若 $4<x<10$，则改为相加，得到 $10+\tfrac52(x-4)=\tfrac52x$。$P$ 恰好到 $D$ 时，$\triangle ABP$ 就是 $\triangle ABD$。

![左图的 BP 为 2，垂足 D 在线段 BP 的延长线上。右图的 BP 为 5，P 在 BC 的中点。两图的虚线 AD 表示高。](images/35-common-height-on-an-extended-base.png)

两块面积之和是 $\frac12\cdot10\cdot5=25$。等面积要求两条底边相等，解 $x=10-x$ 得 $x=5$。当 $P=D$ 时，面积分别为 10 和 15。

## 观测靠近垂足和端点的读数

2026-12-17 在隔离环境中运行了 V1.2.0 体验版的八组绘图参数，并用生成的顶点独立计算两个三角形的面积。下表取自模型的实际读数。核对所用的生成页面与公开 APK 中的页面内容一致。[下载 V1.2.0 体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| $BP$ | $S_{\triangle ABP}$ | $S_{\triangle APC}$ |
| ---: | ---: | ---: |
| 0 | 0 | 25 |
| 2 | 5 | 20 |
| 3.9 | 9.75 | 15.25 |
| 4 | 10 | 15 |
| 4.1 | 10.25 | 14.75 |
| 5 | 12.5 | 12.5 |
| 10 | 25 | 0 |

## 验证范围与计划

模型把 $P$ 限制在线段 $BC$ 上。$P$ 与 $B$ 或 $C$ 重合时，相应三角形的面积读作零。课堂上可以先预测垂足两侧的读数，再从 $BP=3.9$ 调到 4.1，检查每增加 0.1 个长度单位时两块面积各改变多少。后续可在纸上把 $P$ 移到 $BC$ 的延长线上，重新检查两块三角形与原三角形之间的面积关系。
