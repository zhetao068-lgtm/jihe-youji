# 手拉手转过 90°，两条线段什么时候相交

几何有迹 · 2026-12-26

在「手拉手 · 等边、直角与任意同向等角」里，选「双等腰直角 · 90°」，把 $OA$ 和 $OC$ 都设为 3。开启独立拖动，把 $A$ 固定在圆心右侧，再将 $C$ 的方位从 $60^\circ$ 调到 $120^\circ$。$AC$ 和 $BD$ 所在直线始终垂直，交点从延长线移进两条线段。要找出转变的位置，可以把两条连线看成同一个圆的弦。[体验版模型目录](../CATALOG.md)

English summary — Two chords related by a 90-degree rotation have perpendicular supporting lines. Use their distance from the center to locate the intersection relative to the chords.

## 推导由弦心距判断交点

$B$、$D$ 分别由 $A$、$C$ 绕 $O$ 同向转 $90^\circ$ 得到。四点都在半径为 $r=3$ 的圆上。只要 $A$ 和 $C$ 分开，$AC$ 和 $BD$ 所在直线就垂直。把它们的交点记为 $X$，从 $O$ 向两条直线作垂线，垂足依次为 $H$、$K$。

旋转把第一条直线连同垂足转到第二条，所以 $OH=OK=d$。当 $d>0$ 时，$OHXK$ 是边长为 $d$ 的正方形，故 $OX=\sqrt2\,d$。$H$ 同时是弦 $AC$ 的中点，半弦长为 $\sqrt{r^2-d^2}$。因此 $HX=d$ 不超过半弦长时，$X$ 才在线段 $AC$ 上。另一条弦的判定相同。[《几何原本》第三卷命题 3](https://mathcs.clarku.edu/~djoyce/java/elements/bookIII/propIII3.html) · [勾股定理](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/propI47.html)

把 $OA$ 与 $OC$ 的较小夹角记为 $\gamma$。当 $0^\circ<\gamma<180^\circ$ 时，$\angle AOH=\gamma/2$。在直角三角形 $AOH$ 中，比一比 $AH$ 和 $OH$ 就能判断。

- $0^\circ<\gamma<90^\circ$ 时，$AH<OH$，交点落在两条线段的延长线上。
- $\gamma=90^\circ$ 时，$AH=OH$，两条线段在一个共用端点相接。
- $90^\circ<\gamma<180^\circ$ 时，$AH>OH$，交点落在两条线段的内部。

$\gamma=180^\circ$ 时，两条线段都是直径，交点就是 $O$。$\gamma=0^\circ$ 时，$A$ 与 $C$ 重合，两条线段都退化成点。

![两幅同圆手拉手图。左图圆心角 60 度，X 位于两条弦的虚线延长线上。右图圆心角 120 度，X 位于两条实线弦的内部。](images/49-rotation-chords-intersection.png)

## 观测交点越过圆周的前后

2026-12-26，使用能重现 V1.2.0 公开 APK 课程页面的构建输入，核对了 12 组 $A$、$C$ 方位。从实际绘图给出的弦端点算出交点 $X$，再检查它是否落在两个线段范围内。下表的 $OX$ 是用端点坐标复算的距离，保留三位小数。[V1.2.0 体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| $A$ 固定向右时 $C$ 的方位 | 较小夹角 $\gamma$ | $OX$ | 交点位置 |
| ---: | ---: | ---: | --- |
| 0° | 0° | — | 线段退化 |
| 60° | 60° | 3.674 | 延长线上 |
| 89.9° | 89.9° | 3.003 | 延长线上 |
| 90° | 90° | 3.000 | 共用端点 |
| 90.1° | 90.1° | 2.997 | 线段内部 |
| 120° | 120° | 2.121 | 线段内部 |
| 180° | 180° | 0.000 | 线段内部 |
| 270° | 90° | 3.000 | 共用端点 |

把 $C$ 拖过一整圈时，$90^\circ$ 和 $270^\circ$ 两个方位都对应较小夹角 $90^\circ$，所以会在圆周上各出现一次端点相接。

## 验证范围与计划

这里的角度判据针对四点同圆、两组都转 $90^\circ$ 的设置。课堂上可以先固定 $A$，让学生预测 $89.9^\circ$ 和 $90.1^\circ$ 时交点在圆周哪一侧，再用图里的两条弦复核。后续可把 $OA$ 和 $OC$ 调成不同长度，逐条用端点范围检查交点。[手拉手模型的旋转对应](05-hand-in-hand-rotations.md)
