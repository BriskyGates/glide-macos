---
description: Master Glide's 21-layout window snapping (edge drag, strokes, and Magnet/Rectangle hotkeys), zero-Screen-Recording Option+Tab window switcher, and Option-Drag anywhere move and resize.
---

# Window Snapping & Option+Tab Switcher

Glide includes a complete window manager and per-window switcher built directly into the native Swift core—so you can replace standalone utilities like Rectangle, Magnet, and AltTab without extra memory usage or Screen Recording permission prompts.

![Glide for Mac Window Snapping and Shortcuts settings](../.gitbook/assets/glide-windows.png)

---

## 21-Layout Window Snapping (Free Forever)

Glide supports **21 precision layouts** across single and multi-monitor setups, with configurable **window snap gaps (`0–32 pt`)**:

- **Full & Center:** Maximize, Center (`70% × 80%`)
- **Halves (4):** Left Half, Right Half, Top Half, Bottom Half
- **Quarters (4):** Top-Left, Top-Right, Bottom-Left, Bottom-Right
- **Thirds & Two-Thirds (5):** Left Third, Center Third, Right Third, Left Two-Thirds, Right Two-Thirds
- **Sixths (6):** Top-Left, Top-Center, Top-Right, Bottom-Left, Bottom-Center, Bottom-Right

### Three Ways to Snap Any Window

1. **Drag to Screen Edges or Corners:** Drag a window titlebar to any screen edge or corner to snap into halves, quarters, or maximize—multi-monitor aware even across display borders.
2. **Draw a Right-Click Gesture:** Hold right-click and draw `↑` (Maximize), `↑←` (Left Half), `↑→` (Right Half), `←↑` / `→↑` / `←↓` (Quarters), or `←↓→` (Center).
3. **Classic Keyboard Shortcuts:** Choose **`Classic (⌃⌥↩)`** (Magnet preset) or **`F-Key Max (⌃⌥F)`** (Rectangle preset) in **Windows → Window Snapping**.

### Built-In Window Snap Keyboard Shortcuts

| Action | `Classic (⌃⌥↩)` (Magnet Preset) | `F-Key Max (⌃⌥F)` (Rectangle Preset) |
| :--- | :--- | :--- |
| **Maximize** | `⌃ ⌥ ↩` | `⌃ ⌥ ↩` or `⌃ ⌥ F` |
| **Left / Right Half** | `⌃ ⌥ ←` / `⌃ ⌥ →` | `⌃ ⌥ ←` / `⌃ ⌥ →` |
| **Top / Bottom Half** | `⌃ ⌥ ↑` / `⌃ ⌥ ↓` | `⌃ ⌥ ↑` / `⌃ ⌥ ↓` |
| **Top-Left / Top-Right Quarter** | `⌃ ⌥ U` / `⌃ ⌥ I` | `⌃ ⌥ U` / `⌃ ⌥ I` |
| **Bottom-Left / Bottom-Right Quarter** | `⌃ ⌥ J` / `⌃ ⌥ K` | `⌃ ⌥ J` / `⌃ ⌥ K` |
| **Left / Center / Right Third** | `⌃ ⌥ D` / `⌃ ⌥ F` / `⌃ ⌥ G` | `⌃ ⌥ D` / *(gesture/drag)* / `⌃ ⌥ G` |
| **Left / Right Two-Thirds** | `⌃ ⌥ E` / `⌃ ⌥ T` | `⌃ ⌥ E` / `⌃ ⌥ T` |
| **Center Window** | `⌃ ⌥ C` | `⌃ ⌥ C` |
| **Minimize / Restore** | `⌃ ⌥ ⌫` / `⌃ ⌥ R` | `⌃ ⌥ ⌫` / `⌃ ⌥ R` |
| **Move to Previous / Next Display** | `⌃ ⌥ ⌘ ←` / `⌃ ⌥ ⌘ →` | `⌃ ⌥ ⌘ ←` / `⌃ ⌥ ⌘ →` |
| **Toggle macOS Full Screen** | `⌃ ⌥ ⌘ ↩` | `⌃ ⌥ ⌘ ↩` |

### IDE Auto-Yield (Zero Editor Shortcut Conflicts)

Enabled by default in **Windows → Window Snapping**: when you are working inside **VS Code, Cursor, Xcode, JetBrains IDEs, Android Studio, Windsurf, Trae, Zed, Emacs, Vim, Sublime Text, Nova, or Typora**, Glide automatically yields single-letter `⌃⌥ + Letter` snap keys so refactoring shortcuts stay intact, while keeping `⌃⌥ + Arrows / Return / Delete` and `⌃⌥⌘ + Arrows / Return` active everywhere. You can also switch globally to **Arrows & Return Only** scope if preferred.

---

## Zero-Screen-Recording `Option + Tab` Window Switcher (Free Forever)

macOS's built-in `⌘ + Tab` only switches between applications, hiding individual windows of the same app. Open **Windows → Window Switcher** to enable Glide's per-window switcher:

- **Zero Screen Recording Permission Required:** Displays crisp native app icons, window titles, and keyboard filter search using standard Accessibility APIs—so macOS will never nag you with monthly Screen Recording authorization dialogs.
- **Multiple Launch Triggers:** Open with `Option + Tab`, right-click stroke `↓`, or a mapped Middle/Side mouse button.
- **Safe Minimized Window Handling (`v1.1.67`):** Directly restore or safely close explicitly selected minimized windows from the switcher. If an app prevents closing a window while minimized, Glide asks you to restore it first rather than accidentally closing another window of the same app.

---

## Option-Drag Anywhere Move & Nearest-Edge Resize (Pro)

Stop aiming at tiny titlebars and 1-pixel window borders. Enable in **Windows → Window Snapping**:

- **Drag Anywhere to Move:** Hold `Option` (`⌥`) and left-drag anywhere inside a window to move it—or drag straight to a screen edge to snap.
- **Nearest-Edge / Corner Resize:** Hold `Option` (`⌥`) and right-drag (or `Option + Shift + Left-Drag`) anywhere inside a window to smoothly resize from the nearest edge or corner.
- **Double-Click to Maximize / Restore:** Hold `Option` (`⌥`) and double-click inside a window to toggle maximize and restore.
- **Press `Esc` to Cancel:** Hit `Esc` mid-drag or mid-resize at any time to immediately snap the window back to its original size and position.
- **Customizable Trigger Key:** Choose `⌥ Option` *(recommended)*, `⌘ Command`, `⌃⌘`, `⌃⌥`, `⌥⌘`, or `fn` to avoid any overlap with Finder `⌥`-drag file copying or editor column selection. (Off by default until you turn it on.)

Related guide: [Mac Window Snapping (21 Layouts) & Option+Tab Per-Window Switcher Guide](https://www.glidemac.com/en/guides/mac-window-snapping-and-alt-tab/?ref=gitbook).
