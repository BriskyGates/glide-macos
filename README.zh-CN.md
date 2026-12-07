# Glide 妙划 — 官方版本发布与问题反馈仓

[**English**](./README.md) · [**简体中文**](./README.zh-CN.md) · [**官方主页**](https://www.glide-ai.fun/) · [**在线试划手势沙盒**](https://www.glide-ai.fun/#playground)

> **纯原生 Swift 6 打造（常驻内存 `~25 MB`、空闲 CPU `0.0%`），用一个轻量进程彻底替代 4 款 Mac 常驻后台工具：** 8 向鼠标与触控板手势 + 外接鼠标滚轮独立反向 & 120Hz 平滑滚动 + 21 种窗口贴边/手势分屏 & 双栏切窗器 + 罗技/雷蛇鼠标免驱侧键。

## 为什么不再同时常驻 4 款独立软件？

很多外接鼠标用户和 Windows 转 Mac 开发者开机要同时挂着 **MOS + Rectangle + AltTab + SensibleSideButtons（或 300MB+ 的 Logi Options+）**。多个软件在底层抢占 `CGEventTap` 输入监听钩子，不仅吃掉 **250 MB+** 常驻内存，还极易在合盖唤醒或高速滚轮时引发吞键与卡顿。

Glide 在单一 Swift 6 原生事件管线内完成全部硬件分流与动作分发：

| 核心能力 | 传统 Mac 装机四件套组合 | Glide 妙划 v1.1.37（四合一原生 Swift） |
| :--- | :--- | :--- |
| **外接滚轮独立反向 & 平滑** | MOS 或 Scroll Reverser | 硬件级分离（外接鼠标恢复传统方向，触控板保留自然手势）+ **120Hz 亚像素阻尼平滑** |
| **全局鼠标 & 触控板手势** | MacGesture / WGestures / BTT | 8 向与多段折线轨迹（内置 `42+` 动作、毛玻璃轨迹 HUD、3 秒免打扰练习沙盒） |
| **窗口分屏 & 智能切窗器** | Rectangle / Magnet + AltTab | 拖拽贴边 + 手势快速分屏（`21` 种布局）+ 9 窗口自动切换双栏主从预览 + 拼音首字母搜索 |
| **鼠标侧键直驱 & 角落滚轮** | SensibleSideButtons / 300MB 官方驱动 | 免驱接管中键与侧键 3/4/5（前进/后退/按住划手势）+ 屏幕四角滚轮微调音量与亮度 |
| **内存占用与空闲功耗** | 4–5 个后台进程共 ~250 MB+ | **单进程总计 `~25 MB` · 待机 CPU 严格 `0.0%`** |

## 安装与原地升级（v1.1.37 · 支持 macOS 13 Ventura – macOS 15 Sequoia+）

### 方式一：Homebrew Cask 安装

```bash
brew tap briskygates/tap
brew install --cask glide
```

### 方式二：官网直链下载 DMG（Ed25519 签名清单校验）

- **Apple Silicon (M1 / M2 / M3 / M4) 原生版 — `6.4 MB`**：[`Glide_v1.1.37_arm64.dmg`](https://www.glide-ai.fun/downloads/Glide_v1.1.37_arm64.dmg)
  - SHA-256: `a2f08fb4c9a56f6d089bfc21bc71e0278604ce10d2c12abe9ccad645549501b7`
- **Universal 通用版 (Intel & Apple Silicon) — `10.7 MB`**：[`Glide_v1.1.37_universal.dmg`](https://www.glide-ai.fun/downloads/Glide_v1.1.37_universal.dmg)
  - SHA-256: `6527bba9372fc48c3079753edd857034df1704ce1b06d7608ee54f859d946ce0`

### 方式三：终端一行命令安装 / 安全原地升级

```bash
curl -fsSL https://glide-ai.fun/install.sh | bash
```

## Mac 高频键鼠痛点实战指南与架构对比

- **[如何在 Mac 上只反转外接鼠标滚轮方向，而不影响触控板自然滚动？](https://www.glide-ai.fun/guides/mac-reverse-mouse-scroll/)**
- **[Glide 妙划对比 MOS + Rectangle + AltTab + SensibleSideButtons 四件套实测](https://www.glide-ai.fun/vs/mos-rectangle-alttab/)**
- **[Mac 外接罗技 / 雷蛇 / 办公鼠标侧键前进后退失灵：免驱完美开启教程](https://www.glide-ai.fun/guides/mac-mouse-side-buttons/)**
- **[WGestures / StrokeIt 老用户转 Mac 鼠标手势平替与 BetterTouchTool 对比](https://www.glide-ai.fun/vs/wgestures-bettertouchtool/)**
- **[完整历史版本更新日志（v1.1.37）](https://www.glide-ai.fun/changelog/)**
- **[100% 本地离线隐私架构说明与 14 天无理由退款政策](https://www.glide-ai.fun/privacy/)**

## 授权与免费额度说明

- 免注册安装即享 **14 天全功能 Pro 体验**。
- **核心功能永久免费**：基础 8 向手势、外接鼠标滚轮独立反向、120Hz 平滑滚动与常用窗口分屏到期后依然永久免费可用。
- **拒绝订阅制**：买断制一次付费永久有效，支持爱发电（微信 / 支付宝）自助秒发激活码。
