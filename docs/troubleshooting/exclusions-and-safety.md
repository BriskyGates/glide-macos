---
description: How Glide protects 3D, CAD, remote desktop, browser canvas apps, and macOS games with 30 built-in exclusions, 7 per-app toggles, emergency shortcuts, and local/iCloud backups.
---

# App Exclusions, Web Canvas & Safety Controls

Creative tools, 3D viewports, virtual machines, and games rely heavily on right-click dragging and raw mouse input. Glide protects those apps automatically out of the box and gives you fine-grained control over every single feature dimension.

---

## 30 Built-In Auto-Protected Apps (Free Forever)

Enabled by default in **Mouse & Scroll → Excluded Apps**, Glide automatically protects **30+ creative, CAD, virtualization, and game applications** without requiring manual setup:

- **3D, CAD & Vector Design:** Figma, Blender, Autodesk Fusion 360, AutoCAD, Rhino, Shapr3D, Cinema 4D, Houdini, FreeCAD, SketchUp, Unreal Editor
- **Remote Desktop & Virtual Machines:** Parallels Desktop, VMware Fusion, UTM, Windows App (Microsoft Remote Desktop), Parsec, Moonlight, TeamViewer, AnyDesk, RealVNC Viewer, Citrix Viewer
- **Native macOS Games:** World of Warcraft, League of Legends, Dota 2, Counter-Strike, Baldur's Gate 3, Minecraft, Factorio, Honkai: Star Rail, Subnautica, Don't Starve Together

**Smart Default Behavior ("Game Mode"):** For built-in protected apps, Glide pauses mouse gestures, side-button hooks, smooth scrolling, corner wheel controls, pointer speed scaling, and window/trackpad interception—while **keeping your external mouse scroll direction reversal active** so zooming and scrolling inside viewports stays consistent.

---

## 7-Toggle Per-App Exclusions

For any app you manually add under **Mouse & Scroll → Excluded Apps**:

- **Full Silence by Default:** Newly added apps block **all 7 dimensions** simultaneously so Glide stays 100% invisible inside that app.
- **Granular Per-App Control:** Click any excluded app to independently toggle any of the 7 dimensions:
  1. **Mouse Gestures**
  2. **Side Buttons**
  3. **Scroll Inversion**
  4. **Smooth Scrolling**
  5. **Corner Wheel**
  6. **Pointer Speed**
  7. **Window & Trackpad**
- **One-Click Game Mode Preset:** Quickly pause gestures and hooks while keeping external mouse wheel inversion active.
- **Automatic PWA & Helper Process Matching:** Adding a browser, web app, or multi-process desktop app automatically resolves canonical host bundle IDs (including Chrome/Edge/Brave/Vivaldi PWAs, Safari Web Apps, and companion helper processes) and standalone binaries.

---

## Browser Web Canvas Smart Bypass

Using Figma, Miro, or Excalidraw inside a browser tab instead of a desktop app? You don't need to exclude your entire browser.

Glide's **Web Canvas Smart Bypass** (enabled by default, 100% local, zero disk logging) checks the active browser window title across **15 supported browsers** (Safari, Chrome, Arc, Dia, Edge, Brave, Firefox, Zen, Vivaldi, Opera, Orion, Chromium) and automatically yields right-click gestures whenever the active tab matches a canvas keyword:

- **Default Keywords:** `Figma`, `Miro`, `Excalidraw`, `ComfyUI`, `Onshape`, `Photopea`, `Tinkercad`, `Spline`, `MasterGo`, `Pixso`, `即时设计`, `noVNC`, `Proxmox`, `AutoDL`
- **Fully Customizable:** Add or remove keywords anytime in Settings.

---

## Global Emergency Shortcuts

Need to pause Glide instantly during a screen share, game session, or troubleshooting check?

| Shortcut | Action |
| :--- | :--- |
| `⌃ ⌥ ⌘ P` | **Instant Pause / Resume** Glide globally from any app |
| `⌃ ⌥ ⌘ ,` | **Open Glide Settings** immediately |

You can also toggle **Pause** at any time from the macOS menu bar icon or the top banner on Glide's **Home** screen.

---

## Backup, Legacy Import & Multi-Mac iCloud Sync

- **Local Backup & Export (Free):** Export all gesture profiles, excluded apps, and preferences to a portable `.glideconfig` file and restore on any Mac in one click.
- **Legacy Rule Import (Free):** Import existing rules from **WGestures** or **xGestures** without re-recording your muscle memory.
- **iCloud Drive Multi-Mac Sync (Pro):** Optionally synchronize your rules and preferences across your personal Macs using your own iCloud Drive folder.
