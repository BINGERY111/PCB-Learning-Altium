# 01 · 单层模式（Single Layer Mode）：顶层/底层叠在一起太刺眼怎么办

> 日期：2026-12-26
> 软件：Altium Designer（PCB 编辑器）
> 一句话：按 `L` 打开 View Configuration，开启 Single Layer Mode；或直接 `Shift + S` 切换。只看当前布线那一面，对侧退到背景。

## 现象

顶层（红色走线/焊盘）和底层（蓝色走线/焊盘）叠在一起时，视觉冲突很强，尤其是器件、过孔和丝印密集的区域——根本分不清哪条线在哪一层。

全层视图长这样（红蓝黄全挤在一起）：

![全层视图：顶层红色与底层蓝色叠加](images/01-full-layers.png)

## 方法一：单层显示模式（Single Layer Mode）

最快、最不伤眼睛的办法。

1. 在 PCB 编辑器里按 **`Shift + S`**，或按 **`L`** 打开 **View Configuration** 面板 → **View Options** 页签 → **Single Layer Mode** 切到 **On**；
2. 画面只剩当前层（Top Layer 或 Bottom Layer）的走线与焊盘；
3. 再按一次 `Shift + S`（或切回 Off）恢复全层。

![View Configuration 面板：Single Layer Mode 开关（Shift + S）](images/03-view-configuration.png)

开启后只看顶层的效果——对侧蓝线消失，飞线和焊盘一下就清楚了：

![单层模式：只显示顶层](images/02-single-layer.png)

**验证：** 画面中只剩当前层的走线与焊盘，对侧杂乱的蓝/红线条消失。

## 方法二：非活动层变暗（Dimming / Draft）

想保留空间参考、又不想被对侧抢眼时用。

1. 按 `L` 打开 View Configuration → View Options；
2. 在 **Object Visibility** 里给对象开 **Draft**，或调高非当前层对象的 **Transparency**（透明度），把当前不布线那一侧“退到背景”；
3. 当前层保持高对比，过孔位置依然能辨认。

**验证：** 切回全层视图时，非工作层变成暗色底图，过孔能认但不刺眼。

## 我的用法

- 布线时：单层模式开着，只盯当前层；
- 检查过孔/换层位置时：切回全层，或用变暗保留参考；
- 切换就一个 `Shift + S`，不用去图层栏里逐个点眼睛图标。

## 素材

方法总结截图：

![方法总结](images/04-method-summary.png)
