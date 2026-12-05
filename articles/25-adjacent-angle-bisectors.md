# 相邻两角的平分线为何保持固定夹角

几何有迹 · 2026-12-05

在 $120^\circ$ 的 $\angle AOB$ 内转动射线 $OP$，分别平分 $\angle AOP$ 和 $\angle POB$。两条平分线都在转，它们之间的夹角是多少？在「相邻两角的平分线」里，可以先选「例题位置」，再选「OP 竖直」，比较三项角度读数。[体验版模型目录](../CATALOG.md)

English summary — Derive the invariant angle between adjacent bisectors, check nine positions in the 120° model, and compare the result with nested angles.

## 推导相邻两角的夹角

记 $\alpha=\angle AOB$，$\theta=\angle AOP$，其中 $0<\theta<\alpha\le 180^\circ$。令 $OM$ 平分 $\angle AOP$，$ON$ 平分 $\angle POB$。在 $\angle AOB$ 内，从 $OA$ 向 $OB$ 依次经过 $OM$、$OP$、$ON$，所以 $\angle MON$ 等于 $\angle MOP$ 与 $\angle PON$ 之和。[角平分线的尺规构造（《几何原本》I.9）](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/propI9.html) · [角度的可加性（Illustrative Mathematics）](https://tasks.illustrativemathematics.org/content-standards/4/MD/C/7)

$$
\begin{aligned}
\angle MOP &= \frac{\theta}{2}, &
\angle PON &= \frac{\alpha-\theta}{2}, \\
\angle MON &= \frac{\theta}{2}+\frac{\alpha-\theta}{2}
             = \frac{\alpha}{2}.
\end{aligned}
$$

例如，$\alpha=120^\circ$ 时把 $OP$ 从 $44^\circ$ 转到 $90^\circ$，$\angle MOP$ 增加 $23^\circ$，$\angle PON$ 正好减少 $23^\circ$。若外侧两条射线构成平角，夹角便是 $90^\circ$。做题时可以先把两条平分线分别标在各自的原角里，再判断公共射线是否位于两条平分线之间。

![AOB 为 120 度，AOP 为 44 度。虚线 OM 和 ON 分别平分 AOP 和 POB，OP 将 MON 分成 22 度和 38 度。](images/25-adjacent-angle-bisectors.png)

## 推导两个角重叠时的夹角

沿用图中的 $OA$、$OP$、$OB$，把第二条平分线换成 $\angle AOB$ 的平分线 $ON'$。以 $OA$ 为 $0^\circ$，$OM$ 的方位角为 $22^\circ$，$ON'$ 的方位角为 $60^\circ$，所以 $\angle MON'=60^\circ-22^\circ=38^\circ$。这里，两个原角共用外边 $OA$。先写出两条平分线相对 $OA$ 的方位角，再取差值，就能判断这种重叠题图。

## 观测模型读数与射线方向

2026-12-05 用与 V1.2.0 公开 APK 页面内容一致的构建输入，在隔离环境中执行了九组参数的绘图流程。逐组核对 $OP$ 的控点方向、两条虚线的方向和三个角度读数，以下为其中五组。[V1.2.0 体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| $\angle AOP$ | $\angle MOP$ | $\angle PON$ | $\angle MON$ |
| ---: | ---: | ---: | ---: |
| $8^\circ$ | $4^\circ$ | $56^\circ$ | $60^\circ$ |
| $44^\circ$ | $22^\circ$ | $38^\circ$ | $60^\circ$ |
| $60^\circ$ | $30^\circ$ | $30^\circ$ | $60^\circ$ |
| $90^\circ$ | $45^\circ$ | $15^\circ$ | $60^\circ$ |
| $112^\circ$ | $56^\circ$ | $4^\circ$ | $60^\circ$ |

## 验证范围与计划

体验版固定 $\angle AOB=120^\circ$，滑块范围为 $8^\circ$ 至 $112^\circ$，间隔 $0.1^\circ$。本次核对的是模型生成的方向和读数。滑块两端仍在角内，$OP$ 与外边重合时出现的零度子角属于可继续研究的退化情形。后续可在手机上记录靠近两个端点时的实际操作读数，并用另一组外角检验课堂推导。

课堂练习可以取 $\angle AOB=160^\circ$，令 $\angle MOP:\angle PON=3:5$，先求 $\angle MON$，再反求 $OP$ 的位置。总夹角为 $80^\circ$，两个半角为 $30^\circ$ 和 $50^\circ$，因此 $\angle AOP=60^\circ$。

想了解怎样复查同一个模型在改版前后的绘图结果，可读[把图形、控点和读数一起纳入回归验证](26-dynamic-model-regression.md)。
