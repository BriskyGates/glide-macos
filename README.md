# Glide for Mac (妙划) — Official Releases & Issue Tracker

[**English**](./README.md) · [**简体中文**](./README.zh-CN.md) · [**繁體中文**](./README.zh-TW.md) · [**日本語**](./README.ja.md) | [**English Site**](https://www.glidemac.com/en/) · [**简体中文官网**](https://www.glidemac.com/) · [**繁體中文官網**](https://www.glidemac.com/zh-tw/) · [**日本語公式**](https://www.glidemac.com/ja/)

> **One lightweight native Mac app (`25–50 MB` RAM, `< 0.1%` idle CPU) that replaces 4 separate menu-bar utilities:** Right-Click & Trackpad Gestures + Separate Mouse Wheel Inversion & Silky Smooth Scroll + 21-Layout Window Snapping & Zero-Screen-Recording `⌥+Tab` Switcher + Wheel-Click & Thumb Side Buttons.

## Why Glide Instead of Running 4 Separate Background Apps?

Most external-mouse and Windows-to-Mac users end up installing **4–5 separate utilities** at once (a scroll reverser, a window snapper, a window switcher, plus a side-button helper or OEM driver). Running multiple background input utilities simultaneously consumes **250 MB+ RAM** and can cause scroll stutter, missed clicks, or post-sleep freezes.

Glide brings all four everyday workflows together in **one clean native Mac app**:

| Capability | Typical 4-App Mac Setup | Glide v1.1.73 (4-in-1 Native App) |
| :--- | :--- | :--- |
| **External Mouse Wheel Inversion** | MOS / Scroll Reverser / Mac Mouse Fix | Separate external wheel inversion (free forever; keeps MacBook Trackpad & Magic Mouse natural) + **silky smooth scrolling on 60Hz & 120Hz displays (Pro)** |
| **Mouse & Trackpad Gestures** | MacGesture / WGestures / BetterTouchTool | 8-way, diagonal & circle gestures (`42+` actions, live stroke preview, **3-Second Safe Practice Pad**, free core) |
| **Window Snapping & Window Switcher** | Rectangle / Magnet + AltTab | Drag-to-edge, gesture snapping & classic `Control+Option` hotkeys (`21` layouts, free) + Zero-Screen-Recording `⌥+Tab` Window Switcher (free) |
| **Wheel-Click & Thumb Side Buttons** | SensibleSideButtons / Logi Options+ | Ready-to-use Wheel-Click (Middle) & Rear/Front Thumb Side Buttons (Button 3/4/5) + hold-to-draw + 4-corner wheel volume/brightness (Pro) |
| **Memory & Standby CPU** | ~250 MB+ across 4–5 background apps | **`25–50 MB` total RAM · `< 0.1%` idle CPU** |

## Quick Install (v1.1.73 · macOS 13 Ventura – macOS 15 Sequoia / 26 Tahoe)

### Option 1: Direct DMG Download (Apple Security Verified · Ready to Open (Developer ID Notarized & Ed25519 Signed))

- **Mac with M-Series Chip (`M1` / `M2` / `M3` / `M4` · Apple Silicon) — `10.8 MB`**: [`Glide_v1.1.73_arm64.dmg`](https://www.glidemac.com/downloads/Glide_v1.1.73_arm64.dmg)
  - SHA-256: `222367d17f83fba7198204c6d92b9226fcc8eb84503b3864df583dbef3b10147`
- **All-Macs Build (Intel & M1–M4 Universal) — `18.2 MB`** *(choose this if you are unsure which Mac you have)*: [`Glide_v1.1.73_universal.dmg`](https://www.glidemac.com/downloads/Glide_v1.1.73_universal.dmg)
  - SHA-256: `a187c74e0fd2bb1a38916e60478be8b8cc2aa7af0b43be3079b2d0a0d1a5937e`

### Option 2: Homebrew Cask

```bash
# Always include `briskygates/tap/` (or use `glide-mac`) to avoid colliding with `glidewm.org`:
brew install --cask briskygates/tap/glide

# Collision-free alias:
brew install --cask briskygates/tap/glide-mac
```

### Option 3: One-Line Terminal Install / In-Place Upgrade

```bash
curl -fsSL https://glidemac.com/install.sh | bash
```

## Free Online Mouse Diagnostic Lab (6 Browser Utilities, Zero Install)

Test your mouse hardware directly in your browser with zero uploads and export an HD PNG report:

- **[Online Mouse Button & Thumb Side-Button Tester](https://www.glidemac.com/en/tools/mouse-test/)** — Check Left, Right, Wheel-Click (Middle), scroll wheel, and Rear/Front thumb side buttons (Button 4/5).
- **[Unwanted Double-Click (<50ms) & Hold-and-Drag Test](https://www.glidemac.com/en/tools/double-click-test/)** — Spot aging micro-switch bounce and drag drop-outs in 3 seconds.
- **[Scroll Wheel Jump Detector & Smoothness Comparator](https://www.glidemac.com/en/tools/scroll-wheel-test/)** — Catch reverse-jump wheel glitches and compare stepped scrolling vs silky smooth scrolling.
- **[Mouse Polling Rate (Hz) Live Waveform Analyzer](https://www.glidemac.com/en/tools/polling-rate-test/)** — Compare 125Hz Bluetooth vs 500Hz/1000Hz wireless receivers live.
- **[Online Mouse DPI & Effective Sensitivity Analyzer](https://www.glidemac.com/en/tools/dpi-test/)** — Drag 1 inch or 5 cm along a ruler to estimate effective DPI and check macOS pointer acceleration.
- **[Interactive Windows-to-Mac Shortcut & Mouse Finder](https://www.glidemac.com/en/tools/win-to-mac-shortcuts/)** — Press any Windows shortcut to see its Mac equivalent and 1-stroke Glide gesture.

## Deep-Dive macOS Mouse & Window Guides

- **[How to Reverse External Mouse Scroll on Mac Without Reversing Trackpad](https://www.glidemac.com/en/guides/mac-reverse-mouse-scroll/)** — Separate mouse & trackpad scroll directions + smooth scrolling on 60Hz/120Hz monitors.
- **[Logi Options+ Stuck Loading on Mac? Lightweight Native Alternative for MX Master](https://www.glidemac.com/en/guides/logi-options-plus-alternative/)** — Replace background agents that hang after sleep with one 25–50 MB native process.
- **[Mac mini M4 PC Mouse & Mechanical Keyboard Setup Guide (Skip Magic Mouse)](https://www.glidemac.com/en/guides/mac-mini-m4-mouse-keyboard-setup/)** — 3-minute setup for wheel direction, thumb side buttons, Win/Alt modifiers, and 21 snap layouts.
- **[Run Razer, Logitech GPW & PAW3395 Gaming Mice at 1000Hz on Mac Without Synapse or G HUB](https://www.glidemac.com/en/guides/gaming-mouse-on-mac-no-synapse/)** — Keep onboard DPI & 1000Hz wireless polling with driverless side buttons and Game Mode bypass.
- **[Razer Synapse Mac & Logitech G HUB Lightweight Native Alternative](https://www.glidemac.com/en/guides/razer-synapse-mac-alternative/)** — Keep onboard DPI on Apple Silicon Mac and unlock middle click, thumb side buttons, and 1:1 mouse feel without bloatware.
- **[Mac Window Snapping (21 Layouts) & Option+Tab Per-Window Switcher Guide](https://www.glidemac.com/en/guides/mac-window-snapping-and-alt-tab/)** — Edge snapping, classic `Control+Option` hotkeys, and zero-Screen-Recording window switching.
- **[Fix Logitech / Razer / USB Mouse Side Buttons on Mac Without Logi Options+](https://www.glidemac.com/en/guides/mac-mouse-side-buttons/)** — Instant Rear/Front thumb button Back & Forward across Finder, Safari, Chrome, Arc, and VS Code.
- **[Glide vs MOS + Rectangle + AltTab + Mac Mouse Fix Benchmark](https://www.glidemac.com/en/vs/mos-rectangle-alttab/)** — Memory, responsiveness, and multi-app conflict comparison.
- **[Glide vs Logi Options+ (Native Alternative for MX Master & Logitech Mice)](https://www.glidemac.com/en/vs/logi-options-plus/)** — Live scroll comparator, real process/RAM breakdown & 1-minute migration.
- **[Glide vs Rectangle (21-Layout Snapping + Gestures & Window Switcher)](https://www.glidemac.com/en/vs/rectangle/)** — Interactive 1-stroke snap preview + classic `Control+Option` compatibility.
- **[Mac Mouse Fix Alternative: Glide vs Mac Mouse Fix 3, MOS & LinearMouse](https://www.glidemac.com/en/vs/mac-mouse-fix/)** — Smooth scroll + side buttons vs full 4-in-1 gestures, window snapping & `⌥+Tab` switcher.
- **[Glide vs BetterMouse](https://www.glidemac.com/en/vs/bettermouse/)** · **[Glide vs LinearMouse](https://www.glidemac.com/en/vs/linearmouse/)**
- **[Best Native WGestures, StrokeIt & BetterTouchTool Alternative for Mac](https://www.glidemac.com/en/vs/wgestures-bettertouchtool/)** — Protects normal right-clicks, imports legacy gesture backups, and supports trackpad strokes.
- **[Official `.glidepack` Gesture Presets](https://www.glidemac.com/en/presets/)** · **[Press Kit & Reviewer Codes](https://www.glidemac.com/en/press/)** ([Direct ZIP](https://www.glidemac.com/press/glide-press-kit.zip)) · **[Creator Affiliates](https://www.glidemac.com/en/affiliates/)**
- **[Full Changelog & Release Notes (74 Releases, Latest v1.1.73)](https://www.glidemac.com/en/changelog/#v1.1.73)**
- **[100% On-Device Privacy & 14-Day Refund Guarantee](https://www.glidemac.com/en/privacy/)**

## Pricing & Free Tier

- **14-day full Pro trial**. No account, card or automatic charge. Existing installs keep their original trial terms.
- **Core Forever-Free Tier**: 8-way & circle right-click gestures, 0.2s hold compass, separate external mouse wheel inversion, all 21 window snap layouts, `Option+Tab` per-window switcher, Shell/AppleScript actions, and one-click legacy gesture backup import (`.glideconfig` / WGestures / xGestures) stay free forever.
- **Pro (one-time purchase)**: Unlocks silky smooth scrolling, Wheel-Click & Thumb Back/Forward Side Buttons (Button 3/4/5) + hold-to-draw, 4-corner wheel volume/brightness, per-app profiles, external pointer speed, and optional own-key AI—backed by a 14-day money-back guarantee.

**New licenses** · Early Bird ($9.90 / 3 Macs) and Geek ($24.90 / 5 Macs) include all future major updates. Standard ($14.90 / 3 Macs) includes 2 years of major updates. Keep your last eligible version forever. Existing purchases retain their original terms.

## Feedback & Bug Reports

Found an app conflict, mouse button quirk, or have a feature idea? Open an [Issue](./issues) with your macOS version and mouse/trackpad model!
