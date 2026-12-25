# 三道小问答对两道，练习何时进入「已通过自测」

几何有迹 · 2026-12-25

「串并联 · 电流、电压和等效电阻」的自测有三道数值小问。先答对两道，页面会提示「答对 2 / 3 问」。补齐第三问和重新提交全对答案时，「待自测」与「已通过自测」的目录计数分别会怎样变？[体验版模型目录](../CATALOG.md)

English summary — Follow one three-part exercise from partial answers to its first recorded pass, and check the catalog after repeat submissions and reopening.

## 推导通过记录怎样随提交更新

提交表单时，应用逐问给出反馈，并用 `aria-invalid` 标记需要复查的输入。程序汇总这次答对的问数，等全部小问同时正确时才记录一次通过。在本机存储中，通过记录用练习标题定位，同一道练习只有一条通过记录。[WHATWG 表单提交规范](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#form-submission-algorithm) · [W3C 的无效输入标记规范](https://www.w3.org/TR/wai-aria-1.2/#aria-invalid)

「已通过自测」按保存的通过记录生成。「待自测」列出尚未通过的练习。重做后，表单反馈随新答案更新，目录的勾号表示这道练习曾经全部答对。重新打开时，页面从本地记录恢复这项通过状态。[WHATWG 的本地存储规范](https://html.spec.whatwg.org/multipage/webstorage.html#dom-localstorage)

## 观测从空白提交到重开后的目录

2026-12-25，用与 V1.2.0 公开 APK 内课程页面一致的构建输入，在模拟表单和内存存储上运行实际的提交、保存和目录逻辑。初始目录有 32 项待自测。对同一练习做了五次提交，再用保存的记录启动新实例。[V1.2.0 体验版](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| 操作 | 本次答对 | 待自测条数 | 已通过条数 |
| --- | ---: | ---: | ---: |
| 三道小问都留空 | 0 / 3 | 32 | 0 |
| 答对前两道，第三道留空 | 2 / 3 | 32 | 0 |
| 补齐第三道并答对 | 3 / 3 | 31 | 1 |
| 再次提交全对答案 | 3 / 3 | 31 | 1 |
| 重做时改错其中一道 | 2 / 3 | 31 | 1 |
| 读取保存的记录并重开 | — | 31 | 1 |

答对两道时，第三栏提示「请先填写」，页面出现「打开图形验证」按钮。五次提交中，首次全部答对触发了一次通过记录写入。重开后，在「已通过自测」里可以找到带勾号的这道练习。

## 验证范围与计划

这组检查覆盖一次三问自测的模拟输入、字段反馈、首次写入通过状态和重开后读取目录。后续可在手机上用空白测试记录复核键盘提交、打开图形和返回目录的操作顺序。[同一模型的并联分流例题](47-parallel-same-total-current.md)
