# What It Can Do

[[Home]] に戻る

このリポジトリでできることの全一覧です。
「何をする道具なのか」が分からないときはここから。

---

## 一言で

**日付が 19.6 年ずれるようになった Holux M-241 を、
Windows / Linux / macOS のどの PC からでも、
純正の Windows 専用ツールなしで「診断 → 吸い出し → 修正 → 書き戻し → ログ変換」
まで完結させるツールキットです。**

## コマンド別の一覧

| やりたいこと | コマンド | 実機が必要？ | 破壊的？ |
|---|---|---|---|
| どの USB ポートが M-241 か調べる | `m241 ports` | 接続のみ | いいえ |
| 環境・純正パッケージ・デバイスの健康診断 | `m241 doctor` | 任意 | いいえ |
| ファームのバージョンや機種を確認する | `m241 info` | 必要 | いいえ |
| **ファームを吸い出す** | `m241 dump` | 必要 | **いいえ（読むだけ）** |
| **WNRO を直すパッチを当てる（4 バイト）** | `m241 patch` | 不要（ファイル操作） | いいえ |
| **修正したファームを書き戻す** | `m241 flash` | 必要 | **はい（要注意）** |
| 吸い出したログの中身を調べる | `m241 logs info` | 不要 | いいえ |
| ログを GPX / CSV / NMEA / KML / JSON に変換 | `m241 logs read` | 不要 | いいえ |
| 何ポイント記録できるか計算する | `m241 logs capacity` | 不要 | いいえ |
| 保存済み NMEA の日付を直す | `m241 nmea repair` | 不要 | いいえ |
| 書き換えずに NMEA をリアルタイム補正 | `m241 nmea proxy` | 必要 | いいえ |
| 実機なしで全部の動作を自己テスト | `m241 selftest` | 不要 | いいえ |

**破壊的なのは `m241 flash` だけです。** それ以外はすべて安全に試せます。

## タスク別ガイド

### A. 端末自体を直したい（OLED の日付も直す）

→ [[Dump-Patch-Flash]]

```bash
m241 ports
m241 info auto
m241 dump auto -o backup/stock.bin
m241 patch backup/stock.bin -o backup/v114.bin --dry-run   # まず確認
m241 patch backup/stock.bin -o backup/v114.bin
m241 flash auto --da vendor/DA_v3.8.4.bin \
    --fw backup/v114.bin --backup backup/stock.bin
```

所要時間の目安: 診断 1 分 / ダンプ 1〜2 分（2 回） / パッチ 1 秒 / 書き込み 1〜2 分。

### B. 端末は触らず、ログの日付だけ直したい

→ [[Logs-Guide]]

```bash
m241 logs info data.bin
m241 logs read data.bin --format gpx --utc-offset-days 7168 -o fixed.gpx
m241 logs read data.bin --format csv --utc-offset-days 7168 -o fixed.csv
```

### C. 地図アプリで見る日付だけ直したい

→ [[No-Flash-Alternatives]]

```bash
m241 nmea proxy auto --offset-days 7168 --tcp 127.0.0.1:10110
# 地図アプリの GPS 入力を 127.0.0.1:10110 に設定
```

### D. まず何も壊さずに動作確認したい

```bash
m241 selftest
m241 doctor
```

### E. このファームが何ポイント記録できるか知りたい

→ [[Firmware-V112-vs-V113]]

```bash
m241 logs capacity
m241 logs info mydump.bin
```

## 向いている人

- M-241 の日付が 2006 年になって困っている人
- 純正ツールが Windows 専用で困っている Mac / Linux ユーザー
- OLED の時計も直したい人（ファームを直す以外に方法がありません）
- 吸い出したログを GPX に変換して地図に載せたい人
- ファームの中身を解析したい人（`tools/re/analyze_firmware.py` 同梱）

## 向いていないこと

- ❌ **M-241 以外の機種の修正** — プロトコル層は流用できますが、機種ごとの
  プロファイル（オフセット・ハッシュ）が必要です
- ❌ **文鎮化した個体のソフトウェア復旧** — JTAG ヘッダがないため、
  BootROM が応答しなくなったらソフトウェアでは復旧できません
- ❌ **proprietary バイナリの配布** — DA やファームは各自で用意してください
- ❌ **GUI 操作** — CLI のみです（設計方針）

## 同梱ツール（開発者向け）

| ツール | 用途 |
|---|---|
| `m241.protocol.simulator` | 実機なしで全プロトコル経路をテストできる MT3318 シミュレータ |
| `tools/re/analyze_firmware.py` | ファームのオフセット・ハッシュ・バージョンを解析（本 Wiki の数値の出どころ） |
| `tools/verify_against_drop.py` | 純正パッケージをハッシュ照合し、パッチ・ダンプ・DA ロードを一括検証 |
| `tools/check_docs.py` | ドキュメント内リンク切れ検査 |
| `tools/check_wheel.py` | ビルドした wheel の同梱データ検査 |

## 次に読む

- [[WNRO-Explained]] — なぜ壊れるのか、ファームで直るのか
- [[Dump-Patch-Flash]] — 実機の直し方
- [[Troubleshooting]] — 困ったとき
