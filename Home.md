# Holux M-241 WNRO 修復ツールキット — Wiki

生産終了した **Holux M-241** GPS ロガーの「日付が 19.6 年ずれる」問題
（GPS 週数ロールオーバー / WNRO）を、**Windows・Linux・macOS のどれからでも**
直せるようにする Pure Python ツールキットの Wiki です。

- リポジトリ: <https://github.com/haruki0420/holux-m241-wnro-toolkit>
- メイン README（日本語）: <https://github.com/haruki0420/holux-m241-wnro-toolkit#readme>

---

## このリポジトリは何ができるのか（30 秒で）

**日付が 19.6 年ずれるようになった M-241 を、どの OS の PC からでも
「診断 → 吸い出し → 修正 → 書き戻し → ログ変換」まで完結させるツール**です。

```
  ┌─────────────┐   ① 診断・吸い出し    ┌──────────────┐
  │  Holux      │ ───────────────────▶ │  PC          │
  │  M-241      │   (USB シリアル)      │  Win/Linux/  │
  │  (実機)     │ ◀─────────────────── │  macOS       │
  └─────────────┘   ③ 修正して書き戻し  └──────────────┘
                          ▲                     │
                          │          ② 4 バイト修正
                          └─────────────────────┘
```

純正の書込ツール `PowerFlash.exe` は Windows 専用ですが、本ツールは
MTK MT3318 の BootROM / Download Agent プロトコルを Python で再実装しているので、
`pyserial` が動くホストならどこでも書き込みまで完了します。

## 具体的に解決できる困りごと

| 困りごと | 解決方法 |
|---|---|
| M-241 の日付が 2006 年になる | `m241 patch` + `m241 flash` で端末自体を修正 |
| OLED の時計を正しくしたい | 同上（ファームを直す以外に方法がない） |
| 書き換えは怖い。ログだけ正しくしたい | `m241 logs read --utc-offset-days 7168` |
| アプリで見る日付だけ直したい | `m241 nmea proxy` |
| 純正ツールが Windows 専用で困る | 本ツールは Pure Python（3 OS 対応） |
| V1.12 と V1.13 で記録数が違うらしい | `m241 logs capacity` / `m241 logs info` |
| 吸い出したログが読めない | `m241 logs info` がビットマスクから実測判定 |
| DA バイナリがどれか分からない | `m241 doctor --from-drop` がハッシュ照合 |

## ページ一覧

### 使う人向け

| ページ | 内容 |
|---|---|
| [[Getting-Started]] | インストールと 5 分でわかる全体像 |
| [[What-It-Can-Do]] | できること全部（コマンド別・タスク別） |
| [[WNRO-Explained]] | なぜ壊れるのか／ファームを入れたら直るのか |
| [[Dump-Patch-Flash]] | 実機を直す具体的手順（dump → patch → flash） |
| [[Feature-Matrix]] | 2026年に使える機能・使えない機能（Bluetooth・ezTour・容量） |
| [[Firmware-V112-vs-V113]] | 記録できるポイント数が違う理由と実測値 |
| [[Logs-Guide]] | 吸い出したログの解析・変換・容量計算 |
| [[Photo-Geotagging]] | ログを吸い出して写真に位置情報を付ける |
| [[No-Flash-Alternatives]] | 書き換えずに日付を直す 2 つの方法 |
| [[Troubleshooting]] | 症状別の対処（ポートが無い／同期しない／失敗した） |
| [[Platform-Setup]] | Windows / Linux / macOS の準備とドライバ |
| [[FAQ]] | よくある質問 |

### 開発・検証

| ページ | 内容 |
|---|---|
| [[Verification]] | 何がどこまで検証済みか（未検証も明記） |
| [[Architecture]] | モジュール構成とプロトコル概要 |
| [[Firmware-Offsets]] | パッチ箇所・オフセット・ハッシュの根拠 |
| [[Contributing]] | プロファイル追加・実機レポートの出し方 |

## まず何をすればいいか

1. 何ができるかを知る → [[What-It-Can-Do]]
2. なぜ壊れるのかを知る → [[WNRO-Explained]]
3. 実機を直す → [[Dump-Patch-Flash]]
4. いきなり書き換えたくない → [[No-Flash-Alternatives]]

> ⚠️ ファームの書き換えは **文鎮化リスクのある破壊的操作** です。
> 実行前に必ず `DISCLAIMER.md` を読んでください。

## 安全に試す方法

実機を一切使わず、同梱のシミュレータで全機能を確認できます。

```bash
m241 selftest    # dump → patch → flash → 再読込まで、実機なしで完走
m241 doctor      # 環境・ポート・プロファイルの健康診断
```
