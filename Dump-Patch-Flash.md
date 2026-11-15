# Dump → Patch → Flash — 実機を直す手順

[[Home]] に戻る · [[WNRO-Explained]] の続き

> ⚠️ **注意**: 3 番目の `flash` は **文鎮化リスクのある破壊的操作** です。
> 実行前にリポジトリの `DISCLAIMER.md` を必ず読んでください。

## この 3 ステップが何をしているか

```
① dump   : いま端末に入っているファームを PC にコピー（読み取りだけ・安全）
② patch  : コピーしたファイルの 4 バイトを書き換え（端末は触らない）
③ flash  : 書き換えたファイルを端末に書き戻す（ここだけが破壊的）
```

「② で失敗しても端末は無傷」「③ で失敗すると危険」という構造なので、
① のバックアップが命綱になります。

---

## 0. 準備

```bash
m241 ports
```

M-241 の電源を入れ、USB 接続してから実行してください。
候補のポートには `*` が付きます（例: `COM5`、`/dev/ttyUSB0`、
`/dev/tty.usbserial-0001`）。

`DA_v3.8.4.bin` が必要です。純正パッケージから取り出します。

```bash
m241 doctor --from-drop ../holux --extract-to vendor/
```

このコマンドはハッシュ検証つきで `vendor/DA_v3.8.4.bin` を書き出します。

## 1. ダンプ（読み取りのみ・安全）

```bash
m241 dump auto -o backup/m241_stock.bin
```

- `auto` は候補ポートを自動選択します。複数ある場合は明示してください
  （例: `m241 dump COM5 -o ...`）
- ツールは **2 回読んで SHA256 を比較** します。一致しないと中断します
  （フラッシュの読み取りが不安定なまま書き込むのは危険なため）
- 出力にプロファイル（V1.12 / V1.13）が表示されます

**このファイルは絶対に消さないでください。** 何かあったときの唯一の復旧手段です。

読み取り専用で確かめたい場合は `--header-only` 的な確認や、
`m241 patch --dry-run` でプロファイル判定だけを見ることもできます。

## 2. パッチ（端末は触らない）

まず何が変わるかを確認します。

```bash
m241 patch backup/m241_stock.bin -o backup/m241_v114_wnro.bin --dry-run
```

出力例:

```
profile: v1.13 (Holux M-241 firmware V1.13)
version: V1.13 -> V1.14

  0x402F4  803dd512 -> 803dbf37  WNRO fix: shift the Unix epoch base forward by +619315200 s (+1024 weeks)
            changed: 0x402F6, 0x402F7
  0x59C28  56312e3133 -> 56312e3134  version marker: V1.13 -> V1.14
            changed: 0x59C2C

changed offsets: 0x402F6, 0x402F7, 0x59C2C
sha256 before : 32fe5269...
sha256 after  : 9015558438...
dry run: nothing was written
```

問題なければ実行します。

```bash
m241 patch backup/m241_stock.bin -o backup/m241_v114_wnro.bin
```

- バージョン表記だけ変えたくない場合は `--no-version-marker`
- 出力先は `--in-place` を付けない限り元ファイルを上書きしません

## 3. 書き戻し（破壊的）

```bash
m241 flash auto \
    --da vendor/DA_v3.8.4.bin \
    --fw backup/m241_v114_wnro.bin \
    --backup backup/m241_stock.bin
```

実行前にツールが次を確認します:

1. `--backup` が実在し、まともなファームサイズか
2. `--fw` が「自分のバックアップに既知のパッチを当てたもの」と説明できるか
   （他人のイメージを焼かないための安全装置）
3. 対話確認（`WRITE` と入力。`--yes` でスキップ）

そのあと BootROM に入り、DA のバージョン・フラッシュサイズを表示してから
書き込みます。

高速化したい場合:

```bash
m241 flash ... --high-baud 460800
```

ケーブルが不安定だと失敗しやすくなるので、最初は付けないのが無難です。

## 4. 確認

電源を入れ直してください。

- OLED の Setting メニューが **V1.14** になっている
- `$GPRMC` の日付が今日になっている（衛星を捕捉後）

```bash
# NMEA を眺める例（Linux/macOS）
screen /dev/ttyUSB0 38400
```

## 失敗したときの戻し方

`m241 flash` の途中で失敗した場合は、**同じコマンドの `--fw` を元のダンプに
差し替えるだけ** で元に戻せます。

```bash
m241 flash auto --da vendor/DA_v3.8.4.bin \
    --fw backup/m241_stock.bin \
    --backup backup/m241_stock.bin --yes
```

これが「ダンプは 2 回取ってハッシュを比べる」ことが必須な理由です。

## うまくいかないとき

| 症状 | 対処 |
|---|---|
| `timeout @ BOOT_ROM_START` | 電池を抜いて 2 秒、電源入れ直して再試行。`--pmtk180` / `--assume-brom` も試す |
| ポートが開けない | 他のソフトがポートを掴んでいないか確認 |
| `DA SYNC byte 0xc0 not found` | DA ファイルが違う、またはアドレスが違う |
| 書き込み途中で停止 | **電源を入れ直さず**、元のダンプを再書き込み |
| 完全に応答しない | ハードブリック（JTAG なし）。`DISCLAIMER.md` 参照 |

詳細: [[Troubleshooting]]

## 所要時間の目安

| 手順 | 時間 |
|---|---|
| 診断（`ports` / `doctor` / `info`） | 1 分 |
| ダンプ（2 回、400 KiB） | 1〜2 分 |
| パッチ | 1 秒 |
| 書き込み | 1〜2 分（`--high-baud` で短縮可） |

## 次に読む

- 書き換えずに済ませたい → [[No-Flash-Alternatives]]
- 失敗した → [[Troubleshooting]]
- 何がどこまで検証済みか → [[Verification]]
