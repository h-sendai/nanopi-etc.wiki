# nanopi etc wiki

Friendly Elec製のNanoPi NEO 2およびZeroPiを使う機会があったので
メモをまとめておく。

## メーカー FriendlyElecの情報ページ

- Nanopi NEO2 http://wiki.friendlyarm.com/wiki/index.php/NanoPi_NEO2
- ZeroPi http://wiki.friendlyarm.com/wiki/index.php/ZeroPi

## セットアップ

それぞれ以下のURLからイメージファイルをダウンロードして展開する。
どちらも"International users please click on"と書かれている
Google Driveから取得した(ダウンロード数制限があるようなので
ダウンロードできなかった場合は翌日もう一度試す)。

- NanoPi NEO 2 http://download.friendlyarm.com/nanopineo2 から NanoPi-NEO2-20191121.7z を取得
- ZeroPi http://download.friendlyarm.com/zeropi から ZeroPi-20191113.7z を取得

7zipファイルの展開は、libarchiveに入っているbsdtarを使うと
tarインターフェイスで展開することができる。libarchiveパッケージは
CentOS 7/8ならそれぞれのリポジトリにある。

展開してでてきたイメージファイルをSDカードに書く。
pvコマンドがあるとddコマンドで書くときに進捗状況を表示することが
できる。pvコマンドはCentOS 8ならCentOS 8のリポジトリから、
CentOS 7ならEPELからダウンロードできる。

使用したイメージファイル名は以下のとおり:

- NanoPi nanopi-neo2_sd_friendlycore-xenial_4.14_arm64_20191018.img
- ZeroPi zeropi_sd_friendlycore-xenial_4.14_armhf_20191018.img

pv file.img | dd で書いてみる:

    root# pv zeropi_sd_friendlycore-xenial_4.14_armhf_20191018.img | dd of=/dev/M iflag=fullblock oflag=direct
    232MiB 0:00:22 [10.3MiB/s] [==>                                ]  9% ETA 0:03:23

## ログイン

シリアル4ピンに115200 bpsが出ているのでシリアルUSB変換器をさしてPCに接続すると
/dev/ttyUSB0を経由してログインできる。ログイン名: pi、パスワード: piに
なっている。

    # screen /dev/ttyUSB0 115200
    screenでなくてもその他cu, kermit, minicomなどでも可

