# Platform Setup — Windows / Linux / macOS

[[Home]] に戻る

ツール本体は Pure Python です。OS 固有なのは **シリアルポートの見え方** と
**ドライバ／権限** だけです。

---

## 共通

```bash
python -m venv .venv
# Windows:      .venv\Scripts\activate
# Linux/macOS:  source .venv/bin/activate
pip install -e ".[dev]"
```

確認:

```bash
m241 doctor --simulate
m241 selftest
```

両方 exit 0 なら準備完了です。

---

## Windows 10 / 11

### ドライバ

付属ケーブルは **Silicon Labs CP210x** の USB-UART ブリッジです。
Windows 10/11 は Windows Update から自動で入ることが多いですが、
認識しない場合は純正の `USB Cable Driver(Win10)` パッケージから
`CP210xVCPInstaller_x64.exe`（32bit OS なら x86）を実行してください。

### ポート名

`COM<n>` を使います。

```powershell
m241 ports
m241 dump COM5 -o backup\stock.bin
m241 dump auto -o backup\stock.bin     # CP210x を自動選択
```

`auto` は候補が複数あると推測せず、一覧を出して exit 3 で止まります。

### よくあるエラー

| メッセージ | 原因 | 対処 |
|---|---|---|
| `Access is denied` | 他プロセスがポートを占有 | 純正ユーティリティ・シリアルモニタ・IDE を閉じる |
| `FileNotFoundError: COM5` | COM 番号違い／抜けている | `m241 ports` で再確認 |
| `device reports readiness to read but returned no data` | 読み取り中にリセット | 電源を入れ直して再試行 |
| アンチウイルスにブロックされる | 挙動監視型 AV | venv を除外設定に |

Windows には `dialout` グループや udev ルールはありません。
ポートが存在して他が使っていなければ開けます。

### USB のセレクティブサスペンド

書き込み中にポートが落ちる場合、該当 USB ハブの
「USB セレクティブ サスペンド」を無効にしてください。

---

## Linux

### 権限

```bash
sudo usermod -aG dialout "$USER"
# ログアウト／ログイン（または newgrp dialout）
```

`ls -l /dev/ttyUSB0` が `root:dialout` になっていれば OK です。

### udev ルール（任意・固定名にしたい場合）

```bash
# /etc/udev/rules.d/99-holux-m241.rules
SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", \
    SYMLINK+="ttyM241", MODE="0660", GROUP="dialout"
```

```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
m241 dump /dev/ttyM241 -o backup/stock.bin
```

### ModemManager

デスクトップ環境では ModemManager がポートを探ってリセットすることがあります。
挿した直後に切断される場合は停止するか、除外設定を入れてください。

```bash
sudo systemctl stop ModemManager

# /etc/udev/rules.d/99-holux-ignore.rules
SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ENV{ID_MM_DEVICE_IGNORE}="1"
```

### よくあるエラー

| メッセージ | 原因 | 対処 |
|---|---|---|
| `PermissionError: /dev/ttyUSB0` | `dialout` 未加入 | 上記 `usermod` |
| `device reports readiness to read but returned no data` | ModemManager / brltty | 停止・除外 |
| `/dev/ttyUSB0` が消える | USB の省電力 | latency_timer を変更 |

---

## macOS

最近の macOS（Big Sur 以降、Intel / Apple Silicon とも）は
CP210x のドライバが **不要** です。`/dev/tty.usbserial-*` または
`/dev/cu.usbserial-*` として見えます。

```bash
m241 ports
m241 dump /dev/tty.usbserial-0001 -o backup/stock.bin
```

スクリプトでは **`/dev/cu.*`** を推奨します。`cu` は DCD 待ちでブロックしないため、
DCD を出さない M-241 に向いています。どちらでも動きます。

### よくあるエラー

| メッセージ | 原因 | 対処 |
|---|---|---|
| `[Errno 16] Resource busy` | 他アプリが占有 | シリアルモニタ等を終了、`lsof` で確認 |
| `[Errno 2] No such file` | 抜けている／`cu.*` 側に出ている | `ls /dev/*usbserial*` |
| `[Errno 6] Device not configured` | ハブ経由の不安定さ | Mac 直挿し |
| ポートが現れない | 古い第三者の CP210x ドライバ | アンインストールして標準ドライバを使う |

---

## WSL2 / Docker / VM

シリアルのパススルーは可能ですが不安定で、失敗したときの被害が大きいです。

- **WSL2**: `usbipd-win` で CP210x をアタッチしてから `/dev/ttyUSB0`
- **Docker**: `--device /dev/ttyUSB0`（Linux ホストのみ）
- **VM**: USB パススルー。書き込み中はスリープ無効

`m241 doctor` は WSL / コンテナを検出すると警告を出します
（BootROM の同期はタイミングに敏感なため）。

---

## ボーレート

| 段階 | ボーレート |
|---|---|
| NMEA（デバイス既定） | 38400 |
| BootROM | 115200（これ以上は不可） |
| DA（任意の高速モード） | 230400 / 460800 / 912600（`--high-baud`） |

`--high-baud` は 400 KiB の書き込みを大幅に短縮しますが、
ケーブルが微妙だと途中で失敗します。最初は付けずに、
慣れてから `--high-baud 460800` を試してください。

---

## ポートは見えるが同期しないとき

1. M-241 を電源入れ直し（電池を 2 秒抜く）
2. デバイスが **オン** になっているか、純正アプリのダウンロードモードに
   入っていないか確認
3. 旧方式: `--pmtk180`（38400 で `$PMTK180*3B` を送る）
4. すでに BootROM にいる場合: `--assume-brom`
5. 別の USB ポート（ハブを避ける）

## 次に読む

- 実際の手順 → [[Dump-Patch-Flash]]
- 困ったとき → [[Troubleshooting]]
