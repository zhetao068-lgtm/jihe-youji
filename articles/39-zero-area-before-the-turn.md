# 为什么面积为零的时刻会是一整段

几何有迹 · 2026-12-19

在「拐弯动点与分段面积」中，$P$ 以每秒 1 个长度单位沿 $B\to D\to C$ 移动。它从 $B$ 走了 4 秒，位置已经变了，$\triangle ABP$ 的面积却还是零。要找出面积为零的全部时刻，应先判断 $P$ 何时离开底边所在的直线。[体验版模型目录](../CATALOG.md)

English summary — Derive the zero-area interval from a point moving on the extension of the base, then verify the change at the turn.

## 推导转弯时刻与面积

$AB=BD=8$，且 $A,B,D$ 共线。$DC$ 垂直于 $AB$ 所在直线，长度为 5。$P$ 经过 8 秒到 $D$，再走 5 秒到 $C$。设从出发起经过 $t$ 秒，取值范围为 $0\le t\le13$。[OpenStax 的匀速运动例题](https://openstax.org/books/elementary-algebra-2e/pages/3-5-solve-uniform-motion-applications)

$P$ 在 $BD$ 上时，三点 $A,B,P$ 共线，模型把这段的退化面积记为零。转弯以后，$P$ 到底边所在直线的垂距就是 $DP=t-8$。用同一条底边 $AB$ 计算面积。[《几何原本》第六卷命题 1](https://mathcs.clarku.edu/~djoyce/java/elements/bookVI/propVI1.html)

$$
S(t)=
\begin{cases}
0, & 0\le t\le 8,\\
4(t-8), & 8<t\le 13.
\end{cases}
$$

要求 $S=0$ 时，$0\le t\le8$ 的每一个时刻都符合，包括刚到 $D$ 的时刻。若要求 $S=12$，则在第二段解 $4(t-8)=12$，得到 $t=11$，落在第二段的时间范围内。到达 $C$ 时，面积为 20。

![左图是动点由 B 到 D 后沿竖直线走到 C 的路径，标出 11 秒时的三角形。右图的面积在第 0 到第 8 秒等于零，随后上升，11 秒时为 12，13 秒时为 20。](images/39-zero-area-before-the-turn.png)

## 观测转弯前后的读数

2026-12-19 在隔离环境中运行了 V1.2.0 体验版的八组绘图参数，并根据绘出的顶点复算面积。下表列出零面积区间、转弯邻近位置和终点的读数。核对所用的生成页面与公开 APK 内的页面内容一致。[下载 V1.2.0 体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| $t$（秒） | $P$ 到直线 $AB$ 的距离 | 面积 $S$ |
| ---: | ---: | ---: |
| 0 | 0 | 0 |
| 4 | 0 | 0 |
| 7.99 | 0 | 0 |
| 8 | 0 | 0 |
| 8.01 | 0.01 | 0.04 |
| 11 | 3 | 12 |
| 13 | 5 | 20 |

## 验证范围与计划

公式适用于模型设定的 $B\to D\to C$ 路径，运行核对选取了区间内的八个时刻。课堂上可以先预测从 7.99 秒到 8 秒、从 8 秒到 8.01 秒时面积分别增加多少，再让学生找到图上的转折点。后续可让动点从 $B$ 朝底边所在直线以外的方向出发，重新推导高度与时间的分段关系。
