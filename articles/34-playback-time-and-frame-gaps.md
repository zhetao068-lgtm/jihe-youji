# 动角播放怎样随经过的时间推进

几何有迹 · 2026-12-13

在「SAS：夹角旋转与全等」中，从 $15^\circ$ 开始播放，夹角在经过 3 秒时算到 $65^\circ$。若相邻两次绘制发生在第 2.8 秒与第 3.2 秒，画面会从约 $61.67^\circ$ 跳到约 $68.33^\circ$。因此，想在课堂上停在全等位置，可以点模型里的「SAS 全等」。[两边都相等，为什么还要核对夹角](33-sas-included-angle-and-third-side.md)

English summary — Derive an elapsed-time playback rule, feed sparse and dense frame timestamps to the actual animation routine, and check a skipped key pose.

## 推导从时间差到夹角

播放开始时，应用记录起始角度和时间。每次动画回调给出一个时间戳，应用用这次回调与播放开始的时间差求当前角度。示范的连续角度模型按 7.2 秒走完 $15^\circ$ 到 $135^\circ$ 的全程，角度每秒增加 $120^\circ/7.2$。[HTML 动画帧规范](https://html.spec.whatwg.org/multipage/imagebitmap-and-animations.html#animation-frames) · [W3C High Resolution Time](https://www.w3.org/TR/hr-time-3/)

记从播放开始经过 $t$ 秒，起始角为 $\theta_0$，当前角度可以写成

$$
\theta(t)=\min\left(135^\circ,\,\theta_0+\frac{120^\circ}{7.2}\,t\right).
$$

从 $15^\circ$ 开始时，代入 $t=3$ 得 $65^\circ$。当回调时刻超过终点，计算值被限制在 $135^\circ$，随后结束播放。

## 观测不同的回调时刻

2026-12-13 使用与 V1.2.0 公开 APK 页面内容一致的构建输入，在隔离环境执行现有的播放、绘图和停止逻辑。为同一个模型输入七组预先设定的回调时刻，记录角度及是否继续请求下一帧。下表列出其中几组的关键结果。[V1.2.0 公开体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| 回调设置 | 经过时间 | 关键结果 |
| --- | ---: | --- |
| 从 $15^\circ$ 起，密集取样 | 3 秒 | 第 188 次回调到 $65^\circ$ |
| 从 $15^\circ$ 起，稀疏取样 | 3 秒 | 第 4 次回调到 $65^\circ$ |
| 两帧跨过全等位置 | 2.8 秒、3.2 秒 | 约 $61.67^\circ$、$68.33^\circ$ |
| 终点之后才收到回调 | 7.45 秒 | 停在 $135^\circ$ |
| 从 $65^\circ$ 开始播放 | 4.2 秒 | 停在 $135^\circ$ |

![随时间增加的夹角曲线。实心点表示回调到达的 2.8 秒与 3.2 秒。空心点表示这组测试没有取样的 3 秒，对应 65 度。](images/34-playback-time-and-frame-gaps.png)

跨帧的样本中，两次回调的 SAS 提示都是「夹角不同」。图上空心点对应公式给出的 $65^\circ$。应用若收到恰好在 3 秒的回调，就会绘制这个位置，表中密集和稀疏两组都验证了这一点。

## 验证范围与计划

本次取样时刻由测试设定，结果覆盖角度计算、关键位置和终点处理。后续可在手机前台连续播放，记录实际回调间隔，并在出现较长间隔时比较开始、经过关键角和到达终点的读数。需要逐帧讲解全等条件时，可用模型提供的关键位置按钮复查。
