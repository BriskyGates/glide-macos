---
description: Complete guide to Glide's right-click and trackpad stroke gestures, default global gesture cheat sheet, per-app profiles, 0.2s hold compass, and built-in Practice Studio.
---

# Mouse & Trackpad Gestures

Glide lets you hold a mouse button (right-click by default) and draw a short directional stroke to navigate, manage windows, trigger shortcuts, or run scripts—without slowing down ordinary clicking.

![Glide for Mac Gesture Rules library](../.gitbook/assets/glide-gestures.png)

## Normal Right-Clicks Stay 100% Untouched

- **Quick click and release** always opens your normal macOS context menu immediately.
- **Anti-shake protection** ignores microscopic hand movement under your minimum stroke threshold (`25 pt` by default), preventing accidental gestures during everyday clicks.
- **Optional 0.26 s Hold-Still Menu:** If you prefer holding right-click slightly longer while deciding where to click, enable **Hold right-click still to open menu immediately** in **Mouse & Scroll → Trigger & Trail** so staying stationary for `0.26 s` pops open the native menu before you even release.

---

## Default Global Gesture Cheat Sheet

Out of the box, Glide ships with an intuitive set of global strokes built around a deliberate safety principle: **longer strokes perform heavier actions** (for example, `→↓` closes a single tab, `↓←` closes all windows of the app, and `↓←↓` quits the app—so a shortened stroke always degrades safely).

### Browsing & Navigation

| Stroke | Pattern | Default Action | Shortcut / Behavior |
| :--- | :--- | :--- | :--- |
| `←` | `L` | **Back** | `⌘ [` |
| `→` | `R` | **Forward** | `⌘ ]` |
| `→ ↓` | `RD` | **Close Current Tab / Window** | `⌘ W` |
| `↑ ↓` | `UD` | **Refresh / Reload** | `⌘ R` |

### Window Layout & Snapping

| Stroke | Pattern | Default Action |
| :--- | :--- | :--- |
| `↑` | `U` | **Maximize Window** |
| `↑ ←` | `UL` | **Snap Left Half** |
| `↑ →` | `UR` | **Snap Right Half** |
| `← ↑` | `LU` | **Snap Top-Left Quarter (1/4)** |
| `→ ↑` | `RU` | **Snap Top-Right Quarter (1/4)** |
| `← ↓` | `LD` | **Snap Bottom-Left Quarter (1/4)** |
| `← ↓ →` | `LDR` | **Center Window** |
| `↖` | `↖` | **Minimize Window** |

### Window, App & Desktop Switching

| Stroke | Pattern | Default Action |
| :--- | :--- | :--- |
| `↓` | `D` | **Open Window Switcher** (`Option + Tab` HUD) |
| `→ ←` | `RL` | **Switch to Previous Window (Same App)** |
| `← →` | `LR` | **Switch to Previous App** |
| `← → ←` | `LRL` | **Switch Desktop Space Left** |
| `→ ← →` | `RLR` | **Switch Desktop Space Right** |
| `↓ →` | `DR` | **Show Desktop** |

### System & App Lifecycle

| Stroke | Pattern | Default Action |
| :--- | :--- | :--- |
| `↓ ←` | `DL` | **Close All Windows of Active App** |
| `↓ ← ↑` | `DLU` | **Lock Screen** |
| `↓ ← ↓` | `DLD` | **Quit Active App** |

> **Tip:** Every default gesture can be edited, disabled, or replaced in **Gestures → Rules**. Deleted defaults stay permanently suppressed and will not reappear after updates.

---

## Learning Strokes Safely: 0.2 s Compass & Practice Studio

### 0.2 s Hold Compass

Hold your trigger button and begin moving slowly—after `0.2 s`, a lightweight circular compass appears showing the exact action bound to each direction in the current app so you never have to memorize patterns blindly.

### Built-In Practice Studio

Open **Gestures → Practice** (or use the quick **Gesture practice area** on **Home**) to test any stroke without triggering real actions on open windows:

- Displays the recognized stroke path, direction pattern, stroke length, and exact matched rule live.
- Includes **Watch Demo**, **Clear Canvas**, and one-click **Edit** / **Locate Rule** buttons to jump directly to the matching entry.

![Glide for Mac Gesture Practice Studio](../.gitbook/assets/glide-practice.png)

---

## Per-App Profiles & Starter Templates

In **Gestures → Rules**, the app selector at the top lets you tailor gestures per application (Pro feature; included in your 14 active-day trial):

- **Included Starter Profiles:** Finder, Safari, Google Chrome, Arc, QSpace Pro, Visual Studio Code, Cursor, Xcode, and Antigravity IDE.
  - *Example:* In **Finder**, `←` steps up to the parent folder (`⌘ ↑`), `→` opens the selected folder (`⌘ ↓`), and `↑↓` toggles hidden files (`⌘ ⇧ .`).
  - *Example:* In **VS Code / Cursor / Xcode**, `←` / `→` jump cursor navigation history back and forward, `↓→` opens Quick File Search, and `↑↓` saves (`⌘ S`).
- **One-Click Optional Templates:** Click **Show Packs** or import curated app packs for **Figma, Notion, Obsidian, Firefox, Edge, Brave, Vivaldi, WeChat, and WPS Office**.
- **Custom Action Types:** Bind any stroke to Window Snapping (`21` layouts), Keyboard Shortcuts, System Controls, or custom Shell / AppleScript commands.

---

## Trigger Button & MacBook Trackpad Tips

Open **Mouse & Scroll → Trigger & Trail** to choose your preferred trigger:

- **External Mouse:** Right Mouse Button *(default)*, Middle Mouse Button, Back Side Button, Forward Side Button, or Left Mouse + `Option` / `Command` / `Control`.
- **MacBook Trackpad:**
  1. **Two-Finger Press & Slide:** With macOS Secondary Click enabled, press two fingers down and glide across the trackpad just like right-clicking a mouse.
  2. **Corner Click & Drag:** If you use bottom-right corner secondary click, press the corner and slide with one finger.
  3. **Modifier + Single Finger:** Set the trigger to `Left Mouse + Option` (or `Control`) for effortless single-finger strokes on a trackpad.
  4. **Optional Multi-Finger Gestures:** Off by default so native macOS Mission Control and App Exposé gestures stay untouched; opt in only if you want dedicated multi-finger triggers.
