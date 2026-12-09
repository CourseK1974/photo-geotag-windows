# Photo Geotag Editor（写真に位置情報を書き込む）

写真に、**地図で選んだ場所の緯度・経度**（Exif の位置情報）を書き込む Windows アプリです。
デジカメの写真や、位置情報を付けずに撮った iPhone の写真に、あとから撮影場所を入れられます。

## ダウンロード
**[最新版のダウンロード（Releases）](https://github.com/CourseK1974/photo-geotag-windows/releases/latest)** から `PhotoGeotagEditor_…zip` をダウンロードし、展開してから中の `Photo Geotag Editor.exe` を起動します。
インストールは要りません。フォルダごと USB メモリに入れて持ち運ぶこともできます。
使い方は、ZIP の中の「マニュアル.html」（画面の画像付き）を見てください。

iPhone で使う版（Safari で動く Web アプリ、JPEG・PNG）は [こちら](https://coursek1974.github.io/photo-geotag/)（[使い方](https://coursek1974.github.io/photo-geotag/manual.html)）です。

## できること
- 地図（OpenStreetMap／地理院地図／地理院の写真）をクリックして場所を指定し、選んだ写真にまとめて書き込みます。
- Google マップでコピーした座標や、Google マップの URL を貼り付けて場所を指定することもできます。
- **元の写真は変わりません。** 書き込んだ写真は、写真のあるフォルダの「Exif書き込み済み」フォルダに作ります。
- 画像を圧縮し直さないので、画質は落ちません。
- 対応形式：JPEG／PNG／TIFF／HEIC・HEIF／主なカメラの RAW（Sony・Canon・Nikon・FUJIFILM・OLYMPUS・Panasonic・PENTAX など）。
  RAW は、写真の横に .xmp ファイルとして書くこともできます。一部の DNG と、ソニーの SRF には直接書き込めません（.xmp なら書けます）。

## 動く環境
- 64 ビット版の Windows 10 / 11
- 地図の表示にはインターネットへの接続が必要です。
- HEIC・HEIF のプレビュー表示には、Windows の機能を使います。表示されない時は、Microsoft Store から次の 2 つを入れてください（「HEVC ビデオ拡張機能」は PC によっては有料です）。プレビューが出なくても、位置情報の書き込みはできます。
  - [HEIF 画像拡張機能](https://apps.microsoft.com/detail/9PMMSR1CGPWG)
  - [HEVC ビデオ拡張機能](https://apps.microsoft.com/detail/9NMZLZ57R3T7)

## 写真と通信について
- 写真をインターネットに送ることはありません。
- 地図の画像は、地図の配布元（OpenStreetMap Foundation／国土地理院）から読み込みます。そのため、表示している地図の範囲は配布元に伝わります。
- 読み込んだ地図の画像は、PC の `%LOCALAPPDATA%\PhotoGeotagEditor\tiles` に、配布元が指定する期間だけ保存します。

## 初めて起動する時
- 「Windows によって PC が保護されました」と出た時は、「詳細情報」→「実行」で起動できます（このアプリには電子署名がないためです）。
- ダウンロードした ZIP は、展開する前に右クリック →「プロパティ」→「許可する」にチェックを入れると、警告が出にくくなります。

## 利用条件
- 無料で使えます（個人・仕事を問わず使えます）。
- 無断での再配布（ほかのサイトへの転載や、配布物に含めることなど）はご遠慮ください。ほかの方に紹介する時は、このページを紹介してください。
- 無保証です。くわしくは [利用条件](利用条件.md) を見てください。
- 位置情報の書き込みには [ExifTool](https://exiftool.org/)（Phil Harvey 作）を使っています。このアプリが使っているオープンソースの部品とそのライセンスは、ZIP の中の「ライセンス」フォルダにあります。

## 地図の出典
- © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors
- 出典：国土地理院（[地理院タイル一覧](https://maps.gsi.go.jp/development/ichiran.html)）。地理院の写真は、縮小した時に衛星画像（Landsat8 など）を含みます。アプリの地図の右下に、表示中の地図の出典を表示します。

## ご意見・不具合
[Issues](https://github.com/CourseK1974/photo-geotag-windows/issues) からお知らせください。

作者：あきやま こういち
