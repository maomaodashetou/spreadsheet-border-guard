# Spreadsheet Border Double-Click Guard: Stop Border Double-Clicks from Jumping (WPS Spreadsheet)

[简体中文](README.md) | English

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

All behaviors above have been verified by hands-on testing: after interception, four-direction border double-clicks neither jump nor scroll and keyboard input works; large sheets extending beyond the screen do not scroll; the guard still works after closing and reopening the spreadsheet.

## How it works

When handling the mouse, WPS Spreadsheet first performs a **hit test** internally to determine which region the pointer is in: inside a cell, the fill handle, one of the four borders (the black cross), a column header boundary, and so on. The border double-click jump happens exactly when the hit-test result is a **four-direction border**.

The idea in three sentences:

1. **Read WPS's own hit-test result**, instead of guessing from the cursor shape or screen coordinates;
2. **Recognize only the four borders.** The fill handle is also a black cross, but it has a different hit type, so it can be excluded precisely; cell interiors and other regions are always let through;
3. **Intercept only this one kind of double-click**: when the hit test says border, swallow that double-click and instead enter edit mode (F2) in the current cell; everything else is passed to WPS untouched.

Technical form (high level): read the software's own hit-test result, and only when "four-direction border hit + double-click" occurs, turn that double-click into entering edit mode (F2) at the interaction layer. Specific function addresses, offsets, and hit enum values vary across WPS versions and must be adapted locally for your installed version; this repository does not include them.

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

The concept has been verified. This repository documents the problem, the principle, the observed behavior, and adaptation boundaries only. It provides no code, addresses, or implementation steps; adaptation is left to users on their own machines.

## License

[MIT](LICENSE)
