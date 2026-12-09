# Glide 妙划 — 官方版本发布与问题反馈仓

[**English**](./README.md) · [**简体中文**](./README.zh-CN.md) · [**官方主页**](https://www.glide-ai.fun/) · [**在线试划手势沙盒**](https://www.glide-ai.fun/#playground) · [**免费鼠标在线体检**](https://www.glide-ai.fun/tools/mouse-test/)

> **纯原生 Swift 6 打造（常驻内存 `25–50 MB`、空闲 CPU `< 0.1%`），用一个轻量进程彻底替代 4 款 Mac 常驻后台工具：** 8 向鼠标与触控板手势 + 外接鼠标滚轮独立反向 & 120Hz 平滑滚动 + 21 种窗口贴边/手势分屏 & 双栏切窗器 + 罗技/雷蛇鼠标免驱侧键。

## 为什么不再同时常驻 4 款独立软件？

很多外接鼠标用户和 Windows 转 Mac 开发者开机要同时挂着 **MOS + Rectangle + AltTab + SensibleSideButtons（或 300MB+ 的 Logi Options+）**。多个软件在底层抢占 `CGEventTap` 输入监听钩子，不仅吃掉 **250 MB+** 常驻内存，还极易在合盖唤醒或高速滚轮时引发吞键与卡顿。

Glide 在单一 Swift 6 原生事件管线内完成全部硬件分流与动作分发：

| 核心能力 | 传统 Mac 装机四件套组合 | Glide 妙划 v1.1.44（四合一原生 Swift） |
| :--- | :--- | :--- |
| **外接滚轮独立反向 & 平滑** | MOS / Scroll Reverser / Mac Mouse Fix | 硬件级分离（外接鼠标恢复传统方向，触控板保留自然手势）+ **120Hz 亚像素阻尼平滑** |
| **全局鼠标 & 触控板手势** | MacGesture / WGestures / BTT | 8 向与多段折线轨迹（内置 `42+` 动作、毛玻璃轨迹 HUD、3 秒免打扰练习沙盒） |
| **窗口分屏 & 智能切窗器** | Rectangle / Magnet + AltTab | 拖拽贴边 + 手势快速分屏（`21` 种布局）+ 9 窗口自动切换双栏主从预览 + 拼音首字母搜索 |
| **鼠标侧键直驱 & 角落滚轮** | SensibleSideButtons / 300MB 官方驱动 | 免驱接管中键与侧键 3/4/5（前进/后退/按住划手势）+ 屏幕四角滚轮微调音量与亮度 |
| **内存占用与空闲功耗** | 4–5 个后台进程共 ~250 MB+ | **单进程常驻 `25–50 MB` · 后台静置 CPU `< 0.1%`** |

## 安装与原地升级（v1.1.44 · 支持 macOS 13 Ventura – macOS 15 Sequoia / 26 Tahoe）

### 方式一：Homebrew Cask 安装

```bash
brew tap briskygates/tap
brew install --cask glide

# 或一行直接安装：
brew install --cask briskygates/tap/glide
```

### 方式二：官网直链下载 DMG（Apple Developer ID 官方签名与公证（零拦截直装）· Ed25519 签名清单校验）

- **Apple Silicon (M1 / M2 / M3 / M4) 原生版 — `6.9 MB`**：[`Glide_v1.1.44_arm64.dmg`](https://www.glide-ai.fun/downloads/Glide_v1.1.44_arm64.dmg)
  - SHA-256: `48a373ae3bba149f86dfa51fc120d86afefba2398218b5e29d6a816fabbb7ee7`
- **Universal 通用版 (Intel & Apple Silicon) — `11.8 MB`**：[`Glide_v1.1.44_universal.dmg`](https://www.glide-ai.fun/downloads/Glide_v1.1.44_universal.dmg)
  - SHA-256: `c8480fd4c126077e0230bd6c144bb3729a5af1e9eb41deb194ebc1da57a88e2c`

### 方式三：终端一行命令安装 / 安全原地升级

```bash
curl -fsSL https://glide-ai.fun/install.sh | bash
```

## 免费在线鼠标诊断实验室（5 款浏览器直开工具，零安装零上传）

100% 在本地浏览器内运行，轻松区分硬件微动故障与 macOS 系统默认限制，支持导出高清验机报告图：

- **[鼠标按键与 Mac 侧键在线测试台](https://www.glide-ai.fun/tools/mouse-test/)** — 一键实测左/右/中键、滚轮及罗技/雷蛇侧键 Button 4/5 响应。
- **[鼠标双击连点（<50ms 脉冲图）& 拖拽断触检测](https://www.glide-ai.fun/tools/double-click-test/)** — 毫秒级排查微动连点与 360° 按住拖拽中断故障。
- **[鼠标滚轮回跳检测 & 原生 vs 120Hz 丝滑对比台](https://www.glide-ai.fun/tools/scroll-wheel-test/)** — 抓取滚轮逆向回跳并同屏体验 Glide 120Hz 丝滑滚动。
- **[鼠标回报率（Hz）实时示波与轨迹稳定度测试](https://www.glide-ai.fun/tools/polling-rate-test/)** — 直观对比蓝牙 125Hz 与 2.4GHz 接收器 1000Hz 真实回报率。
- **[Win 转 Mac 快捷键与外接鼠标痛点速查台](https://www.glide-ai.fun/tools/win-to-mac-shortcuts/)** — 实时按键对照 `Win+方向键`、`Alt+Tab`、`Ctrl+X` 等 Mac 对应键与 Glide 一划手势。

## Mac 高频键鼠痛点实战指南与架构对比

- **[如何在 Mac 上只反转外接鼠标滚轮方向，而不影响触控板自然滚动？](https://www.glide-ai.fun/guides/mac-reverse-mouse-scroll/)**
- **[Mac 外接罗技 / 雷蛇 / 办公鼠标侧键前进后退失灵：免驱完美开启教程](https://www.glide-ai.fun/guides/mac-mouse-side-buttons/)**
- **[Mac 窗口分屏吸附与 Option+Tab 智能切窗全指南（替代 Rectangle / Magnet / AltTab）](https://www.glide-ai.fun/guides/mac-window-snapping-and-alt-tab/)**
- **[Glide 妙划对比 MOS + Rectangle + AltTab + SensibleSideButtons 四件套实测](https://www.glide-ai.fun/vs/mos-rectangle-alttab/)**
- **[WGestures / StrokeIt 老用户转 Mac 鼠标手势平替与 BetterTouchTool 对比](https://www.glide-ai.fun/vs/wgestures-bettertouchtool/)**
- **[Glide 妙划对比 Mac Mouse Fix 深度横评：只改滚轮侧键还是四合一全能效率工具？](https://www.glide-ai.fun/vs/mac-mouse-fix/)**
- **[完整历史版本更新日志（共 45 个公开版本 · 最新 v1.1.44）](https://www.glide-ai.fun/changelog/)**
- **[100% 本地离线隐私架构说明与 14 天无理由退款政策](https://www.glide-ai.fun/privacy/)**

## 授权与免费额度说明

- 免注册安装即享 **14 天全功能 Pro 体验**。
- **核心功能永久免费**：基础 8 向手势、外接鼠标滚轮独立反向、120Hz 平滑滚动与常用窗口分屏到期后依然永久免费可用。
- **拒绝订阅制**：买断制一次付费永久有效，支持爱发电（微信 / 支付宝）自助秒发激活码。
