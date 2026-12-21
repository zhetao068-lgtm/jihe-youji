# 连续拖动两个点，离线练习会保存哪个位置

几何有迹 · 2026-12-21

把 $Q$ 留在矩形的 $D$，将 $P$ 从 $B$ 拖到 $BC$ 上，面积读数一直是 24。要判断重开练习后有没有回到刚才的位置，得核对两个点各自的参数。连续拖动之后立刻切走页面，也要检查最新位置来不来得及保存。[两个动点保持最大面积的例子](43-rectangle-peak-independent-positions.md)

English summary — Simulate a burst of point changes and check which positions are written by a timer, a visibility event, and a page-hide event.

## 推导同一轮拖动怎样安排一次写入

每次控点变化，页面先把当前练习的两个位置更新到内存。第一笔尚未写入的调整会安排一个 200 毫秒的定时回调。在它执行之前，后续的拖动继续更新内存，沿用这次定时安排。回调执行时读取当时的最新值，再把记录写到网页本地存储。[WHATWG 的定时器规范](https://html.spec.whatwg.org/multipage/timers-and-user-prompts.html#timers) · [网页本地存储规范](https://html.spec.whatwg.org/multipage/webstorage.html#the-localstorage-attribute)

页面收到 `visibilitychange` 且变为隐藏时，如果还有等待写入的记录，就提前保存。收到 `pagehide` 时也会执行保存。保存流程同时取消未执行的定时回调。若两个事件先后到达，第二个事件仍可再写一次当时的状态。[WHATWG 的页面可见性规范](https://html.spec.whatwg.org/multipage/interaction.html#page-visibility) · [MDN 的 pagehide 事件说明](https://developer.mozilla.org/en-US/docs/Web/API/Window/pagehide_event)

## 观测六种受控事件时序

2026-12-21 使用 V1.2.0 的保存、读取和选课逻辑，在隔离环境中运行脚本控制的时钟和内存存储。对应生成页面与公开 APK 内的页面逐字节一致。用 $u$、$v$ 表示 $P$、$Q$ 各自的进度，依次在 0、60、120 毫秒将 $u$ 调到 4、$v$ 调到 6、$u$ 再调到 6。90 毫秒就隐藏的那组只输入了前两笔。写入后以新实例重开模型，读取两个控点的恢复值。[V1.2.0 体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| 模拟操作 | 写入时刻（毫秒） | 重开后 $(u,v)$ |
| --- | ---: | ---: |
| 停留在页面 | 200 | $(6,6)$ |
| 130 毫秒收到事件，页面可见 | 200 | $(6,6)$ |
| 130 毫秒变为隐藏 | 130 | $(6,6)$ |
| 145 毫秒收到 `pagehide` | 145 | $(6,6)$ |
| 90 毫秒变为隐藏 | 90 | $(4,6)$ |
| 130 毫秒隐藏，145 毫秒收到 `pagehide` | 130、145 | $(6,6)$ |

![三条模拟时序。停留在页面时在 200 毫秒写入 (6,6)。130 毫秒隐藏时提前写入 (6,6)，90 毫秒隐藏时写入 (4,6)。后两种情况下，原定在 200 毫秒的写入均被取消。](images/44-offline-position-save-window.png)

两种恢复位置的面积都是 24。$(4,6)$ 让 $P$ 回到 $B=(8,0)$，$(6,6)$ 让 $P$ 回到 $BC$ 上的 $(8,4)$。把坐标与面积一起记录，就能核对重开后恢复的是哪组位置。

## 验证范围与计划

这六组观察值只用于对照模拟回调、写入时刻和重新读取的控点位置。后续可在真实 Android 设备上分别测试切到后台、重新进入以及系统终止进程的场景，记录宿主实际送达的事件和重开时的控点值。[离线记录怎样按模型找回](32-offline-favorites-after-reordering.md)
