# Architecture — モジュール構成とプロトコル概要

[[Home]] に戻る

## パッケージ構成

```
src/m241/
  __init__.py       バージョン
  __main__.py       python -m m241
  errors.py         例外階層（M241Error を基底に）
  cli.py            argparse による CLI 本体
  protocol/
    ports.py        シリアルポート探索・OS 別ヒント
    brom.py         MTK BootROM クライアント（read/write/jump/sync）
    da.py           Download Agent ドライバ（0xD2/0xD3/0xD5/0xD9）
    simulator.py    実機なしで全経路をテストするための MT3318 シミュレータ
  firmware/
    image.py        ファームイメージの解析（ヘッダ・バージョン・定数位置）
    profiles.py     V1.12 / V1.13 のプロファイル（ハッシュ・オフセット）
    patcher.py      パッチ計画の生成・適用・検証
  logfile/
    record.py       レコード構造・ビットマスク・デコード
    reader.py       64 KiB ブロックを跨ぐダンプ解析
    capacity.py     容量計算
    export.py       GPX / CSV / NMEA / KML / JSON
  nmea/
    sentence.py     NMEA センテンス解析・チェックサム
    repair.py       WNRO 日付補正
    proxy.py        リアルタイム TCP プロキシ
  data/
    firmware_profiles.json   同梱プロファイル（ハッシュとオフセットのみ）
    vendor_drop.json         純正パッケージのマニフェスト（ハッシュのみ）
scripts/            元記事の dump/patch/flash 手順をそのまま使える互換シム
tools/              解析・検証用（実機不要）
tests/              合成データと擬似デバイスだけで完結
```

## 依存関係

```
cli ──┬── protocol (ports, brom, da, simulator)
      ├── firmware (image, profiles, patcher)
      ├── logfile  (record, reader, capacity, export)
      └── nmea     (sentence, repair, proxy)

firmware ──> errors
logfile  ──> errors
nmea     ──> errors
protocol ──> errors
```

- 実行時依存は **`pyserial` のみ**（`m241.protocol` の中だけで遅延 import）
- `patch` / `logs` / `nmea repair` は pyserial なしでも動きます
- 純 Python、コンパイルなし、OS 固有バイナリなし

## MTK BootROM プロトコル（概要）

### 通常モード

| 項目 | 値 |
|---|---|
| ボーレート | 38400 8N1（M-241 既定） |
| NMEA | `$GP…` 文、1 Hz |
| PMTK | `$PMTK<cmd>,<args>*<XOR チェックサム>\r\n` |

使用するコマンド:

| コマンド | 意味 | 応答 |
|---|---|---|
| `$PMTK000*32` | no-op / 生存確認 | `$PMTK001,0,3*30` |
| `$PMTK605*31` | リリース要求 | `$PMTK705,<release>,<build>,<model>,<sdk>*hh` |
| `$PMTK180*3B` | BootROM へ移行 | （NMEA 停止） |

### BootROM への入り方

```
host: 0xA0 ... 0xA0   （応答が来るまで最大 10 秒）
chip: 0x5F
host: 0x0A   chip: 0xF5
host: 0x50   chip: 0xAF
host: 0x05   chip: 0xFA
```

2 通りあります。

- **AutoBoot（既定・推奨）**: RTS+DTR をパルスしてチップをリセット。
  BootROM が自分で `0xA0` を待ち受ける
- **レガシー（MT3301 方式）**: 現在の NMEA ボーレートで `$PMTK180*3B` を送る。
  `--pmtk180` で選択

### BootROM コマンド（すべてビッグエンディアン）

| Opcode | 名前 | 引数 | 応答 |
|---|---|---|---|
| `0xA1` | WRITE16 | addr(BE32), 長さ(BE32), データ | データのエコー |
| `0xA2` | READ16 | addr(BE32), 長さ(BE32) | データ + XOR16 |
| `0xA4` | CHECKSUM | addr(BE32), 長さ(BE32) | XOR16 |

**読み出しにチェックサムのトレーラは付きません。** `0xA2`/`0xAF` は
エコー + データだけを返し、チェックサムは別コマンド `0xA4` です。
トレーラを2バイト読むと以降のフレームが1バイトずつずれます。

**書き込みのエコーは1バイト遅れます。** N バイト送った時点で読めるのは
N-1 バイトだけで、最後の1バイトのエコーは何も後続がないため永久に来ません。
`write16` は「送った内容の末尾1バイトを除いたもの」と累積エコーを比較します。

**`0xD3` の応答は2バイトです。** ACK (`0x5A`) の直後にステータスバイト
(`0x00` = 成功) が続きます。ACK だけ読むとステータスがバッファに残り、
次の `0xD5` が必ずタイムアウトします。
| `0xA8` | JUMP | addr(BE32) | 制御移行 |
| `0xAF` | READ32 | addr(BE32), 長さ(BE32) | データ + XOR16 |

**WRITE16 のバイト順** が最大の罠です。ワイヤ上は 16bit ペアで
バイトスワップした形で送る必要があり、`byte_swap=True` が必須です。
これを間違えると DA が起動しません。

### メモリマップ（MT3318）

| 範囲 | 内容 |
|---|---|
| `0x000000`–`0x00FFFF` | Bootloader |
| `0x100000`–`0x1007FF` | **BootROM のスタック／スクラッチ — 書くと即死** |
| `0x100800`–`0x1FFFFF` | RAM。**DA はここ（`0x00100800`）にロード** |
| `0x00200000`+ | SPI フラッシュ（メインファームは `0x00200000`） |
| `0x80000000`+ | レジスタ（触ると落ちる） |
| `0xA0000000`+ | MT3318 マスク ROM |

`m241 dump` は既定で `0x00200000` から読みます。実機で `0x20000000` を読むと `42 20 02 02`（未マップ）が返ります。
`m241 flash --start-addr 0x0` は DA のリニアビューに書きます（元記事と同じ）。

## Download Agent

`JUMP 0x00100800` 後、DA は 20 バイトの情報レポートを返します
（最初の `0xC0` まで読み飛ばす）:

```
struct DA_INFO {
    uint8_t  sync_char;              // 0xC0
    uint16_t da_version;             // DA v3.8 は 0x0308
    uint8_t  flash_device_id;        // 0xFF = 非対応
    uint32_t flash_size;             // バイト数
    uint16_t flash_manufacturer_code;
    uint16_t flash_device_code;
    uint16_t flash_ext_device_code1;
    uint16_t flash_ext_device_code2;
    uint32_t ext_sram_size;
};   // packed, big-endian, ">BHBLHHHHL" = 20 bytes
```

### 書き込みシーケンス

1. `D3` で書き込み範囲をセット → ACK
2. `D5` + パケット長 → ACK ×2
3. 256 バイトごとに: パケット送信 → バイト和を BE16 で送信 → `0x69` (CONT) 待ち
4. 最後に ACK ×2

消去は DA が範囲設定時に暗黙に行います。

### よくある失敗

| 症状 | 原因 |
|---|---|
| `timeout @ BOOT_ROM_START_CMD1` | BootROM に入っていない／ポート違い |
| DA の情報が来ない | バイトオーダーかロードアドレスの誤り |
| `DA SYNC mismatch` / version 違い | Holux の DA ではない |
| `read32` が途中で切れる | チップがまだビジー（自動リトライあり） |

詳細な実装メモ: リポジトリの `docs/01-protocol.md` と
`docs/protocol-notes.md`。

## ログ形式（概要）

64 KiB ブロック単位。先頭 `0x200` バイトがヘッダ、末尾は `0xFF` パディング。

```
+---------------------------- 0x10000 ----------------------------+
| 0x200 ヘッダ | レコード ... | 0xFF パディング                     |
+------------------------------------------------------------------+
```

M-241 固有のクセ:

1. 緯度・経度は **4 バイト float**（一般 MTK は 8 バイト double）
2. 高度は **3 バイト**（u24 を float として解釈）
3. チェックサムは **1 バイト、`'*'` なし**
4. info レコード（`0xAA...` / `HOLUXGR241LOGGER`）は記録途中でビットマスクを更新

詳細: [[Firmware-V112-vs-V113]] と [[Logs-Guide]]、
リポジトリの `docs/02-log-format.md`。

## 設計上の約束

- パスは常に `pathlib.Path`
- ハードウェア系モジュールの外では `import serial` しない
- 破壊的操作は必ず明示的な確認を挟む
- 未知のイメージは推測せず拒否する
- すべてのテストが実機なしで完結する

## 次に読む

- オフセットの根拠 → [[Firmware-Offsets]]
- 検証状況 → [[Verification]]
- 貢献のしかた → [[Contributing]]
