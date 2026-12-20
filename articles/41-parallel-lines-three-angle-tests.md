# 两条直线都能转动，三类角怎样判定平行

几何有迹 · 2026-12-20

上方直线已经转了 $9^\circ$，下方直线仍水平，同旁内角和是 $189^\circ$。把下方直线也转到 $9^\circ$，两个同位角都变成 $46.01^\circ$，同旁内角和回到 $180^\circ$。在「平行线判定与性质 · 三类角」中，可以用 $P$、$Q$ 两个控制点复现这个过程。[体验版模型目录](../CATALOG.md)

English summary — Turn the two lines independently to see how one difference controls corresponding angles, alternate interior angles, and the same-side interior angle sum.

## 推导三类角的共同条件

截线经过固定的 $A$、$B$。上方直线绕 $B$ 转动，下方直线绕 $A$ 转动。记从水平向右量到射线 $BP$、$AQ$ 的有向角分别为 $\alpha$、$\beta$，量到 $AB$ 的方向角为 $d$。在这个模型的范围内，图中下方同位角 $a=d-\beta$，上方同位角 $b=d-\alpha$。

上方的内错角与 $b$ 是对顶角，所以比较内错角也就是比较 $a$ 和 $b$。取截线同一侧的内角，下方用 $a$，上方用 $180^\circ-b$。因此

$$
\begin{aligned}
a-b &= \alpha-\beta,\\
a+(180^\circ-b) &= 180^\circ+\alpha-\beta.
\end{aligned}
$$

只要 $\alpha=\beta$，两个同位角相等、两个内错角相等、同旁内角互补同时成立。反过来，任取其中一条关系，都能推出 $\alpha=\beta$，从而判定两线平行。[《几何原本》第一卷命题 27](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/propI27.html) · [命题 28](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/propI28.html) · [命题 29](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/propI29.html)

![左图上方转 9 度、下方转 0 度，同旁内角和为 189 度。右图两条线同转 9 度后平行，同旁内角和为 180 度。两图都标出下方同位角 a 和上方同位角 b。](images/41-parallel-lines-three-angle-tests.png)

## 观测分别转动两个控制点

2026-12-20 在隔离环境中，用 V1.2.0 的控点映射和绘图逻辑复核了九组设置。每次移动一个控制点，记录另一点的数值，并从输出的线段坐标复算两条直线的方向。用于核对的生成页面与公开 APK 内的页面逐字节一致。表中是部分观察值。[V1.2.0 体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| $\alpha$ | $\beta$ | 下方同位角 | 上方同位角 | 同旁内角和 |
| ---: | ---: | ---: | ---: | ---: |
| $0^\circ$ | $0^\circ$ | 55.01° | 55.01° | 180° |
| $9^\circ$ | $0^\circ$ | 55.01° | 46.01° | 189° |
| $9^\circ$ | $9^\circ$ | 46.01° | 46.01° | 180° |
| $9^\circ$ | $12^\circ$ | 43.01° | 46.01° | 177° |
| $-13^\circ$ | $13^\circ$ | 42.01° | 68.01° | 154° |
| $13^\circ$ | $-13^\circ$ | 68.01° | 42.01° | 206° |
| $4.5^\circ$ | $4.499^\circ$ | 50.51° | 50.51° | 180° |

最后一组的方向差为 $0.001^\circ$，原始角和是 $180.001^\circ$。页面读数最多保留两位小数，所以屏幕上会同时出现两个 $50.51^\circ$ 和一个 $180^\circ$。证明里用的是几何量的等式，显示值适合观察变化趋势。

## 验证范围与计划

本次核对覆盖两个控点各自 $-13^\circ$ 到 $13^\circ$ 范围内的九组样本，以及这些设置对应的图形和读数。课堂上可打开「独立拖动」，让学生固定 $P$ 在 $9^\circ$，先算出使同旁内角和分别为 $177^\circ$、$180^\circ$ 的 $Q$ 转角，再用 $Q$ 的滑块复核。后续可在纸上换一条不同方向的截线，重新算出两个同位角及其差值。[同步播放和双点独立拖动](04-dragging-and-playback.md)
