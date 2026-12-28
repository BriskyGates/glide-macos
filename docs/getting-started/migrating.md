---
description: Step-by-step migration checklists for switching cleanly to Glide from WGestures, xGestures, MOS, Scroll Reverser, Rectangle, Magnet, AltTab, Logi Options+, and Razer Synapse.
---

# Migrating from Other Mac Utilities

Running two apps that hook the same macOS mouse scroll or shortcut events at the same time can cause double-reversed wheels, missed right-clicks, or duplicate hotkeys. Glide includes a built-in conflict detector, and the checklists below help you move over cleanly in 1–2 minutes.

---

## Migrating from WGestures or xGestures

You do not need to recreate your gesture library from scratch:

1. Export your existing rules from WGestures or xGestures (or locate an existing `.glideconfig` backup).
2. Open **Glide → Gestures → Rules**, click the **`…` (More)** menu next to **+ New Gesture**, and choose **Import**.
3. Select your WGestures, xGestures, or `.glideconfig` file and confirm the imported rules.
4. Quit the old gesture utility and disable its **Launch at Login** item in **System Settings → General → Login Items** so only one app processes right-click strokes.

See the full side-by-side comparison at [Glide vs. WGestures & BetterTouchTool](https://www.glidemac.com/en/vs/wgestures-bettertouchtool/?ref=gitbook).

---

## Migrating from MOS, Scroll Reverser, LinearMouse, or Mac Mouse Fix

If another scroll utility is still running with **Reverse Scroll** enabled while Glide's **Independent Mouse Scroll Reversal** is also on, the two reversals cancel each other out (or stack smooth-scroll curves).

1. Before or right after enabling scrolling in **Glide → Mouse & Scroll**, disable scroll reversal and smooth scrolling in MOS, Scroll Reverser, LinearMouse, or Mac Mouse Fix—or quit the old app cleanly.
2. Verify your scroll feel right away in Glide, or compare stepped vs. smooth wheel behavior in the browser with the [Scroll Wheel Jump Detector & Smoothness Comparator](https://www.glidemac.com/en/tools/scroll-wheel-test/?ref=gitbook).
3. If you prefer to keep LinearMouse or MOS strictly for scrolling while using Glide only for gestures and snapping, simply toggle off Glide's scroll options in **Mouse & Scroll**—Glide works happily alongside them when each tool owns a distinct job.

Related comparisons: [Glide vs. MOS + Rectangle + AltTab](https://www.glidemac.com/en/vs/mos-rectangle-alttab/?ref=gitbook) · [Glide vs. Mac Mouse Fix](https://www.glidemac.com/en/vs/mac-mouse-fix/?ref=gitbook) · [Glide vs. LinearMouse](https://www.glidemac.com/en/vs/linearmouse/?ref=gitbook) · [Glide vs. BetterMouse](https://www.glidemac.com/en/vs/bettermouse/?ref=gitbook).

---

## Migrating from Rectangle, Magnet, or AltTab

### Window Snapping (Rectangle & Magnet)

Glide includes **21 snap layouts** (halves, quarters, thirds, two-thirds, sixths, maximize, center) plus both major keyboard shortcut presets:

1. Open **Glide → Windows → Window Snapping**.
2. Pick your familiar shortcut layout:
   - **`Classic (⌃⌥↩)`** — Magnet-compatible (`⌃⌥↩` Maximize, `⌃⌥←/→/↑/↓` Halves, `⌃⌥U/I/J/K` Quarters, `⌃⌥D/F/G` Thirds).
   - **`F-Key Max (⌃⌥F)`** — Rectangle-compatible (`⌃⌥F` Maximize, `⌃⌥←/→/↑/↓` Halves, `⌃⌥U/I/J/K` Quarters, `⌃⌥D/E/T/G` Thirds).
3. Quit Rectangle or Magnet (and remove from Login Items) so `Control + Option` shortcuts are not triggered twice.

> **Developer Tip:** Glide automatically detects IDEs and code editors (VS Code, Cursor, Xcode, JetBrains, Emacs, Vim, Zed, Windsurf) and yields single-letter snap hotkeys while keeping `⌃⌥ + Arrows/Return` active.

### Per-Window Switching (AltTab)

- Open **Glide → Windows → Window Switcher** and enable the `Option + Tab` switcher.
- Unlike many standalone switchers, Glide displays crisp app icons and window titles **without requiring macOS Screen Recording permission**—eliminating recurring monthly macOS privacy prompts.
- Quit standalone AltTab if both apps are bound to `Option + Tab`.

---

## Replacing Logi Options+, Razer Synapse, or Logitech G HUB

Heavy vendor suites commonly consume `250–400 MB+` of RAM and run background agents that can stall after macOS sleep.

- **Keep onboard hardware profiles first:** Before uninstalling Logi Options+, Razer Synapse, or G HUB, save your preferred DPI stages and polling rate (`500 Hz` / `1000 Hz`) into your mouse's **onboard memory** (if your model supports onboard profiles).
- **Let Glide handle daily macOS behavior:** Uninstall or quit the vendor background suite and let Glide (`25–50 MB` RAM) handle independent scroll direction, smooth scrolling, and middle/thumb side buttons (`Back`, `Forward`, `Window Switcher`, `Mission Control`, or `Hold to Draw`).
- **Need firmware updates or RGB tuning later?** Only open the manufacturer's tool when you genuinely need a firmware update or onboard hardware change.

> **Verify Before Uninstalling:** Open the [Free Online Mouse & Side-Button Tester](https://www.glidemac.com/en/tools/mouse-test/?ref=gitbook) in your browser and press your thumb buttons. If Buttons 4 and 5 light up cleanly, macOS already receives standard HID events—meaning Glide can map them driverlessly right away.

Deep-dive hardware guides:
- [Logi Options+ Lightweight Native Alternative for MX Master](https://www.glidemac.com/en/guides/logi-options-plus-alternative/?ref=gitbook)
- [Run Razer, GPW & PAW3395 Gaming Mice at 1000 Hz on Mac Without Synapse](https://www.glidemac.com/en/guides/gaming-mouse-on-mac-no-synapse/?ref=gitbook)
- [Mac mini M4 External Mouse & Keyboard Setup Guide](https://www.glidemac.com/en/guides/mac-mini-m4-mouse-keyboard-setup/?ref=gitbook)
