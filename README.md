# Glide for Mac (妙划) — Official Releases & Issue Tracker

[**English**](./README.md) · [**简体中文**](./README.zh-CN.md) · [**Official Website**](https://www.glide-ai.fun/en/) · [**Interactive Gesture Playground**](https://www.glide-ai.fun/en/#playground)

> **One native Swift 6 app (`~25 MB` RAM, `0.0%` idle CPU) that replaces 4 separate macOS background utilities:** Mouse & Trackpad Stroke Gestures + 120Hz Smooth Wheel & Per-Device Scroll Inversion + 21-Layout Window Snapping & Smart `⌥+Tab` Switcher + Driverless Mouse Side Buttons.

## Why Glide Instead of Running 4 Separate Daemons?

Most external-mouse and Windows-to-Mac power users end up running **MOS + Rectangle + AltTab + SensibleSideButtons (or 300 MB+ Logi Options+)** simultaneously. Multiple apps registering competing macOS `CGEventTap` hooks consume **250 MB+ RAM** and frequently cause scroll stutter, dropped gestures, or post-sleep freezes.

Glide unifies all four pipelines inside **one native Swift 6 event loop**:

| Capability | Traditional Multi-App Mac Stack | Glide v1.1.37 (4-in-1 Native Swift) |
| :--- | :--- | :--- |
| **External Mouse Scroll Inversion** | MOS or Scroll Reverser | Hardware-isolated wheel inversion (keeps MacBook Trackpad & Magic Mouse natural) + **120Hz subpixel damping** |
| **Mouse & Trackpad Stroke Gestures** | MacGesture / WGestures / BetterTouchTool | 8-way & multi-stroke gestures (`42+` actions, live HUD, 3-second safe sandbox) |
| **Window Snapping & Per-Window Switcher** | Rectangle / Magnet + AltTab | Drag-to-edge + gesture snapping (`21` layouts) + Master-Detail Smart Window Switcher |
| **Mouse Side Buttons (Button 3/4/5)** | SensibleSideButtons / Logi Options+ | Driverless Back/Forward mapping + hold-side-button stroke gestures + 4-corner wheel volume/brightness |
| **Memory & Idle CPU Footprint** | ~250 MB+ across 4–5 processes | **`~25 MB` total RAM · `0.0%` idle CPU** |

## Quick Install (v1.1.37 · macOS 13 Ventura – macOS 15 Sequoia+)

### Option 1: Homebrew Cask

```bash
brew tap briskygates/tap
brew install --cask glide
```

### Option 2: Direct DMG Download (Ed25519 Cryptographically Signed Release Manifest + SHA-256 Checksum Verified)

- **Apple Silicon (M1 / M2 / M3 / M4) — `6.4 MB`**: [`Glide_v1.1.37_arm64.dmg`](https://www.glide-ai.fun/downloads/Glide_v1.1.37_arm64.dmg)
  - SHA-256: `a2f08fb4c9a56f6d089bfc21bc71e0278604ce10d2c12abe9ccad645549501b7`
- **Universal Binary (Intel & Apple Silicon) — `10.7 MB`**: [`Glide_v1.1.37_universal.dmg`](https://www.glide-ai.fun/downloads/Glide_v1.1.37_universal.dmg)
  - SHA-256: `6527bba9372fc48c3079753edd857034df1704ce1b06d7608ee54f859d946ce0`

### Option 3: One-Line Terminal Install / In-Place Upgrade

```bash
curl -fsSL https://glide-ai.fun/install.sh | bash
```

## Deep-Dive macOS Input & Window Guides

- **[How to Reverse External Mouse Scroll on Mac Without Reversing Trackpad](https://www.glide-ai.fun/en/guides/mac-reverse-mouse-scroll/)** — Hardware-level `CGEventTap` separation + 120Hz smooth wheel setup.
- **[Glide vs MOS + Rectangle + AltTab + SensibleSideButtons Benchmark](https://www.glide-ai.fun/en/vs/mos-rectangle-alttab/)** — Memory, latency, and `CGEventTap` conflict breakdown.
- **[Fix Logitech / Razer / USB Mouse Side Buttons on Mac Without OEM Bloatware](https://www.glide-ai.fun/en/guides/mac-mouse-side-buttons/)** — Instant Button 3/4/5 Back & Forward in Safari, Chrome, Arc, Finder, and VS Code.
- **[Best Native WGestures, StrokeIt & BetterTouchTool Alternative for Mac](https://www.glide-ai.fun/en/vs/wgestures-bettertouchtool/)** — Keep your Windows right-click gesture muscle memory on macOS.
- **[Full Changelog & Release Notes (v1.1.37)](https://www.glide-ai.fun/en/changelog/)**
- **[100% Local-First Privacy Architecture & Refund Policy](https://www.glide-ai.fun/en/privacy/)**

## Pricing & Free Tier

- **14-Day Full Pro Trial** out of the box (no account or credit card required).
- **Core Forever-Free Tier**: Essential 8-way gestures, external mouse wheel independent inversion, 120Hz smooth scrolling, and core window snapping remain usable free forever.
- **Zero Subscriptions**: Optional one-time lifetime license for multi-Mac workflows, custom multi-stroke/app-specific rules, and Smart Window Switcher Pro.

## Feedback & Bug Reports

Found an app conflict, edge-case mouse button issue, or have a gesture action request? Open an [Issue](./issues) with your macOS version and mouse/trackpad model!
