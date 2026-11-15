# 写真のジオタグ付け

[[Home]] に戻る

M-241 は「どこにいたか」を記録し、カメラは「いつ撮ったか」を記録します。
この2つを時刻で突き合わせると、写真に GPS 座標を書き込めます。

このページはワークフロー全体の説明です。サードパーティの Python パッケージは
不要で、ツールキットがログと写真の EXIF を直接読み、**exiftool の引数ファイル**
を出力します。

## 0. 前提

| 必要なもの | 理由 |
|---|---|
| `m241` のインストール | ワークフロー全体 |
| **ファームの WNRO パッチ** | 無いと全時刻が19.6年ずれ、写真と一致しません |
| [exiftool](https://exiftool.org/) | 座標を写真に書き込む（CSV/JSON 出力だけなら不要） |
| カメラの時計が正確 | カメラの時計がずれると全写真がずれます |

ファームのパッチが最重要です。パッチ前は 2026年のトラックが `2007-04-01` として
記録されるため、どんな写真とも一致しません。`m241 info` と NMEA の `$GPRMC` の
日付が今日であることを確認してください。

## 1. トラックを記録する

本体で `Setting → Log record → By Time` を選び、間隔を設定します。既定は1秒で、
徒歩なら5秒でも十分です。

屋外で測位が取れるまで待ちます。OLED に衛星数が表示されます。

## 2. ログをダウンロードする

```bash
m241 logs download COM3 -o track.bin
```

```
port     : COM3
output   : track.bin
bytes    : 212860
reported : 212860
next     : m241 logs read track.bin --format gpx -o track.gpx
```

`logs download` は通常の NMEA ポート越しに PMTK182 で読み出します。転送中は
ログ記録を一時停止し、終わったら再開するので、デバイスは記録を続けます。

| オプション | 用途 |
|---|---|
| `--chunk 0x800` | 1回の読み出しバイト数（実機は2048以上を受付） |
| `--length N` | デバイス申告より少なく読む |
| `--force` | 既存ファイルを上書き |
| `--nmea-baud 38400` | ポート速度を変えた場合 |

## 3. 取得内容を確認する

```bash
m241 logs info track.bin
```

```
blocks        : 4
record length : 16 bytes
records       : 10399
crc errors    : 0
first utc     : 2024-08-01T23:20:01Z
last utc      : 2024-10-23T17:44:55Z
```

確認する点は2つ:

- **`crc errors` が 0** であること。0 以外なら転送が途切れています。再取得してください。
- **日付範囲が妥当**であること。パッチ前に記録したログは約7168日ずれているので、
  手順4で `--shift-days 7168` が必要です。

### 混在ログに注意

パッチをまたぐログには、正しいレコードとずれたレコードが混在します。
`m241 logs info` は全体の範囲を表示し、ブロック単位の要約で切り替わりが分かります。
迷ったらパッチ後に記録し直してください。ファイル全体が整合し、シフト不要になります。

## 4. 写真と突き合わせる

```bash
m241 logs geotag track.bin ~/Pictures/holiday \
    --utc-offset +09:00 \
    -o geotag.args
```

```
wrote exiftool to geotag.args
matched  : 214
skipped  : 3
max gap  : 4.2s
next     : exiftool -@ geotag.args
```

| オプション | 意味 |
|---|---|
| `--utc-offset +09:00` | **カメラのタイムゾーン。** EXIF はゾーン無しのローカル時刻、トラックは UTC。間違えるとその時間分ずれます |
| `--shift-days 7168` | 照合前にトラックへ1024週を加算（未パッチのログ用） |
| `--max-gap 300` | これ以上離れた写真はスキップ |
| `--format exiftool\|csv\|json` | 出力形式（既定 exiftool） |
| `--recursive` | サブディレクトリも対象 |

近くにトラック点が無い写真は、誤った座標を書かずに報告・スキップされます:

```
skipped IMG_4471.jpg: nearest track point is 1840s away (limit 300s)
```

## 5. 座標を書き込む

```bash
exiftool -@ geotag.args
```

引数ファイルは写真ごとにこの形です:

```
-GPSLatitude=35.6812360
-GPSLatitudeRef=N
-GPSLongitude=139.7671250
-GPSLongitudeRef=E
-GPSAltitude=44.12
-GPSAltitudeRef=0
-DateTimeOriginal<EXIF:DateTimeOriginal
IMG_0001.jpg
-execute
```

`-execute` が直前のファイルにタグを適用します（exiftool のバッチ方法）。

確認:

```bash
exiftool -GPSLatitude -GPSLongitude -GPSAltitude IMG_0001.jpg
```

元に戻すには `exiftool -gps:all= IMG_0001.jpg`。

## 6. exiftool を使わない場合

`--format csv` / `--format json` は写真を触らずに対応表だけを出します。
データベースや自作スクリプト向けです。

```bash
m241 logs geotag track.bin photos/ --format csv --utc-offset +09:00
```

```
photo,utc,lat,lon,height_m,gap_seconds
"photos/IMG_0001.jpg",2026-11-15T01:20:31+00:00,35.6812360,139.7671250,44.12,0.0
```

## 7. 地図用の GPX

```bash
m241 logs read track.bin --format gpx -o track.gpx
```

GPX を地図ビューアに渡すか、`exiftool -geotag track.gpx` に渡せば
exiftool 自身の補間でジオタグ付けできます（相互検証に便利）。

`m241 logs read` は `csv` / `nmea` / `kml` / `json` も出力します。

## まとめ（コマンド例）

```bash
# ファームパッチ後に1回
m241 logs download COM3 -o track.bin
m241 logs info track.bin                 # crc errors が 0 であること
m241 logs geotag track.bin ~/Pictures/trip \
    --utc-offset +09:00 --recursive -o geotag.args
exiftool -@ geotag.args
exiftool -GPSLatitude -GPSLongitude ~/Pictures/trip/IMG_0001.jpg
```

## トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| `the device did not answer $PMTK182,2,8` | 電源OFF、ポート違い、他プログラムが占有 | `m241 ports`、シリアルモニタを閉じる |
| `the device refused to stop logging` | `$PMTK182,5` 非対応 | `m241 info` を確認、電源を入れ直す |
| `no reply for $PMTK182,7,...` | 転送中断 | 再試行。デバイスを動かさず電源を保つ |
| 全写真がスキップされる | `--utc-offset` が違う | `+09:00` / `0` / `--shift-days 7168` を試す |
| 日付が19.6年ずれている | パッチ前のログ | `--shift-days 7168`、またはパッチ後に記録し直す |
| `crc errors` が 0 でない | ダウンロード不完全 | `--chunk 0x400` で再取得 |
| 座標が全部同じ | 記録中に測位できていない | 屋外で記録、OLED の衛星数を確認 |
