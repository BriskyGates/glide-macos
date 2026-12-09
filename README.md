# Glide for Mac (妙划) — Official Releases & Issue Tracker

[**English**](./README.md) · [**简体中文**](./README.zh-CN.md) · [**Official Website**](https://www.glide-ai.fun/en/) · [**Interactive Gesture Playground**](https://www.glide-ai.fun/en/#playground) · [**Free Online Mouse Lab**](https://www.glide-ai.fun/en/tools/mouse-test/)

> **One native Swift 6 app (`25–50 MB` RAM, `< 0.1%` idle CPU) that replaces 4 separate macOS background utilities:** Mouse & Trackpad Stroke Gestures + 120Hz Smooth Wheel & Per-Device Scroll Inversion + 21-Layout Window Snapping & Smart `⌥+Tab` Switcher + Driverless Mouse Side Buttons.

## Why Glide Instead of Running 4 Separate Daemons?

Most external-mouse and Windows-to-Mac power users end up running **MOS + Rectangle + AltTab + SensibleSideButtons (or 300 MB+ Logi Options+)** simultaneously. Multiple apps registering competing macOS `CGEventTap` hooks consume **250 MB+ RAM** and frequently cause scroll stutter, dropped gestures, or post-sleep freezes.

Glide unifies all four pipelines inside **one native Swift 6 event loop**:

| Capability | Traditional Multi-App Mac Stack | Glide v1.1.44 (4-in-1 Native Swift) |
| :--- | :--- | :--- |
| **External Mouse Scroll Inversion** | MOS / Scroll Reverser / Mac Mouse Fix | Hardware-isolated wheel inversion (keeps MacBook Trackpad & Magic Mouse natural) + **120Hz subpixel damping** |
| **Mouse & Trackpad Stroke Gestures** | MacGesture / WGestures / BetterTouchTool | 8-way & multi-stroke gestures (`42+` actions, live HUD, 3-second safe sandbox) |
| **Window Snapping & Per-Window Switcher** | Rectangle / Magnet + AltTab | Drag-to-edge + gesture snapping (`21` layouts) + Master-Detail Smart Window Switcher |
| **Mouse Side Buttons (Button 3/4/5)** | SensibleSideButtons / Logi Options+ | Driverless Back/Forward mapping + hold-side-button stroke gestures + 4-corner wheel volume/brightness |
| **Memory & Idle CPU Footprint** | ~250 MB+ across 4–5 processes | **`25–50 MB` total RAM · `< 0.1%` idle CPU** |

## Quick Install (v1.1.44 · macOS 13 Ventura – macOS 15 Sequoia / 26 Tahoe)

### Option 1: Homebrew Cask

```bash
brew tap briskygates/tap
brew install --cask glide

# Or install directly in one line:
brew install --cask briskygates/tap/glide
```

### Option 2: Direct DMG Download (Apple Developer ID Signed & Notarized (Gatekeeper zero-warning install) + Ed25519 Signed Manifest)

- **Apple Silicon (M1 / M2 / M3 / M4) — `6.9 MB`**: [`Glide_v1.1.44_arm64.dmg`](https://www.glide-ai.fun/downloads/Glide_v1.1.44_arm64.dmg)
  - SHA-256: `48a373ae3bba149f86dfa51fc120d86afefba2398218b5e29d6a816fabbb7ee7`
- **Universal Binary (Intel & Apple Silicon) — `11.8 MB`**: [`Glide_v1.1.44_universal.dmg`](https://www.glide-ai.fun/downloads/Glide_v1.1.44_universal.dmg)
  - SHA-256: `c8480fd4c126077e0230bd6c144bb3729a5af1e9eb41deb194ebc1da57a88e2c`

### Option 3: One-Line Terminal Install / In-Place Upgrade

```bash
curl -fsSL https://glide-ai.fun/install.sh | bash
```

## Free Online Mouse Diagnostic Lab (5 Browser Utilities, Zero Install)

Run hardware & macOS input checks locally in your browser with zero uploads and export an HD PNG report:

- **[Online Mouse Button & Side-Button Tester](https://www.glide-ai.fun/en/tools/mouse-test/)** — Verify Left, Right, Middle click, scroll wheel, and Mouse Button 4/5 side keys.
- **[Mouse Double-Click (<50ms) & Hold-and-Drag Test](https://www.glide-ai.fun/en/tools/double-click-test/)** — Catch micro-switch chattering and drag drop-outs on a live millisecond chart.
- **[Scroll Wheel Jump Detector & 120Hz Smoothness Comparator](https://www.glide-ai.fun/en/tools/scroll-wheel-test/)** — Detect encoder reverse-jumps and compare macOS stepped scrolling vs Glide 120Hz smoothing.
- **[Mouse Polling Rate (Hz) Live Waveform Analyzer](https://www.glide-ai.fun/en/tools/polling-rate-test/)** — Benchmark 125Hz Bluetooth vs 500Hz/1000Hz wireless dongles on macOS & PC.
- **[Interactive Windows-to-Mac Shortcut & Mouse Finder](https://www.glide-ai.fun/en/tools/win-to-mac-shortcuts/)** — Press any Windows shortcut live to see the macOS key & Glide 1-stroke gesture equivalent.

## Deep-Dive macOS Input & Window Guides

- **[How to Reverse External Mouse Scroll on Mac Without Reversing Trackpad](https://www.glide-ai.fun/en/guides/mac-reverse-mouse-scroll/)** — Hardware-level `CGEventTap` separation + 120Hz smooth wheel setup.
- **[Fix Logitech / Razer / USB Mouse Side Buttons on Mac Without OEM Bloatware](https://www.glide-ai.fun/en/guides/mac-mouse-side-buttons/)** — Instant Button 3/4/5 Back & Forward in Safari, Chrome, Arc, Finder, and VS Code.
- **[Mac Window Snapping & Option+Tab Per-Window Switcher Guide](https://www.glide-ai.fun/en/guides/mac-window-snapping-and-alt-tab/)** — Replace Rectangle, Magnet, and AltTab with 21 snap layouts & split-pane preview.
- **[Glide vs MOS + Rectangle + AltTab + SensibleSideButtons Benchmark](https://www.glide-ai.fun/en/vs/mos-rectangle-alttab/)** — Memory, latency, and `CGEventTap` conflict breakdown.
- **[Best Native WGestures, StrokeIt & BetterTouchTool Alternative for Mac](https://www.glide-ai.fun/en/vs/wgestures-bettertouchtool/)** — Keep your Windows right-click gesture muscle memory on macOS.
- **[Glide vs Mac Mouse Fix (2026 Comparison)](https://www.glide-ai.fun/en/vs/mac-mouse-fix/)** — Smooth scroll + side buttons vs full 4-in-1 gestures, window snapping & Option+Tab switcher.
- **[Full Changelog & Release Notes (45 Releases, Latest v1.1.44)](https://www.glide-ai.fun/en/changelog/)**
- **[100% Local-First Privacy Architecture & 14-Day Refund Policy](https://www.glide-ai.fun/en/privacy/)**

## Pricing & Free Tier

- **14-Day Full Pro Trial** out of the box (no account or credit card required).
- **Core Forever-Free Tier**: Essential 8-way gestures, external mouse wheel independent inversion, 120Hz smooth scrolling, and core window snapping remain usable free forever.
- **Zero Subscriptions**: Optional one-time lifetime license for multi-Mac workflows, custom multi-stroke/app-specific rules, and Smart Window Switcher Pro.

## Feedback & Bug Reports

Found an app conflict, edge-case mouse button issue, or have a gesture action request? Open an [Issue](./issues) with your macOS version and mouse/trackpad model!
