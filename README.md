# 法務省地図XMLデータベース（XMLAPP）

法務省が公開する地図XMLを使って、地番から対象地を検索し、筆や基準点を地図で確認できるWindows用の無料アプリです。

## ダウンロード

**[最新版のXMLAPP.zipをダウンロード](https://github.com/chosashi-tsurumi/xmlapp/releases/latest/download/XMLAPP.zip)**　[更新内容](https://github.com/chosashi-tsurumi/xmlapp/releases/latest) ／ [SHA-256](https://github.com/chosashi-tsurumi/xmlapp/releases/latest/download/SHA256.txt)

1. XMLAPP.zipを右クリックし、「すべて展開」を選びます。
2. 展開したフォルダーの `XMLAPP.exe` を起動します。操作ガイドは同じフォルダーの `help.html` で読めます。
3. ［取込み］で[地図XMLの市町村ZIP](https://front.geospatial.jp/moj-chizu-xml-readme/moj-chizu-xml-download/)を選びます。地図データのZIPは展開せずに指定できます。

GitHubの「Source code」にはこの案内文だけが入っています。アプリのご利用には **XMLAPP.zip** を選んでください。

## 主な機能

- 市町村DB・GeoPackageへの並列取込み、地番検索、隣接筆の選択
- 筆界点・辺長・座標法面積の表示、距離計測、座標・地図のコピー
- SIMA・DXF・GeoJSON・KML出力、登記簿PDFの内容を確認・修正してDXFに追記
- 地図やSIMAから案内図を作成し、印刷・PDF・PNGで出力

## 動作環境と注意事項

Windows 11（64ビット）、Microsoft Edge WebView2を使用します。地理院地図・航空写真の取得や案内図の住所検索にはインターネット接続が必要です。

本アプリは法務省その他の行政機関が提供・保証する公式ソフトウェアではありません。辺長・面積は登記所備付地図データの座標から算出した参考値です。現地の筆界の位置、実測距離や実測面積を証明するものではありません。

[使い方ガイド](https://chosashi-tsurumi.jp/xmlapp-guide) ／ [公式配布ページ](https://chosashi-tsurumi.jp/xmlapp) ／ [従来のAccess版 1.3](https://github.com/chosashi-tsurumi/xmlapp/releases/tag/v1.3)

Copyright © 2026 土地家屋調査士 鶴見事務所. All rights reserved.
