# Glide for Mac — 公式リリース＆イシュートラッカー（日本語）

[**English**](./README.md) · [**简体中文**](./README.zh-CN.md) · [**繁體中文**](./README.zh-TW.md) · [**日本語**](./README.ja.md) | [**日本語公式サイト**](https://www.glidemac.com/ja/) · [**ブラウザお試しデモ**](https://www.glidemac.com/ja/#playground) · [**無料マウスオンライン診断**](https://www.glidemac.com/ja/tools/mouse-test/)

> **4〜5本のMac常駐アプリを1つの軽量ネイティブアプリ（常駐メモリ `25–50 MB`・待機CPU `< 0.1%`）に統合：** 右ドラッグ＆トラックパッドジェスチャー（**3秒お試しの練習パッド**内蔵） ＋ 外付けマウスのみのホイール個別反転＆滑らかスクロール（60Hz / 120Hz モニター両対応） ＋ 21種類の画面分割＆画面収録権限不要の `⌥+Tab` ウィンドウ切替 ＋ メーカー製ドライバ不要で使えるホイール押下＆親指の前後サイドボタン。

## ダウンロードと導入方法（v1.1.73 · macOS 13 Ventura – macOS 15 Sequoia / 26 Tahoe 対応）

- **Mシリーズチップ軽量版（M1–M4 搭載 Mac / Apple Silicon）— `10.8 MB`（Apple 公式セキュリティ認証済・警告なしですぐ起動（Developer ID 公証 & Ed25519 署名検証））**：[`Glide_v1.1.73_arm64.dmg`](https://www.glidemac.com/downloads/Glide_v1.1.73_arm64.dmg)（SHA-256: `222367d17f83fba7198204c6d92b9226fcc8eb84503b3864df583dbef3b10147`）
- **全 Mac 対応版（Intel・M1–M4 両対応 / Universal）— `18.2 MB`** *（お使いの Mac の型番が不明な場合はこちら）*：[`Glide_v1.1.73_universal.dmg`](https://www.glidemac.com/downloads/Glide_v1.1.73_universal.dmg)（SHA-256: `a187c74e0fd2bb1a38916e60478be8b8cc2aa7af0b43be3079b2d0a0d1a5937e`）
- **Homebrew Cask 導入**：`brew install --cask briskygates/tap/glide`
- **ターミナル1行導入・設定を保ったまま安全更新**：`curl -fsSL https://glidemac.com/install.sh | bash`

## 無料オンラインマウス診断ラボ（ブラウザ完結 6 ツール・インストール不要）

- **[マウスボタン＆親指の前後サイドボタン診断ツール](https://www.glidemac.com/ja/tools/mouse-test/)** — 左右クリック、ホイール押し込み（中ボタン）、手前・奥サイドボタン（ボタン 4/5）の反応を3秒で確認。
- **[勝手な二重クリック（チャタリング・50ms未満）＆ドラッグ途切れ診断](https://www.glidemac.com/ja/tools/double-click-test/)** — スイッチ摩耗による意図しない二重反応やドラッグ切れを波形グラフで切り分け。
- **[スクロールホイール逆回転検知＆滑らかスクロール比較ラボ](https://www.glidemac.com/ja/tools/scroll-wheel-test/)** — ホイールの逆戻り現象をチェックし、標準のカクつきと滑らかスクロールを同画面で比較。
- **[マウスポーリングレート (Hz) リアルタイム測定器](https://www.glidemac.com/ja/tools/polling-rate-test/)** — Bluetooth 125Hz と 2.4GHz 無線レシーバー 1000Hz の追従性を計測。
- **[オンライン マウス DPI 測定＆ポインタ感度チェッカー](https://www.glidemac.com/ja/tools/dpi-test/)** — 定規に沿って 1 インチまたは 5cm ドラッグし、ブラウザ上の実効 DPI と加速の影響を計測。
- **[Windows→Mac ショートカット＆マウス操作変換ラボ](https://www.glidemac.com/ja/tools/win-to-mac-shortcuts/)** — `Win+矢印` や `Alt+Tab` に対応する Mac 操作＆Glide 一筆ジェスチャーを即検索。

## Mac 外付けマウス・画面整理ガイド＆徹底比較

- **[Macで外付けマウスのスクロール方向だけ反転し、トラックパッドは自然のまま維持する方法](https://www.glidemac.com/ja/guides/mac-reverse-mouse-scroll/)**
- **[Mac版 Logi Options+ が無限ロードで起動しない・で重い時の軽量ネイティブ代替ガイド](https://www.glidemac.com/ja/guides/logi-options-plus-alternative/)**
- **[M4 Mac mini にWindows用マウスとメカニカルキーボードを繋ぐ最適初期設定ガイド](https://www.glidemac.com/ja/guides/mac-mini-m4-mouse-keyboard-setup/)**
- **[Razer・G PRO (GPW)・PAW3395 ゲーミングマウスをMacでSynapse／G HUBなし・1000Hzで使う方法](https://www.glidemac.com/ja/guides/gaming-mouse-on-mac-no-synapse/)**
- **[Razer Synapse Mac・Logicool G HUB の軽量ネイティブ代替ガイド（中クリック・加速オフ）](https://www.glidemac.com/ja/guides/razer-synapse-mac-alternative/)**
- **[Macで21種類の画面分割と Option+Tab 個別ウィンドウ切替を1つにまとめる方法](https://www.glidemac.com/ja/guides/mac-window-snapping-and-alt-tab/)**
- **[Logicool・Razerマウスの前後サイドボタン（戻る／進む）を重いLogi Options+なしで使う方法](https://www.glidemac.com/ja/guides/mac-mouse-side-buttons/)**
- **[Glide vs MOS + Rectangle + AltTab + Mac Mouse Fix（250MB超の多重常駐を解消）](https://www.glidemac.com/ja/vs/mos-rectangle-alttab/)**
- **[Glide vs Logicool Options+（MX Master 向け軽量ネイティブ代替比較）](https://www.glidemac.com/ja/vs/logi-options-plus/)**
- **[Glide vs Rectangle（21種画面分割＋ジェスチャー＆ウィンドウ切替比較）](https://www.glidemac.com/ja/vs/rectangle/)**
- **[Mac Mouse Fix 代替比較：Glide vs Mac Mouse Fix 3・MOS・LinearMouse](https://www.glidemac.com/ja/vs/mac-mouse-fix/)**
- **[Glide vs BetterMouse](https://www.glidemac.com/ja/vs/bettermouse/)** · **[Glide vs LinearMouse](https://www.glidemac.com/ja/vs/linearmouse/)**
- **[Mac マウス＆トラックパッドジェスチャー比較：Glide vs BetterTouchTool・MacGesture・WGestures](https://www.glidemac.com/ja/vs/wgestures-bettertouchtool/)**
- **[公式 `.glidepack` ジェスチャーレシピ](https://www.glidemac.com/ja/presets/)** · **[プレスキット＆レビュー用コード](https://www.glidemac.com/ja/press/)**（[ZIP 一括DL](https://www.glidemac.com/press/glide-press-kit.zip)） · **[クリエイター紹介プログラム](https://www.glidemac.com/ja/affiliates/)**
- **[更新履歴・リリースノート一覧（全 74 バージョン · 最新 v1.1.73）](https://www.glidemac.com/ja/changelog/#v1.1.73)**
- **[端末内完結のプライバシー設計・利用規約・14日間全額返金保証](https://www.glidemac.com/ja/privacy/)**

## 無料プランと買い切りライセンス

登録不要で Pro を 14 日間無料で試せます。自動課金はなく、既存の試用条件は変わりません。試用終了後も基本8方向・円形ジェスチャー、外付けマウスホイールの個別反転、全21種の画面分割、標準表示で画面収録権限不要の `Option+Tab` 切替、旧設定バックアップの一括取り込み（`.glideconfig` / WGestures / xGestures）は**永久無料**。滑らかスクロールやホイール押下・前後サイドボタン割当、四隅ホイール調整、アプリ別設定は**サブスクなしの買い切り Pro**（14日間返金保証付き）で永続解放されます。

**新規購入** · 早割版（¥1,480 / 3 台）と Geek 版（¥2,980 / 5 台）は今後のメジャー更新をすべて含みます。通常版（¥1,980 / 3 台）は2年間のメジャー更新を含み、期間終了後も対象の最終バージョンを永続利用できます。購入済みの方の条件は変わりません。
