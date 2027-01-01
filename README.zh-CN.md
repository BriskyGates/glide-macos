# Glide 妙划 — 官方版本发布与问题反馈仓

[**English**](./README.md) · [**简体中文**](./README.zh-CN.md) · [**繁體中文**](./README.zh-TW.md) · [**日本語**](./README.ja.md) | [**简体中文官网**](https://www.glidemac.com/) · [**繁體中文官網**](https://www.glidemac.com/zh-tw/) · [**English Site**](https://www.glidemac.com/en/) · [**日本語公式**](https://www.glidemac.com/ja/)

> **纯原生 macOS 轻量工具（常驻内存 `25–50 MB`、待机 CPU `< 0.1%`），用一个清爽软件替代 4 款后台工具：** 右键与触控板划线手势 + 外接鼠标滚轮独立反向与丝滑滚动 + 21 种拖边/手势分屏与免录屏 `⌥+Tab` 切窗器 + 告别 厂商驱动的滚轮按压与拇指前后侧键。

## 为什么不用再同时开着 4 个后台小工具？

很多外接显示器和普通鼠标的 Mac 用户，电脑里往往同时挂着 **滚轮反向软件 + 分屏工具 + 切窗器 + 侧键工具（或 的罗技/雷蛇驱动）**。多个软件同时在后台接管鼠标输入，不仅占掉 **250 MB+** 内存，还容易在电脑合盖休眠唤醒或快速拨动滚轮时出现卡顿与按键失灵。

Glide 把每天最高频的四件事装进**同一个轻量原生应用**：

| 核心日常场景 | 传统装 4–5 款软件凑齐 | Glide 妙划 v1.1.73（四合一轻量原生） |
| :--- | :--- | :--- |
| **外接鼠标滚轮单独反向与丝滑** | MOS / Scroll Reverser / Mac Mouse Fix | 只改外接鼠标滚轮方向，绝不误伤触控板自然滚动（永久免费）+ **滚轮丝滑滚动（60Hz 普通外接屏与 120Hz 屏幕皆顺滑，Pro）** |
| **鼠标右键与触控板划线手势** | MacGesture / WGestures / BTT | 8 向、斜向与画圈手势（内置 `42+` 常用动作、实时轨迹提示、**3 秒免打扰试划画板**，核心永久免费） |
| **21 种窗口分屏与单窗口切换** | Rectangle / Magnet + AltTab | 拖到屏幕边缘或一划即分屏 + 兼容经典分屏快捷键（`21` 种布局，永久免费）+ 免屏幕录制权限 `⌥+Tab` 单窗口切换器（永久免费） |
| **鼠标中键、前后侧键与四角调音亮** | SensibleSideButtons / 厂商驱动 | 直用滚轮按压（中键）与大拇指前后侧键（对应侧键 3/4/5，一键前进/后退或按住划线）+ 屏幕四角拨滚轮调音量亮度（Pro） |
| **后台内存与静置功耗** | 4–5 个后台应用共 ~250 MB+ | **常驻 `25–50 MB` · 待机静置 CPU `< 0.1%`** |

## 下载安装与原地升级（v1.1.73 · 支持 macOS 13 Ventura – macOS 15 Sequoia / 26 Tahoe）

### 方式一：官网直链下载安装包（已通过 Apple 官方安全认证，下载双击即用（Developer ID 公证 & Ed25519 签名校验））

- **M 系列芯片轻量版（2020 年底后 M1 / M2 / M3 / M4 电脑 / Apple Silicon）— `10.8 MB`**：[`Glide_v1.1.73_arm64.dmg`](https://www.glidemac.com/downloads/Glide_v1.1.73_arm64.dmg)
  - SHA-256: `222367d17f83fba7198204c6d92b9226fcc8eb84503b3864df583dbef3b10147`
- **全机型通用版（Intel 与 M1–M4 电脑皆可用 / Universal）— `18.2 MB`** *（不确定电脑型号点这个一定能用）*：[`Glide_v1.1.73_universal.dmg`](https://www.glidemac.com/downloads/Glide_v1.1.73_universal.dmg)
  - SHA-256: `a187c74e0fd2bb1a38916e60478be8b8cc2aa7af0b43be3079b2d0a0d1a5937e`

### 方式二：Homebrew Cask 安装（适合终端用户）

```bash
# 请带上 `briskygates/tap/` 前缀（或使用防撞车别名 `glide-mac`），勿裸输 `brew install --cask glide` 误装同名窗口管理器 glidewm：
brew install --cask briskygates/tap/glide

# 防撞车别名：
brew install --cask briskygates/tap/glide-mac
```

### 方式三：终端一行命令安装 / 原地保留配置升级

```bash
curl -fsSL https://glidemac.com/install.sh | bash
```

## 免费在线鼠标体检实验室（6 款网页直开工具，免安装零上传）

不确定鼠标连点、侧键没反应或滚轮回跳是鼠标坏了还是 Mac 设置问题？浏览器打开 3 秒即可自测并保存报告图：

- **[鼠标按键与大拇指前后侧键在线测试台](https://www.glidemac.com/tools/mouse-test/)** — 点一下立即确认左键、右键、滚轮按压（中键）与前后侧键（侧键 4/5）是否正常响应。
- **[鼠标自己双击连点（<50ms）与按住拖拽断触检测](https://www.glidemac.com/tools/double-click-test/)** — 3 秒分辨微动金属片老化连点与拖拽中途松脱。
- **[滚轮往回乱跳检测 & 丝滑滚动对比台](https://www.glidemac.com/tools/scroll-wheel-test/)** — 检测滚轮编码器积灰回跳，并同屏直观对比普通顿挫滚轮与丝滑滚动。
- **[鼠标移动平滑度与回报率（Hz）实时波形测试](https://www.glidemac.com/tools/polling-rate-test/)** — 直观对比蓝牙 125Hz 与无线接收器 500Hz / 1000Hz 的顺滑差距。
- **[鼠标 DPI 在线测算与有效灵敏度分析](https://www.glidemac.com/tools/dpi-test/)** — 配合实体直尺拖动 1 英寸或 5 厘米估算有效 DPI，核对板载档位与 macOS 指针加速。
- **[Windows 转 Mac 快捷键与鼠标操作速查台](https://www.glidemac.com/tools/win-to-mac-shortcuts/)** — 按下熟悉的 Windows 组合键，立刻看到对应的 Mac 按法与 Glide 一划手势。

## Mac 外接鼠标与窗口效率实用指南

- **[Mac 外接鼠标滚轮怎么单独改方向且不误伤触控板？](https://www.glidemac.com/guides/mac-reverse-mouse-scroll/)**
- **[Mac 版 Logi Options+ 无限转圈且占 内存？罗技鼠标轻量原生替代方案](https://www.glidemac.com/guides/logi-options-plus-alternative/)**
- **[Mac mini M4 外接普通 PC 鼠标与机械键盘 3 分钟开荒设置指南](https://www.glidemac.com/guides/mac-mini-m4-mouse-keyboard-setup/)**
- **[雷蛇 / 罗技 GPW / 3395 游戏鼠标在 Mac 免装 Synapse 与 G HUB 满血 1000Hz 指南](https://www.glidemac.com/guides/gaming-mouse-on-mac-no-synapse/)**
- **[Razer Synapse Mac 与 Logitech G HUB 轻量免驱替代方案（中键/侧键/关闭加速）](https://www.glidemac.com/guides/razer-synapse-mac-alternative/)**
- **[Mac 21 种窗口拖边/手势分屏与免录屏 Option+Tab 切窗完整教程](https://www.glidemac.com/guides/mac-window-snapping-and-alt-tab/)**
- **[罗技 / 雷蛇 / 办公鼠标在 Mac 上不装臃肿驱动直接用前后侧键教程](https://www.glidemac.com/guides/mac-mouse-side-buttons/)**
- **[一个轻量软件替代 MOS + Rectangle + AltTab + 侧键四件套实测对比](https://www.glidemac.com/vs/mos-rectangle-alttab/)**
- **[Glide 妙划 vs 罗技 Logi Options+（轻量化原生替代深度对比）](https://www.glidemac.com/vs/logi-options-plus/)**
- **[Glide 妙划 vs Rectangle（21 种分屏 + 全局手势与切窗一体化对比）](https://www.glidemac.com/vs/rectangle/)**
- **[Mac Mouse Fix 替代对比：Glide 妙划 vs Mac Mouse Fix 3、MOS 与 LinearMouse](https://www.glidemac.com/vs/mac-mouse-fix/)**
- **[Glide 妙划 vs BetterMouse](https://www.glidemac.com/vs/bettermouse/)** · **[Glide 妙划 vs LinearMouse](https://www.glidemac.com/vs/linearmouse/)**
- **[Mac 鼠标手势软件对比：Glide 妙划 vs WGestures、MacGesture 与 BetterTouchTool](https://www.glidemac.com/vs/wgestures-bettertouchtool/)**
- **[官方 `.glidepack` 手势配方库](https://www.glidemac.com/presets/)** · **[媒体素材包与评测码](https://www.glidemac.com/press/)**（[一键打包下载 ZIP](https://www.glidemac.com/press/glide-press-kit.zip)） · **[创作者推荐联盟](https://www.glidemac.com/affiliates/)**
- **[全部历史版本更新日志（累计 74 个版本 · 最新 v1.1.73）](https://www.glidemac.com/changelog/#v1.1.73)**
- **[本机离线隐私说明、服务条款与 14 天无理由退款保障](https://www.glidemac.com/privacy/)**

## 免费功能与一次买断说明

- **免注册试用 Pro 14 天**，无需绑定银行卡，到期不自动扣费。已有安装保留原试用规则。
- **基础核心永久免费**：到期后 8 向与画圈右键手势、停顿 0.2 秒罗盘提示、外接鼠标滚轮独立反向、全部 21 种窗口分屏、默认免录屏 `Option+Tab` 切窗器、脚本动作与一键导入旧版手势备份（含 `.glideconfig` / WGestures / xGestures）**永久免费不锁死**。
- **Pro 一次买断，无订阅**：解锁滚轮丝滑滚动、滚轮按压与拇指前后侧键自定义动作/划线、屏幕四角滚轮调音亮、按软件专属规则与自配密钥 AI 动作，支持设置内自助换机解绑，享 14 天无理由全额退款。

**新购授权** · 早鸟版（¥49 / 3 台 Mac）与极客版（¥118 / 5 台 Mac）含终身大版本更新。标准版（¥68 / 3 台 Mac）含 2 年大版本更新，期满后可永久使用届时版本。原订单权益不变。
