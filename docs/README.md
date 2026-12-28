---
description: Official user guide for Glide for Mac — separate external mouse scroll reversal, right-click mouse gestures, 21-layout window snapping, Option+Tab window switching, and driverless thumb side buttons in one lightweight native Swift app.
---

# Overview & Quick Start

**Glide for Mac** is a lightweight, Apple-notarized native Swift utility (`25–50 MB` RAM, `< 0.1%` idle CPU) built for macOS external mouse and trackpad users on **macOS 13 Ventura through macOS 27**.

Instead of stacking four separate menu-bar helpers plus a 300 MB+ vendor mouse driver, Glide brings four everyday workflows into a single quiet process:

- **Independent Mouse Wheel Reversal & Smooth Scroll** — Flip your external USB or Bluetooth mouse wheel direction without reversing your MacBook Trackpad or Magic Mouse (free forever), plus silky sub-frame smooth scrolling in Pro.
- **Right-Click & Trackpad Gestures** — Hold right-click and draw a quick stroke to go Back, close a tab, maximize a window, or open the window switcher. Normal quick right-clicks stay untouched.
- **21-Layout Window Snapping & `Option + Tab` Switcher** — Snap windows by dragging to screen edges, drawing strokes, or pressing classic `Control + Option` shortcuts, and switch between individual windows without granting macOS Screen Recording permission.
- **Driverless Wheel-Click & Thumb Side Buttons** — Map your middle click and rear/front thumb buttons to Back, Forward, Mission Control, or hold-to-draw gestures without installing bloated vendor suites.

![Glide for Mac Home Overview and 3-Second Safe Practice Pad](.gitbook/assets/glide-home.png)

## Quick Links

| Resource | Link |
| :--- | :--- |
| **Official Website & Latest Download** | [glidemac.com/en](https://www.glidemac.com/en/?ref=gitbook) |
| **Free Browser Mouse & Side-Button Tester** | [glidemac.com/en/tools/mouse-test](https://www.glidemac.com/en/tools/mouse-test/?ref=gitbook) |
| **Full Changelog & Release Notes** | [glidemac.com/en/changelog](https://www.glidemac.com/en/changelog/?ref=gitbook) |
| **GitHub Releases & Issue Tracker** | [github.com/BriskyGates/glide-macos](https://github.com/BriskyGates/glide-macos) |
| **Support Email** | [support@mail.glidemac.com](mailto:support@mail.glidemac.com) |

---

## Installation

Glide is signed with an Apple Developer ID certificate, notarized by Apple, and stapled for offline verification—no macOS Gatekeeper workarounds are required.

### Option 1: Direct Download (Apple-Notarized DMG)

Download the latest release (`v1.1.67`) from [glidemac.com/en](https://www.glidemac.com/en/?ref=gitbook):

- **Mac with M-Series Chip (`M1` / `M2` / `M3` / `M4` · Apple Silicon) — `6.8 MB`**: [Glide_v1.1.67_arm64.dmg](https://www.glidemac.com/downloads/Glide_v1.1.67_arm64.dmg)
- **All-Macs Build (Intel & Apple Silicon Universal) — `13.9 MB`**: [Glide_v1.1.67_universal.dmg](https://www.glidemac.com/downloads/Glide_v1.1.67_universal.dmg)

> **Not sure which Mac you have?** Click the Apple menu (``) → **About This Mac**. If the Chip line says Apple M1–M4, use the `6.8 MB` M-Series build. On an Intel Mac (or if unsure), use the All-Macs Universal build.

1. Open the downloaded `.dmg` file and drag **Glide** into your **Applications** folder.
2. Launch **Glide** from Applications (avoid running it directly from the mounted disk image so macOS preserves permissions across updates).
3. Follow the prompt to grant **Accessibility** permission in System Settings.

You can optionally verify the `v1.1.67` SHA-256 checksums in Terminal:

```bash
# Apple Silicon (arm64)
# Expected: 13e240b75f3d64df2507e4fa722dbf3ca1bdc5654d5b16159c867e4988d82a20
shasum -a 256 ~/Downloads/Glide_v1.1.67_arm64.dmg

# Universal (Intel + Apple Silicon)
# Expected: 1dac10c6e51ba07e0948901c016c3775de2e26f3d102552005f710339857bbe7
shasum -a 256 ~/Downloads/Glide_v1.1.67_universal.dmg
```

### Option 2: Homebrew Cask

Always include the `briskygates/tap/` prefix (or use the collision-free `glide-mac` alias) so Homebrew installs Glide for Mac rather than unrelated casks:

```bash
brew install --cask briskygates/tap/glide

# Collision-free alias:
brew install --cask briskygates/tap/glide-mac
```

### Option 3: One-Line Terminal Install or In-Place Update

Automatically detects Apple Silicon vs. Intel, verifies download integrity, replaces the app cleanly in place, and keeps all local settings and licenses intact:

```bash
curl -fsSL https://glidemac.com/install.sh | bash

# Check for updates without installing:
curl -fsSL https://glidemac.com/install.sh | bash -s -- --check
```

---

## First 60 Seconds After Launch

1. **Grant Accessibility Permission Once** — Open **System Settings → Privacy & Security → Accessibility** and toggle **Glide** on. On healthy setups, Accessibility alone is enough; Glide only requests Input Monitoring if macOS blocks gestures after Accessibility is granted. Screen Recording is **not** required for gestures, snapping, or `Option + Tab`.
2. **Test Your First Stroke Safely** — On Glide's **Home** screen, scroll to the **Gesture practice area** (the built-in 3-Second Safe Practice Pad). Hold right-click and draw `←` (Back), `↑` (Maximize Window), or `→↓` (Close Current Tab / Window) to see live recognition without affecting any real window.
3. **Check Your Mouse Wheel & Side Buttons** — Open **Mouse & Scroll** in the sidebar. Separate external mouse wheel reversal is active immediately while leaving your MacBook trackpad unchanged. If your mouse has thumb side buttons, pick a 1-click preset or click **Detect Key** to identify each button in seconds.
4. **Know the Emergency Pause Shortcut** — Press `⌃ ⌥ ⌘ P` anywhere at any time to instantly pause or resume Glide, or `⌃ ⌥ ⌘ ,` to open Glide Settings.

## Next Steps

- Compare what stays free forever vs. Pro in [Free Core vs. Pro & Licensing](getting-started/free-vs-pro.md).
- Explore every default stroke in [Mouse & Trackpad Gestures](features/mouse-gestures.md).
- Set up wheel smoothing, thumb buttons, and corner controls in [Scroll Reversal, Smooth Scroll & Side Buttons](features/scrolling-and-side-buttons.md).
- Configure edge dragging and `Option + Tab` in [Window Snapping & Option+Tab Switcher](features/window-snapping-and-switcher.md).
