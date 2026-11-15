# Contributing — コントリビュートのしかた

[[Home]] に戻る

このプロジェクトは「生産終了した機器を使い続ける」ために存在しています。
最も価値のある貢献は **実機レポート** と **新しいファームプロファイル** です。

---

## クイックスタート

```bash
git clone https://github.com/haruki0420/holux-m241-wnro-toolkit.git
cd holux-m241-wnro-toolkit
python -m venv .venv
# Windows:      .venv\Scripts\activate
# Linux/macOS:  source .venv/bin/activate
pip install -e ".[dev]"

pytest -q
ruff check src tests tools scripts
```

テストは **実機なしで全部通ります**（`m241.protocol.simulator` のおかげ）。
実機ポートを開こうとするテストがあったら、それはバグです。

---

## 歓迎する貢献

### 1. ファームプロファイルの追加

プロファイルとは「1 つのファームイメージについての実測値のセット」です。

```python
FirmwareProfile(
    name="v1.11",
    display_name="Holux M-241 firmware V1.11",
    sha256=("...",),
    sizes=(406000,),
    version="V1.11",
    version_offset=0x59B00,
    epoch_offset=0x402F4,
    epoch_constant=315964800,
    log_record_bytes=16,
)
```

追加手順:

```bash
# 1. ダンプを 2 回取ってハッシュ一致を確認
m241 dump auto -o backup/mine.bin

# 2. アナライザで何が見えるか確認（proprietary のバイトは出力されない）
python tools/re/analyze_firmware.py backup/mine.bin

# 3. パッチで何が変わるか確認（実際には書かない）
python tools/re/analyze_firmware.py --plan backup/mine.bin
```

この出力（ハッシュとオフセットだけ。ファームのバイト列は含みません）を添えて
issue を立ててください。パッチまで作れる方は、
プロファイル追加 + SHA256 を検証するテスト + PR までお願いします。

**ファームイメージ・ダンプ・`brom.dll`・`DA_v3.8.4.bin`・純正 exe は
絶対にコミットしないでください。** `.gitignore` が主要なものは弾きますが、
無理に回避しないでください。

### 2. 実機レポート

コードはシミュレータと、原著者が実機検証した個体で動くことが分かっています。
他の組み合わせでの確認は非常に価値があります。

| レポート | 状況 |
|---|---|
| Windows 10/11 + CP210x + V1.13 | 募集中 |
| Linux（任意ディストリ） + V1.13 | 募集中 |
| macOS 14/15 + Apple Silicon | 募集中 |
| 4 MiB 機 | 募集中 |
| GR-245 系 | 募集中 |
| V1.11 以前 | 募集中 |

貼ってほしいもの（いずれも安全・バイナリを含まない）:

```
m241 doctor --json
m241 ports --json
m241 patch --dry-run --json
```

### 3. ログサンプル

テストには **合成ダンプ** の方がありがたいです。実ログを提供する場合は
座標を除去してください（リポジトリの `tests/fixtures/README.md` に手順あり）。
実ログにはあなたの移動履歴が入っています。

### 4. ドキュメント

`docs/ja/` は未完成です。`01-protocol.md`、`02-log-format.md`、
`06-troubleshooting.md` の日本語訳は本当に助かります。

---

## コード規約

- **Python 3.10+**、`from __future__ import annotations` を各ファイルに
- 公開関数・クラスに型ヒントと docstring
- `ruff check` が通ること（`E,F,W,I,UP,B,SIM`、行長 100）
- テストは `tests/test_<module>.py` に置き、`tmp_path` を使い、
  ネットワークと実機を使わない
- `m241/protocol/` の外ではトップレベル `import serial` をしない。
  それ以外のコマンドは pyserial がない環境でも動くこと
- 公開 API を変えたら `docs/ARCHITECTURE.md` を同じコミットで更新
- CLI の挙動を変えたら `docs/07-cli-spec.md` と `tests/test_cli.py` を更新

## コミット / PR

- 1 コミット 1 論理変更、命令形の件名
- issue を参照（`Fixes #12`）
- `CHANGELOG.md` の "Unreleased" に追記
- CI が 3 OS で緑であること。プラットフォーム固有で無関係な失敗なら PR で説明を

## レビュアー向けの安全ルール

`m241/protocol/da.py`、`m241/firmware/patcher.py`、`flash` 経路を触る PR は
特に厳しく見ます。これらは機器を文鎮化しうるコードです。要件:

- 実機検証レポートなしに **DA のロードアドレス（`0x00100800`）** や
  **WNRO オフセット（`0x402F4`）** を変えない
- エポック修正は **1 回の 4 バイトストア** のままであること
- `tests/test_firmware_patcher.py` の「変化するオフセット」の assert を
  緩めないこと

## ライセンス

貢献は MIT ライセンスで受け入れます（`LICENSE` 参照）。
PR を出す時点で、自分が書いたコードであるか互換ライセンスであること、
proprietary なベンダーコードを含まないことを確認したものとみなします。

## 次に読む

- 何が検証済みか → [[Verification]]
- オフセットの根拠 → [[Firmware-Offsets]]
