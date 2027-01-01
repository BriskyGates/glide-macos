# Glide 妙劃 — 官方版本發佈與問題回報倉（繁體中文）

[**English**](./README.md) · [**简体中文**](./README.zh-CN.md) · [**繁體中文**](./README.zh-TW.md) · [**日本語**](./README.ja.md) | [**繁體中文官網**](https://www.glidemac.com/zh-tw/) · [**線上試劃手勢畫板**](https://www.glidemac.com/zh-tw/#playground) · [**免費滑鼠線上體檢**](https://www.glidemac.com/zh-tw/tools/mouse-test/)

> **專為外接螢幕與外接滑鼠 Mac 使用者打造（純原生開發，常駐記憶體 `25–50 MB`、待機 CPU `< 0.1%`）：** 用一套清爽軟體整合 8 向滑鼠與觸控板劃線手勢、外接滑鼠滾輪獨立反向與絲滑捲動（60Hz 一般螢幕與 120Hz 螢幕皆順滑）、21 種視窗拖邊／手勢分割 & 免螢幕錄影權限 `⌥+Tab` 單視窗切換器，以及無須安裝 原廠驅動的滾輪按壓與拇指前後側鍵。

## 下載安裝與原地升級（v1.1.73 · 支援 macOS 13 Ventura – macOS 15 Sequoia / 26 Tahoe）

- **M 系列晶片輕量版（2020 年底後 M1–M4 電腦 / Apple Silicon）— `10.8 MB`（已通過 Apple 官方安全認證，下載雙擊即用（Developer ID 公證 & Ed25519 簽章校驗））**：[`Glide_v1.1.73_arm64.dmg`](https://www.glidemac.com/downloads/Glide_v1.1.73_arm64.dmg)（SHA-256: `222367d17f83fba7198204c6d92b9226fcc8eb84503b3864df583dbef3b10147`）
- **全機種通用版（Intel 與 M1–M4 電腦皆可用 / Universal）— `18.2 MB`** *（不確定電腦型號直接選此項）*：[`Glide_v1.1.73_universal.dmg`](https://www.glidemac.com/downloads/Glide_v1.1.73_universal.dmg)（SHA-256: `a187c74e0fd2bb1a38916e60478be8b8cc2aa7af0b43be3079b2d0a0d1a5937e`）
- **Homebrew Cask 一行安裝**：`brew install --cask briskygates/tap/glide`
- **終端機一行安裝／保留設定原地更新**：`curl -fsSL https://glidemac.com/install.sh | bash`

## 免費線上滑鼠體檢實驗室（6 款瀏覽器直開工具，免安裝零上傳）

- **[滑鼠按鍵與大拇指前後側鍵線上測試台](https://www.glidemac.com/zh-tw/tools/mouse-test/)** — 即時測試左／右鍵、滾輪按壓（中鍵）與拇指前後側鍵（側鍵 4/5）。
- **[滑鼠自己雙擊連點（<50ms）與長按拖曳斷觸檢測](https://www.glidemac.com/zh-tw/tools/double-click-test/)** — 3 秒分辨微動老化連點與拖曳中途斷開，內建 3 秒免打擾試劃畫板同款直覺回饋。
- **[滑鼠滾輪回跳檢測 & 絲滑捲動對比器](https://www.glidemac.com/zh-tw/tools/scroll-wheel-test/)** — 檢查滾輪積灰逆向亂跳，並同畫面體驗一般頓挫滾輪與絲滑捲動的差距。
- **[滑鼠回報率（Hz）即時波形測試儀](https://www.glidemac.com/zh-tw/tools/polling-rate-test/)** — 實測藍牙 125Hz 與 2.4GHz 接收器 1000Hz 移動平順度。
- **[滑鼠 DPI 線上測算與有效靈敏度分析](https://www.glidemac.com/zh-tw/tools/dpi-test/)** — 搭配實體直尺拖動 1 英吋或 5 公分估算有效 DPI，核對內建檔位與 macOS 指標加速。
- **[Windows 轉 Mac 快捷鍵與滑鼠操作即時速查台](https://www.glidemac.com/zh-tw/tools/win-to-mac-shortcuts/)** — 按鍵即時對照 `Win+左右分割`、`Alt+Tab` 與 Glide 一筆手勢。

## Mac 外接滑鼠與視窗管理實用教學 & 比較

- **[Mac 外接滑鼠滾輪獨立反向設定教學（絕不誤傷觸控板自然捲動）](https://www.glidemac.com/zh-tw/guides/mac-reverse-mouse-scroll/)**
- **[Mac 版 Logi Options+ 無限轉圈且佔 記憶體？羅技 MX Master 輕量原生替代教學](https://www.glidemac.com/zh-tw/guides/logi-options-plus-alternative/)**
- **[Mac mini M4 外接一般 PC 滑鼠與機械鍵盤開荒設定教學（免買 Magic Mouse）](https://www.glidemac.com/zh-tw/guides/mac-mini-m4-mouse-keyboard-setup/)**
- **[雷蛇／羅技 GPW／PAW3395 電競滑鼠在 Mac 免裝 Synapse 與 G HUB 滿血 1000Hz 教學](https://www.glidemac.com/zh-tw/guides/gaming-mouse-on-mac-no-synapse/)**
- **[Razer Synapse Mac 與 Logitech G HUB 輕量免驅替代方案（中鍵／側鍵／關閉加速）](https://www.glidemac.com/zh-tw/guides/razer-synapse-mac-alternative/)**
- **[Mac 視窗分割（21 種版面）與免螢幕錄影 Option+Tab 單視窗切換教學](https://www.glidemac.com/zh-tw/guides/mac-window-snapping-and-alt-tab/)**
- **[羅技 MX Master／雷蛇滑鼠在 Mac 免裝臃腫驅動直接使用前後側鍵教學](https://www.glidemac.com/zh-tw/guides/mac-mouse-side-buttons/)**
- **[一套取代四件套：Glide 妙劃 vs MOS + Rectangle + AltTab（省下 250MB+ 背景常駐）](https://www.glidemac.com/zh-tw/vs/mos-rectangle-alttab/)**
- **[Glide 妙劃 vs 羅技 Logi Options+ 輕量原生替代對比](https://www.glidemac.com/zh-tw/vs/logi-options-plus/)**
- **[Glide 妙劃 vs Rectangle 視窗分割＋手勢一體化對比](https://www.glidemac.com/zh-tw/vs/rectangle/)**
- **[Mac Mouse Fix 替代評比：Glide vs Mac Mouse Fix 3、MOS 與 LinearMouse](https://www.glidemac.com/zh-tw/vs/mac-mouse-fix/)**
- **[Glide vs BetterMouse](https://www.glidemac.com/zh-tw/vs/bettermouse/)** · **[Glide vs LinearMouse](https://www.glidemac.com/zh-tw/vs/linearmouse/)**
- **[Mac 滑鼠手勢軟體評比：Glide vs WGestures、MacGesture 與 BetterTouchTool](https://www.glidemac.com/zh-tw/vs/wgestures-bettertouchtool/)**
- **[官方 `.glidepack` 手勢配方庫](https://www.glidemac.com/zh-tw/presets/)** · **[媒體素材包與評測碼](https://www.glidemac.com/zh-tw/press/)**（[一鍵下載 ZIP](https://www.glidemac.com/press/glide-press-kit.zip)） · **[創作者推薦聯盟](https://www.glidemac.com/zh-tw/affiliates/)**
- **[完整歷史版本更新日誌（累計 74 個公開版本 · 最新 v1.1.73）](https://www.glidemac.com/zh-tw/changelog/#v1.1.73)**
- **[本機離線隱私說明、服務條款與 14 天無理由全額退款保障](https://www.glidemac.com/zh-tw/privacy/)**

## 免費功能與一次買斷說明

免註冊即可免費試用 Pro 14 天，期滿不自動扣款。已安裝者保留原試用規則。期滿後基礎 8 向與畫圈右鍵手勢、外接滑鼠滾輪獨立反向、全部 21 種視窗分割、預設免螢幕錄影 `Option+Tab` 切窗器與一鍵匯入舊版手勢備份（含 `.glideconfig` / WGestures / xGestures）**永久免費**；滾輪絲滑捲動、滾輪按壓與前後側鍵動作、四角滾輪調音亮與分應用規則採**一次買斷制（零訂閱）**，並享 14 天無理由退款保障。

**新購授權** · 早鳥版（US$9.90 / 3 台 Mac）與極客版（US$24.90 / 5 台 Mac）含終身大版本更新。標準版（US$14.90 / 3 台 Mac）含 2 年大版本更新，期滿後可永久使用屆時版本。原訂單權益不變。
