# Troubleshooting — 症状別の対処

[[Home]] に戻る

まずは `m241 doctor` を実行してください。環境・ポート・純正パッケージ・
プロファイルを一通りチェックし、次にやるべきコマンドを表示します。

```bash
m241 doctor
m241 doctor --json
m241 doctor --simulate          # 実機なしでインストールの健全性を確認
```

---

## 環境・インストール

### `ModuleNotFoundError: No module named 'serial'`

`pyserial` が入っていないか、違うインタプリタで実行しています。

```bash
python -m pip install pyserial
# または venv 内で
pip install -e ".[dev]"
```

パッケージ名は `pyserial`、import 名は `serial` です。

### `m241: command not found`

venv の `Scripts/`（Windows）または `bin/`（POSIX）に PATH が通っていません。
venv を activate するか、次のように実行してください。

```bash
python -m m241 --help
```

### `ruff` / `pytest` が Python 3.9 で文句を言う

このプロジェクトは **Python 3.10 以上** が必要です（`X | Y` 型構文を実行時に使うため）。

---

## シリアルポートが見つからない

1. ケーブルは挿さっていますか？ ハブを避けて直挿ししてください
2. Windows: CP210x ドライバを入れる。デバイスマネージャの「ポート (COM & LPT)」を確認
3. Linux: 挿した直後に `dmesg | tail` で `cp210x` と `ttyUSB0` が出るか
4. macOS: `ls /dev/*usb*` で `/dev/tty.usbserial-*` が見えるか
5. **M-241 の電源は入っていますか？** ブリッジチップは USB 給電で動きますが、
   GPS は電源が入っていないと応答しません

### `auto` がポートを選んでくれない

`auto` は候補が **1 つだけ** のときに選びます。複数ある場合は明示してください。

```bash
m241 dump COM5 -o backup/stock.bin
m241 dump /dev/ttyUSB0 -o backup/stock.bin
```

### `PermissionError` / `Access is denied` / `Resource busy`

他のソフトがポートを掴んでいます。

**Windows**: 純正ユーティリティ、シリアルモニタ、Arduino IDE、PuTTY などを閉じる

**Linux**:

```bash
sudo lsof /dev/ttyUSB0
sudo fuser -v /dev/ttyUSB0
groups | grep dialout   # 入っていなければ追加
sudo usermod -aG dialout "$USER"
```

**macOS**:

```bash
lsof /dev/tty.usbserial-0001
```

---

## BootROM の同期に失敗する

### `timeout @ BOOT_ROM_START_CMD1 (no 0x5f)`

チップが `0xA0` に応答していません。可能性の高い順に:

1. **デバイスが BootROM を待つ状態にない** — USB を抜き、電池を 2 秒抜いて、
   電源を入れてから再試行
2. **違うポートを掴んでいる**
3. **他のソフトがポートを開いている**
4. **RTS/DTR リセットが効かないケーブル** — 旧方式を試す

   ```bash
   m241 dump auto --pmtk180 -o backup/stock.bin
   ```

5. **NMEA のボーレート違い**

   ```bash
   m241 dump auto --nmea-baud 38400 -o backup/stock.bin
   ```

6. **USB ハブ経由** — 直挿しする

### `unexpected response @ BOOT_ROM_START_CMD2/CMD3/CMD4`

同期は進んだが途中で外れました。デバイスがリセットされた、ケーブルが不安定、
OS がポートをスキャンしている（Linux の ModemManager 等）のが典型です。

### すでに BootROM にいる

```bash
m241 dump auto --assume-brom -o backup/stock.bin
```

---

## ダンプ

### `firmware size from header is invalid (0x0)`

チップは応答しているが、フラッシュがそこに見えていません。
**`--base-addr` が違う**可能性が高いです。

```bash
m241 dump auto --base-addr 0x20000000 -o backup/stock.bin   # 既定
m241 dump auto --base-addr 0x0 -o backup/stock.bin          # リニアビュー
```

### `read32 checksum mismatch`

チップがまだ処理中でした。`dump` は自動リトライしますが、
続く場合は読み取りサイズを下げるか `--no-swap` を試してください。

```bash
m241 dump auto --no-swap -o backup/stock.bin
```

### 2 回のダンプが一致しない

**書き込んではいけません。** 読み取りが不安定なまま書くと危険です。
ケーブル・USB 給電・ポートを変えて再試行してください。

### `FirmwareProfileError: no supported profile matches`

ダンプが V1.11/V1.12/V1.13 の純正イメージに一致しません。

- ダンプが壊れている（2 回取って比較）
- 未登録のバリエーション（ヘッダ情報を添えて issue を立ててください）
- すでにパッチ済み（`m241 doctor` が「already patched」と言います）

**未知のイメージに `--profile` で強制しないでください。**

---

## パッチ

### `FirmwareError: already patched`

`0x402F4` のエポック定数がすでに `935280000` です。パッチ済みイメージを
パッチしようとしています。元のダンプを使ってください。

### `--dry-run` でオフセットが合わないと言われる

プロファイル表が知らないバージョンです。**強制しないでください。**
検証済みは V1.12 と V1.13 の 2 つだけです。

---

## 書き込み（フラッシュ）

### `DA SYNC byte 0xc0 not found`

DA が起動していません。

- DA が間違ったバイトオーダーで書かれた（本ツールは常に `byte_swap=True`）
- ロードアドレスが違う（`0x00100800` でなければならない。
  `0x00100000` は BootROM のスタックで、書くと即死します）
- DA ファイルが違う（`DA_v3.8.4.bin` を使う）

### `unsupported DA version: 0x....`

`MTK_AllInOne_DA_*.bin` を使っていませんか。Holux の DA v3.8 を使ってください。

### 書き込み途中で止まった

**デバイスの状態は不定です。電源を入れ直さず**、元のダンプを書き戻してください。

```bash
m241 flash auto --da vendor/DA_v3.8.4.bin \
    --fw backup/m241_stock.bin --backup backup/m241_stock.bin
```

### `--high-baud` で失敗する

付けないでください。高速化は最適化であって必須ではありません。

### 書き込み後にデバイスが起動しない

電池を抜き差しして USB を挿し、**電源を入れずに** ダンプを試してください。

```bash
m241 dump auto --assume-brom -o probe.bin
```

MT3318 の BootROM はマスク ROM にあるので、フラッシュが壊れても
電源再投入で復帰することが多いです。ポートすら現れない場合は
ハードブリックです（`DISCLAIMER.md` 参照）。

---

## ログ

### レコード長がおかしい／座標がゴミになる

プロファイルを強制していませんか。パーサに任せてください。

```bash
m241 logs info data.bin     # ビットマスクと計算されたレコード長を表示
```

`--firmware` は容量見積もりにしか影響しません。レコード長は常に
ブロックヘッダのビットマスクから決まります。

### ポイント数がカタログより少ない

正常です。130,048 は 16 バイト記録のときの数字で、
V1.13（20 バイト記録）は 2 MiB で 104,038 です。→ [[Firmware-V112-vs-V113]]

### 日付が全部 2006 年になる

それがこのプロジェクトの対象バグです。ファームを直すか、
エクスポート時に補正してください。

```bash
m241 logs read data.bin --format gpx --utc-offset-days 7168 -o fixed.gpx
```

---

## NMEA

### `m241 nmea repair` が何も変えない

自動モードは「古い日付のときだけ」補正します。すでに正しいなら意図通りです。
強制するには `--offset-days 7168` を明示してください。

### プロキシに地図アプリが繋がらない

- シリアルポートを開けるのは 1 プロセスだけです。プロキシが占有します。
  アプリは **TCP**（`127.0.0.1:10110`）に向けてください
- ポート名とボーレート（既定 38400）を確認
- Windows ファイアウォールが最初のバインドで警告を出すことがあります

---

## その他

### テストが Windows だけで落ちる

パスの扱いの問題です（このプロジェクトでは `pathlib` を徹底しています）。
テスト名を添えて報告してください。

### 実機なしで動かしたい

```bash
m241 selftest
m241 doctor --simulate
```

## 次に読む

- すぐ使える一問一答 → [[FAQ]]
- 何が検証済みか → [[Verification]]
