---
description: Clear explanation of macOS Accessibility and Input Monitoring permissions, local-first privacy architecture, step-by-step troubleshooting, free browser mouse diagnostic tools, and clean uninstallation.
---

# Permissions, Privacy & Troubleshooting FAQ

## macOS Permissions Explained

Glide only requests the minimum macOS permissions needed for the features you actually enable:

| macOS Permission | Status | Why It Is Used |
| :--- | :--- | :--- |
| **Accessibility** | **Required** | Detects mouse gestures, scroll wheel direction, side buttons, and snaps/moves/switches windows via native macOS Accessibility APIs. |
| **Input Monitoring** | **Only if prompted** | On most Macs, Accessibility alone is enough. Glide only asks for Input Monitoring if macOS still blocks event listening after Accessibility is granted. |
| **Screen Recording** | **Not required** | Never required for mouse gestures, smooth scrolling, 21-layout snapping, or the `Option + Tab` window switcher. Strictly optional only if you opt into visual AI screen analysis. |
| **Microphone & Speech Recognition** | **Strictly opt-in** | Off by default. Only requested if you explicitly enable offline local Voice Wake-Word commands. |

---

## Local-First Privacy Architecture

- **100% Local Input Processing:** Mouse strokes, wheel adjustments, excluded app rules, and window actions are processed strictly on your Mac. Normal typing, password fields, clipboard contents, and screen contents are never recorded or uploaded.
- **Apple Developer ID Notarized:** Signed with an official Apple Developer ID certificate, notarized by Apple, and stapled for offline verification so macOS preserves permissions smoothly across updates.
- **Optional AI Assistant:** Off by default. If you connect your own API key (OpenAI, DeepSeek, Gemini, or local Ollama), keys are stored securely in **macOS Keychain**—never in plain text settings files—and requests are sent only when you explicitly invoke an AI action.
- **Transparent Opt-Out Onboarding Metrics:** General settings includes a single **Share anonymous usage statistics** toggle that counts only 6 anonymous setup milestones (first launch, permission setup, first gesture, retention) with zero PII, zero stroke data, and zero email/hardware identifiers. Toggle it off anytime with one click.

Read the full policy at [glidemac.com/en/privacy](https://www.glidemac.com/en/privacy/?ref=gitbook).

---

## Troubleshooting

### 1. Gestures or scrolling stopped working after a macOS update

Occasionally macOS keeps a stale Accessibility permission entry after a system update or if an app was moved out of `/Applications`.

1. Make sure **Glide.app** is inside your `/Applications` folder (not running from a DMG or Downloads).
2. Open **Glide → Home** (or the menu bar icon) and click **Reset Permissions** (`v1.1.67` guided flow).
3. Glide clears the stale TCC record safely in the background, keeps step-by-step instructions visible on Home and in the menu bar, and opens **System Settings → Privacy & Security → Accessibility** directly.
4. Toggle **Glide** back on. If gestures recover immediately with Accessibility alone, no extra Input Monitoring toggle or restart is needed.

### 2. Side buttons 4/5 do nothing or seem broken

Before debugging software settings, verify whether macOS receives clean hardware signals from your mouse—aging micro-switches and vendor-locked HID profiles are common culprits:

- Run our **100% local, zero-install Online Mouse Diagnostic Lab** directly in your browser:
  - [Mouse Button & Thumb Side-Button Tester](https://www.glidemac.com/en/tools/mouse-test/?ref=gitbook) — Verify Left, Right, Middle, scroll wheel, and Rear/Front thumb side buttons immediately.
  - [Unwanted Double-Click (<50 ms) & Drag Test](https://www.glidemac.com/en/tools/double-click-test/?ref=gitbook) — Catch aging micro-switch bounce and drag drop-outs in 3 seconds.
  - [Scroll Wheel Jump & Smoothness Test](https://www.glidemac.com/en/tools/scroll-wheel-test/?ref=gitbook) — Detect dirty wheel encoders that jump backward while scrolling.
  - [Polling Rate (Hz) Live Analyzer](https://www.glidemac.com/en/tools/polling-rate-test/?ref=gitbook) — Compare `125 Hz` Bluetooth vs. `500 Hz / 1000 Hz` wireless dongles.
  - [Mouse DPI & Sensitivity Estimator](https://www.glidemac.com/en/tools/dpi-test/?ref=gitbook) — Check effective DPI and macOS pointer acceleration.
  - [Windows-to-Mac Shortcut & Gesture Finder](https://www.glidemac.com/en/tools/win-to-mac-shortcuts/?ref=gitbook) — Press any Windows shortcut to see its Mac equivalent and 1-stroke Glide gesture.

If your thumb buttons light up in the browser tester, open **Glide → Mouse & Scroll → Buttons & Scroll**, click **Detect Key**, and assign your preferred action or quick preset.

### 3. External monitor brightness does not respond to corner wheel

- Open your external monitor's physical on-screen display (OSD) buttons and ensure **DDC/CI** is set to **On**.
- Some USB-C-to-HDMI adapters or M1/M2 built-in HDMI ports restrict DDC/CI signaling on macOS; connecting via **USB-C / DisplayPort** typically provides the most reliable hardware brightness control.

### 4. Right-click feels too sensitive or triggers inside a creative app

- Increase **Minimum Stroke Distance** slightly in **Mouse & Scroll → Trigger & Trail**.
- Enable **Hold right-click still for 0.26 s to open menu immediately** if you prefer holding the button briefly before releasing.
- Add the app in **Mouse & Scroll → Excluded Apps** (or add a browser tab keyword under **Web Canvas Smart Bypass**).

### 5. Scroll direction is still reversed (or double-inverted)

Check whether **MOS**, **Scroll Reverser**, **LinearMouse**, **BetterMouse**, **Mac Mouse Fix**, or **Logi Options+** is also running with scroll reversal turned on. Two scroll reversers active at once cancel each other out. Disable scroll reversal in the other utility (or quit it) and test again.

---

## Clean Uninstall

Glide installs zero kernel extensions and leaves zero hidden background daemons behind:

1. Click the Glide icon in your macOS menu bar and choose **Quit Glide**.
2. Drag **Glide.app** from `/Applications` to the **Trash**.
3. *(Optional)* To remove local preferences and gesture rules as well, delete:
   ```bash
   rm -rf ~/Library/Application\ Support/Glide
   ```

---

## Need Help?

- **Support & Feedback Page:** [glidemac.com/en/support](https://www.glidemac.com/en/support/?ref=gitbook)
- **GitHub Issue Tracker:** [github.com/BriskyGates/glide-macos/issues](https://github.com/BriskyGates/glide-macos/issues)
- **Email Support:** [support@mail.glidemac.com](mailto:support@mail.glidemac.com) *(include your macOS version, Glide version, and mouse model for the fastest response)*
