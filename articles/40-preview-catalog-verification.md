# 公开体验版的 32 项模型怎样逐条验收

几何有迹 · 2026-12-19

一份目录和一个安装包都显示 32 项时，还可以逐个核对模型标题。假如其中一项换成另一项，总数仍是 32，名单里会出现一个缺项和一个多项。几何有迹用 V1.2.0 的公开目录与 APK 做了这项对照。[体验版模型目录](../CATALOG.md) · [V1.2.0 公开发布](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

English summary — Compare the public catalog with the preview build's registered model names and check a same-size list with one substituted entry.

## 推导目录比对的判定条件

构建体验版时，先按体验名单选择需要登记的模型和题目，再生成页面。核对时先检查两份清单各自有无重复标题。设 $C$ 是公开目录的标题集合，$R$ 是页面登记的标题集合。$C\setminus R$ 是缺项，$R\setminus C$ 是多项。两边都没有重复，两个差集也都为空，清单才能逐项对应。再检查每个登记模型是否关联了自测和适用边界。[V1.2.0 的内容与构建说明](../docs/refactor.md)

为把结果对应到读者下载的成品，还要核对 APK 的文件摘要，并确认用核查输入重新生成的页面与包内解压出来的页面一致。最后可读取已经打包的脚本，把排除名单中的标题与脚本的完整字符串值逐条对照。这一步检查的是标题字符串。[GitHub Releases 的发布附件](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) · [ESTree 的字符串字面量节点](https://github.com/estree/estree/blob/master/es5.md#literal)

## 观测 V1.2.0 的目录与登记结果

2026-12-19 对照了 V1.2.0 对应的公开目录、构建登记清单和 APK。重新生成的页面与公开 APK 解压后的页面逐字节一致。下面是两份清单和脚本检查的实际统计。[V1.2.0 下载和校验值](https://github.com/zhetao068-lgtm/jihe-youji/releases/tag/v1.2.0)

| 检查项 | 结果 |
| --- | --- |
| 公开目录和体验版实际登记 | 各 32 项，缺项 0，多项 0 |
| 登记内容的科目分布 | 数学 22 项，物理 10 项 |
| 同时登记自测和适用边界 | 32 项 |
| 完整内容清单中排除的标题 | 163 项 |
| 在已打包脚本里匹配到的排除标题完整字符串 | 0 项 |

另用一份模拟目录替换其中一项，条目总数仍为 32。对照程序报告缺项 1、多项 1，可以指出哪些名称需要复查。

## 验证范围与计划

以上统计覆盖 V1.2.0 公开 APK 对应的模型登记、题目和边界是否齐全，以及排除标题的完整字符串检查。发布后可按公开目录搜索一个条目，再打开图形和自测，核对目录入口。后续可在真实设备上抽查整个「目录 → 图形 → 自测」流程，并记录对应的版本号。[拐弯动点的公开模型例子](39-zero-area-before-the-turn.md)
