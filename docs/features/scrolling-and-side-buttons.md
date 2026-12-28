---
description: Configure independent external mouse scroll reversal, silky smooth scrolling for 60Hz and 120Hz displays, driverless wheel-click and thumb side buttons, and 4-corner wheel volume/brightness controls.
---

# Scroll Reversal, Smooth Scroll & Side Buttons

Open **Mouse & Scroll → Buttons & Scroll** in Glide Settings to configure how your external USB or Bluetooth mouse scrolls, clicks, and controls volume or display brightness—without installing a 300 MB+ vendor suite.

![Glide for Mac Mouse and Scroll settings](../.gitbook/assets/glide-mouse-scroll.png)

---

## Independent External Mouse Scroll Reversal (Free Forever)

macOS links **Natural Scrolling** for both your MacBook trackpad and external mice to a single system checkbox. Flipping it for a mouse makes your trackpad feel backward.

Glide solves this cleanly by separating input sources at the event level:

- **External USB & Bluetooth Mice:** Flips discrete mouse wheel direction so rolling down moves the page down—just like Windows and Linux.
- **MacBook Trackpad & Apple Magic Mouse:** Detected via continuous scroll, `scrollPhase`, and `momentumPhase` flags and left **100% untouched** with Apple's native inertial physics.
- **Zero Side Effects:** Works across every app (unless you specifically disable Scroll Inversion for an app in Excluded Apps).

For a deeper technical walkthrough, see [How to Reverse External Mouse Scroll on Mac Without Reversing Trackpad](https://www.glidemac.com/en/guides/mac-reverse-mouse-scroll/?ref=gitbook).

---

## Silky Smooth Mouse Scrolling (Pro)

Standard notched mouse wheels jump in abrupt line-by-line steps that feel jittery on macOS.

- **Sub-Frame Inertia Interpolation:** Smooths each wheel notch into fluid motion on both **standard 60 Hz external monitors** and **120 Hz ProMotion displays**.
- **Adjustable Speed Multiplier:** Fine-tune scroll distance from `0.5×` to `2.5×` (`1.0×` default) in **Mouse & Scroll**.
- **Compare Before & After:** Test your wheel for bounce glitches and compare stepped vs. smooth scrolling live in our [Free Scroll Wheel Test](https://www.glidemac.com/en/tools/scroll-wheel-test/?ref=gitbook).

---

## Driverless Middle & Thumb Side Buttons (Pro)

Skip bloated manufacturer suites like Logi Options+, Razer Synapse, or G HUB for everyday navigation. Glide reads standard macOS mouse button events directly in native Swift.

### Button Mapping Reference

| Slot in Glide Settings | Physical Mouse Button | macOS / Browser Event |
| :--- | :--- | :--- |
| **Middle Button** | Press Scroll Wheel | Middle Click (`Button 2` in macOS) |
| **Back Side Button** | Rear Thumb Button | Back (`Button 3` in macOS / `Button 4` in browser testers) |
| **Forward Side Button** | Front Thumb Button | Forward (`Button 4` in macOS / `Button 5` in browser testers) |
| **Extra Side Button** | Gesture / Extra Thumb Key | Extra (`Button 5` in macOS, e.g. MX Master thumb rest) |

> **Not sure which button your mouse sends?** Click **Detect Key** inside **Mouse & Scroll → Buttons & Scroll** and press any button on your mouse—or check instantly in your browser with the [Free Mouse & Side-Button Tester](https://www.glidemac.com/en/tools/mouse-test/?ref=gitbook).

### One-Click Quick Presets

By default, every side button is set to **System Default** so Glide never hijacks clicks unexpectedly. Pick a 1-click preset to get started immediately:

- **Classic Office:** Middle = Window Switcher · Back Side = Back (`⌘ [`) · Forward Side = Forward (`⌘ ]`)
- **Logitech MX Preset:** Middle = Window Switcher · Back Side = Back (`⌘ [`) · Forward Side = Forward (`⌘ ]`) · Extra Thumb Key = Mission Control + **Hold to Draw** enabled
- **Hold Side Key to Glide:** Keeps normal single-click actions on your thumb buttons while allowing **hold-and-drag** on Back/Forward side buttons to draw mouse gestures

### Tap vs. Hold-to-Draw

Checking **Hold to Draw** on any middle or side button automatically separates clicking from drawing by cursor travel distance:

- **Quick click** executes that button's direct action (such as Back, Forward, Mission Control, Show Desktop, Window Switcher, or any custom shortcut).
- **Hold and move** draws a mouse gesture without ever interfering with your right-click button.

See [Fix Mouse Side Buttons on Mac Without Logi Options+](https://www.glidemac.com/en/guides/mac-mouse-side-buttons/?ref=gitbook) for model-specific tips.

---

## 4-Corner Screen Wheel Controls (Pro)

Move your pointer into any enabled screen corner and roll the scroll wheel to adjust system volume or **that specific display's brightness**—ideal for multi-monitor desks.

- **Off by Default:** All four corners start disabled (`None`) so you never accidentally change volume while scrolling near a window scrollbar.
- **One-Click Classic Preset:** Sets **Top-Right = Display Brightness** and **Bottom-Right = System Volume** (or assign any combination across Top-Left, Top-Right, Bottom-Left, and Bottom-Right).
- **Customizable Corner Zone:** Adjust corner hotzone size between `16 pt` and `64 pt` (`28 pt` default), optionally invert corner wheel direction, or optionally allow trackpad two-finger scrolling in corners.
- **External Monitor Brightness (DDC/CI):** Works natively with Apple built-in displays and Apple Studio Display, and communicates via hardware **DDC/CI** with compatible external displays. If an external monitor does not respond, verify **DDC/CI** is enabled in the monitor's physical on-screen menu (OSD).

---

## Custom External Pointer Speed (Pro)

In **Mouse & Scroll**, you can optionally scale global pointer movement speed (`0.25×` to `3.0×`, `1.0×` default) when tuning high-DPI external mice. At the default `1.0×` setting, routine mouse movement bypasses extra cursor scaling overhead completely to keep `1000 Hz` wireless mice ultra-responsive.
