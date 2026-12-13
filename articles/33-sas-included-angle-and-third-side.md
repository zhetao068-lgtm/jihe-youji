# 两边都相等，为什么还要核对夹角

几何有迹 · 2026-12-13

打开「SAS：夹角旋转与全等」，左右两个三角形各有一条长 4 的边和一条长 5 的边。把右图夹角调成 $60^\circ$ 和 $90^\circ$，可以作出两个第三边长度不同的三角形。左图固定为 $65^\circ$，适合用来找出两图恰好全等的位置。[体验版模型目录](../CATALOG.md)

English summary — Keep the two adjacent sides at 4 and 5, derive two different third sides, and verify the 65° congruence condition in the preview.

## 推导夹角怎样确定第三边

模型用 $OA=O'A'=4$、$OB=O'B'=5$ 表示两组对应边。若 $\angle AOB=\angle A'O'B'$，可先把 $O$ 与 $O'$ 对齐，再把 $OB$ 与 $O'B'$ 对齐。两条长 4 的边沿同一方向放置时，端点 $A$ 与 $A'$ 也重合，第三边随之重合。这就是边角边判定中的夹角条件。[《几何原本》第一卷命题 4](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/propI4.html)

比较右图的两个位置。夹角为 $60^\circ$ 时，从 $A'$ 向底边作垂线，垂足为 $H$。用边长 4 的等边三角形作辅助图，可以看到 $O'H=2$，所以 $HB'=3$，$A'H^2=4^2-2^2=12$。于是 $A'B'^2=3^2+12=21$。夹角为 $90^\circ$ 时，两条给定边直接构成直角边，$A'B'^2=4^2+5^2=41$。[《几何原本》第一卷命题 47](https://mathcs.clarku.edu/~djoyce/java/elements/bookI/propI47.html)

![两幅共用邻边长度 4 和 5 的三角形。左侧夹角为 60 度，第三边为根号 21。右侧夹角为 90 度，第三边为根号 41。](images/33-sas-included-angle-and-third-side.png)

## 观测左右两图的夹角

2026-12-13 核对了 V1.2.0 体验版绘图函数的九组设置。由绘制坐标复算两条给定边、右侧夹角和第三边，再核对应用的 SAS 提示。第三边长度是从绘图坐标算出的近似值。「SAS」一列取自模型读数。[V1.2.0 公开体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| 右图夹角 | 右图第三边约为 | SAS 提示 |
| ---: | ---: | --- |
| $60^\circ$ | 4.58 | 夹角不同 |
| $64.9^\circ$ | 4.90 | 夹角不同 |
| $65^\circ$ | 4.91 | 成立 |
| $65.1^\circ$ | 4.92 | 夹角不同 |
| $90^\circ$ | 6.40 | 夹角不同 |

## 验证范围与计划

这组模型固定两条邻边长为 4 和 5，右图允许在 $15^\circ$ 至 $135^\circ$ 内转动。点击「SAS 全等」可以选中 $65^\circ$ 的关键位置。课堂后续可把一个三角形翻到公共底边的另一侧，要求先标出对应边和它们之间的角，再说明怎样通过翻折将两图重合。
