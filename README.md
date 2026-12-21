<a id="中文"></a>

# 表格边框双击守护：让双击边框不再误跳（WPS 表格）

**中文** · [English](#english)

> 一个已验证可行的思路：只拦"双击选区边框跳到数据区边缘"，保留填充柄、拖拽、列宽自适应等原生功能。
> 当前仓库只有文档，不含代码。
> 非官方项目，与金山办公无关联。

## 问题

在 Windows 版 WPS 表格里录入时，鼠标移到当前选区边框上会变成黑色十字。此时双击边框，WPS 会执行"跳到数据区边缘"：

- 双击上 / 下边框：沿列跳到连续数据的首行或尾行；
- 双击左 / 右边框：沿行跳到连续数据的首列或尾列。

本想双击进入编辑，结果选区飞走、页面跟着滚动，已经输入的内容也丢了。

WPS 只给了一个"连坐"开关：取消勾选"启用填充柄和单元格拖放"后，跳转确实没了，但填充柄自动填充、拖动单元格、双击列标题自适应列宽也一起失效。

## 能做到什么

| 操作 | 结果 |
|---|---|
| 双击上 / 下 / 左 / 右四向边框 | 不跳转、不滚动，直接进入当前单元格编辑 |
| 已在编辑状态时，双击单元格四边外缘 | 不结束编辑、不丢失已输入内容，可继续输入 |
| 普通双击单元格内部 | 保持原生：进入编辑、选词、定位光标 |
| 双击填充柄（右下角小方块） | 保持原生：自动填充 |
| 拖动单元格或选区边框 | 保持原生：移动 / 复制 |
| 双击列标题边界 | 保持原生：自适应列宽 |
| 没有黑色十字的位置双击 | 不拦截，完全走原生逻辑 |

以下结果来自作者本机实测环境：四向边框拦截后不跳不滚、可键盘输入；大表超出屏幕时也不滚动；关闭表格重开后仍生效；不保证适用于所有版本或所有环境。

## 怎么做到的

WPS 表格处理鼠标时，内部会先做一次**命中测试**，判断鼠标落在哪个区域：单元格内部、填充柄、四向边框（黑色十字）、列标题边界等。"边框双击跳转"就发生在命中结果为**四向边框**的时候。

思路就三句话：

1. **读取 WPS 自己的命中测试结果**，而不是靠光标形状或屏幕坐标去猜；
2. **只认四向边框**。填充柄同样是黑色十字，但命中类型不同，所以能精确排除；单元格内部和其他区域一律放行；
3. **只拦这一种双击**：命中为四向边框时，把这次双击截下来，改为按 F2 进入当前单元格编辑；其余操作全部原样交给 WPS。

技术形态（高层）：读取软件自身的命中测试结果，只在"命中四向边框 + 双击"时在交互层把这次双击改为进入编辑（F2）。具体内部定位与返回类型随 WPS 版本变化，需在自己电脑上按实际版本适配，本仓库不包含这些内容。

### 为什么不用更简单的办法

| 做法 | 问题 |
|---|---|
| 全局鼠标脚本（如 AHK），双击后跳回原单元格 | 只能事后补救，屏幕会闪，滚动位置难还原；且分不清边框和单元格内部 |
| 把所有双击都改成进入编辑（F2） | 单元格内的选词和直接编辑被破坏 |
| 吞掉所有双击 | 填充柄双击自动填充会一起失效 |
| 关闭 WPS 自带开关 | 填充柄、拖拽、列宽自适应全部失效 |

### 原生跳转与拦截效果对照

| 选区 | 方向 | 原生双击结果 | 守护开启后 |
|---|---|---|---|
| F8（小表） | 上 / 下 / 左 / 右 | F3 / F15 / C8 / L8 | 均停留 F8 并进入编辑 |
| F20（大表） | 上 / 下 / 左 / 右 | F2 / F250 / B20 / T20（自动滚动） | 均停留 F20、不滚动并进入编辑 |

## 需要适配的情况

- **版本绑定**：命中测试的位置与返回值随 WPS 版本变化，升级后需重新确认；版本不匹配时应只观察、不拦截。
- **位数**：32 位与 64 位 `et.exe` 不同（实测 WPS 为 32 位）。
- **自绘光标**：WPS 光标是自绘的，不是系统 `IDC_SIZEALL`，不能用系统光标形状判断。
- **编辑态外缘**：进入编辑后，单元格四边外缘仍可能出现黑色十字，只测内缘会漏掉。
- **双击间隔**：系统双击时间可配置，判据需要覆盖这个时间窗。
- **线程**：交互拦截必须在界面线程内生效，跨线程会静默失败。

## 状态

概念已验证可行。本仓库只记录问题、原理、效果与适配边界，不提供代码、地址或实现步骤；适配由使用者在自己电脑上完成。本思路只涉及界面交互，不涉及授权、激活、完整性校验或 DRM。

## 许可

[MIT](LICENSE)

---

<a id="english"></a>

# Spreadsheet Border Double-Click Guard: Stop Border Double-Clicks from Jumping (WPS Spreadsheet)

[中文](#中文) · **English**

> A verified idea: block only the "double-click a selection border to jump to the edge of the data range" behavior, while keeping the fill handle, drag-and-drop, column auto-fit, and other native features.
> This repository contains documentation only, no code.
> Unofficial project; not affiliated with Kingsoft Office.

## The problem

When entering data in Windows WPS Spreadsheet, moving the mouse over the border of the current selection turns the pointer into a black cross. Double-clicking the border then triggers "jump to the edge of the data range":

- Double-click the top / bottom border: jump along the column to the first or last row of contiguous data;
- Double-click the left / right border: jump along the row to the first or last column of contiguous data.

You meant to double-click to edit, but the selection flies away, the view scrolls with it, and anything you had typed is lost.

WPS only offers an all-or-nothing switch: unchecking "Enable fill handle and cell drag-and-drop" stops the jump, but also disables fill-handle auto-fill, cell dragging, and double-click column auto-fit.

## What it can do

| Action | Result |
|---|---|
| Double-click the top / bottom / left / right border | No jump, no scroll; enters edit mode in the current cell |
| Already editing, then double-click just outside the four edges | Editing continues, typed content is kept, you can keep typing |
| Normal double-click inside a cell | Native behavior preserved: edit, word selection, caret positioning |
| Double-click the fill handle (small square at bottom-right) | Native behavior preserved: auto-fill |
| Drag a cell or the selection border | Native behavior preserved: move / copy |
| Double-click a column header boundary | Native behavior preserved: auto-fit column width |
| Double-click where there is no black cross | Not intercepted; native logic runs |

The following results come from the author's local test environment: after interception, four-direction border double-clicks neither jump nor scroll and keyboard input works; large sheets extending beyond the screen do not scroll; the guard still works after closing and reopening the spreadsheet. No guarantee is made for other versions or environments.

## How it works

When handling the mouse, WPS Spreadsheet first performs a **hit test** internally to determine which region the pointer is in: inside a cell, the fill handle, one of the four borders (the black cross), a column header boundary, and so on. The border double-click jump happens exactly when the hit-test result is a **four-direction border**.

The idea in three sentences:

1. **Read WPS's own hit-test result**, instead of guessing from the cursor shape or screen coordinates;
2. **Recognize only the four borders.** The fill handle is also a black cross, but it has a different hit type, so it can be excluded precisely; cell interiors and other regions are always let through;
3. **Intercept only this one kind of double-click**: when the hit test says border, swallow that double-click and instead enter edit mode (F2) in the current cell; everything else is passed to WPS untouched.

Technical form (high level): read the software's own hit-test result, and only when "four-direction border hit + double-click" occurs, turn that double-click into entering edit mode (F2) at the interaction layer. Specific internal locations and return types vary across WPS versions and must be adapted locally for your installed version; this repository does not include them.

### Why not simpler approaches

| Approach | Problem |
|---|---|
| Global mouse script (e.g. AHK) that jumps the selection back after a double-click | Only a post-hoc workaround: the screen flickers, scroll position is hard to restore, and it cannot tell borders from cell interiors |
| Turn every double-click into edit mode (F2) | Breaks word selection and direct editing inside cells |
| Swallow all double-clicks | Fill-handle double-click auto-fill breaks as well |
| Uncheck WPS's built-in option | Fill handle, dragging, and column auto-fit all stop working |

### Native jump vs. guarded behavior

| Selection | Direction | Native double-click result | With guard enabled |
|---|---|---|---|
| F8 (small sheet) | Up / Down / Left / Right | F3 / F15 / C8 / L8 | Stays at F8 and enters edit mode |
| F20 (large sheet) | Up / Down / Left / Right | F2 / F250 / B20 / T20 (auto-scrolls) | Stays at F20, no scroll, enters edit mode |

## What needs adaptation

- **Version-bound**: hit-test location and return values vary across WPS versions and must be re-confirmed after upgrades; on version mismatch, observe only and do not intercept.
- **Bitness**: 32-bit and 64-bit `et.exe` differ (the tested WPS is 32-bit).
- **Custom-drawn cursor**: WPS draws its own cursor; it is not the system `IDC_SIZEALL`, so the system cursor shape cannot be used as a criterion.
- **Edit-mode outer edge**: after entering edit mode, the black cross can still appear just outside the four edges of the cell; testing only the inner edge misses this.
- **Double-click interval**: the system double-click time is configurable; the criterion must cover that time window.
- **Threading**: interaction interception must be installed on the UI thread; cross-thread installation fails silently.

## Status

The concept has been verified. This repository documents the problem, the principle, the observed behavior, and adaptation boundaries only. It provides no code, addresses, or implementation steps; adaptation is left to users on their own machines. This idea concerns UI interaction only and does not involve licensing, activation, integrity checks, or DRM.

## License

[MIT](LICENSE)
