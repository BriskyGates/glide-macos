## Glide v1.1.73 (Build 10173)

### Highlights / 本版更新重点
- **Security Status**: Apple Security Verified · Ready to Open (Apple Developer ID Signed & Notarized)
- **更新说明（简体中文）**：
  - What's New in v1.1.73:
  - 1. Built-In Protected Apps List (31 Apps): Excluded Apps now shows how many built-in protected apps are installed on your Mac. Click "View List" to browse all 31 apps across 3D & CAD, Remote Desktop & VMs, and Native Games, and click "Customize" on any entry to fine-tune its rule.
  - 2. Lower Overhead in Games & Excluded Apps: Skips unnecessary window scanning and background checks when a fully excluded app or built-in protected game is active, keeping drags, scrolling, and typing responsive while preserving emergency recovery shortcuts and wheel direction inversion.
  - 3. One-Time Cold-Boot Permission Recovery: If macOS leaves mouse-control permissions stuck right after boot, Glide now quietly restarts once per boot cycle to restore control automatically without popups or loops.
  - 4. Direct Feedback from Settings Search: Press ⌘F in Settings and search "feedback", "bug report", "crash", or "suggestion" to open the Feedback & Bug Report dialog directly.
  - 中文更新说明：
  - 1. 新增 31 款内置保护清单弹窗：「排除应用 → 自动暂停」现实时显示本机已安装的内置保护应用数量，点击「查看清单」可按 3D 与建模、远程桌面与虚拟机、原生游戏分组浏览全部 31 款软件，并可一键「自定义」单独调整规则。
  - 2. 降低排除应用与游戏场景开销：切换到已完全排除的软件或内置保护游戏时，自动跳过不必要的窗口状态扫描与后台检测，让拖拽、滚动与键盘操作更流畅，同时完整保留应急恢复快捷键与滚轮反转。
  - 3. 开机权限偶发卡死单次静默自恢复：若 Mac 开机冷启动后鼠标控制权限缓存未及时生效，Glide 会在后台静默重启一次尝试自动恢复（每次开机最多一次，避免打扰或循环弹窗）。
  - 4. 设置搜索直达反馈窗口：在设置搜索框（⌘F）输入「反馈」「问题上报」「Bug」「优化建议」「闪退」等关键词，回车即可直接弹出「产品反馈与问题上报」窗口。
- **Full Multilingual Release Notes**: [English](https://www.glidemac.com/en/changelog/#v1.1.73) · [简体中文](https://www.glidemac.com/changelog/#v1.1.73) · [繁體中文](https://www.glidemac.com/zh-tw/changelog/#v1.1.73) · [日本語](https://www.glidemac.com/ja/changelog/#v1.1.73)
- **Press Kit & Reviewer Assets**: [Press Hub](https://www.glidemac.com/en/press/) · [One-Click Press Kit ZIP](https://www.glidemac.com/press/glide-press-kit.zip)
- **Free Online Mouse Diagnostic Lab**: [English](https://www.glidemac.com/en/tools/mouse-test/) · [简体中文](https://www.glidemac.com/tools/scroll-wheel-test/) · [繁體中文](https://www.glidemac.com/zh-tw/tools/mouse-test/) · [日本語](https://www.glidemac.com/ja/tools/mouse-test/)

### Downloads & SHA-256 Checksums

| Package | Which Mac Should Pick This? | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| [`Glide_v1.1.73_arm64.dmg`](https://www.glidemac.com/downloads/Glide_v1.1.73_arm64.dmg) | M-Series Chip (`M1` / `M2` / `M3` / `M4` · Apple Silicon) | `10.8 MB` | `222367d17f83fba7198204c6d92b9226fcc8eb84503b3864df583dbef3b10147` |
| [`Glide_v1.1.73_universal.dmg`](https://www.glidemac.com/downloads/Glide_v1.1.73_universal.dmg) | All Macs (`Intel` & `M1–M4` Universal — pick if unsure) | `18.2 MB` | `a187c74e0fd2bb1a38916e60478be8b8cc2aa7af0b43be3079b2d0a0d1a5937e` |

### Homebrew & Terminal Install

```bash
# One-line Homebrew Cask install (include `briskygates/tap/` to avoid colliding with official `glidewm.org`):
brew install --cask briskygates/tap/glide
# Or collision-free alias:
brew install --cask briskygates/tap/glide-mac

# One-line CLI install / safe in-place update
curl -fsSL https://glidemac.com/install.sh | bash
```
