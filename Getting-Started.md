# Getting Started

[[Home]] に戻る

## 必要なもの

| | |
|---|---|
| ハードウェア | Holux M-241（WNRO バグのある個体）＋ 付属 USB ケーブル（CP210x） |
| PC | Windows 10/11、Linux、macOS のいずれか |
| Python | 3.10 / 3.11 / 3.12 / 3.13 |
| ファイル | `DA_v3.8.4.bin`（純正ロガーユーティリティ同梱）※書き込みに必要 |

ファームの **ダンプだけ** なら `DA_v3.8.4.bin` は不要です。

## インストール

```bash
git clone https://github.com/haruki0420/holux-m241-wnro-toolkit.git
cd holux-m241-wnro-toolkit
python -m venv .venv

# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -e ".[dev]"
m241 --help
```

clone せずに入れる場合:

```bash
pip install "git+https://github.com/haruki0420/holux-m241-wnro-toolkit.git"
```

## 動作確認（実機不要）

```bash
m241 selftest
```

期待される出力:

```
ok    firmware-bootrom: 406620 bytes, sha256 ...
ok    firmware-patch: v1.13 -> V1.14, 3 bytes changed, sha256 ...
ok    firmware-flash: DA 0x0308, flash 2097152 bytes, re-read sha256 ...
ok    log-parse-export: 4 x 20-byte records, csv/gpx/nmea/json exports OK, ...
ok    nmea-repair: 170906 -> 030526, checksum *74 valid
ok    nmea-proxy: 1 line relayed, WNRO date repaired, checksum recomputed

selftest: PASS (6 stages)
```

これは **シミュレータ上で dump → patch → flash → 再読込まで完走** させています。
実機は使いません。「インストールが正しいか」はこれで確認できます。

## 全体像（5 分）

```
1. m241 ports     どのポートが M-241 か調べる
2. m241 info      ファームのバージョン・機種を確認
3. m241 dump      ファームを PC に吸い出す（読み取りのみ・安全）
4. m241 patch     吸い出したファイルの 4 バイトを書き換える（実機は触らない）
5. m241 flash     書き換えたファイルを実機に書き戻す（ここだけ破壊的）
6. m241 logs      ログを吸い出して GPX/CSV などに変換
```

**重要:** 3 で取るバックアップが命綱です。**2 回取ってハッシュが一致することを
確認**してから先に進んでください。

## 最初の 3 コマンド

```bash
m241 ports          # ポート一覧。M-241 候補には * が付く
m241 doctor         # 環境・ポート・プロファイルの健康診断
m241 selftest       # 実機なしの自己テスト
```

この 3 つが通れば準備完了です。次は [[Dump-Patch-Flash]] へ。

## ポートが表示されないとき

[[Platform-Setup]] を見てください。

- Windows: CP210x ドライバが必要な場合があります
- Linux: ユーザーを `dialout` グループに追加
- macOS: 最近の macOS はドライバ不要

## 次に読む

- 何ができるか全部知りたい → [[What-It-Can-Do]]
- 実機を直したい → [[Dump-Patch-Flash]]
- 書き換えずに済ませたい → [[No-Flash-Alternatives]]
