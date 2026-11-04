# XMLAPP

法務省地図XMLの市町村ZIPをMicrosoft Access上で検索・表示し、SIMA／DXF／GeoJSON／KMLへ出力するWindows向けアプリです。

## ダウンロード

**[XMLAPP v1.3 期限付きテスト版（64bit）](https://github.com/chosashi-tsurumi/xmlapp/releases/tag/v1.3)**

[XMLAPP-v1.3-trial.zip](https://github.com/chosashi-tsurumi/xmlapp/releases/download/v1.3/XMLAPP-v1.3-trial.zip) をダウンロードし、「すべて展開」してください。使用期限は **2026年12月31日** です。

GitHubの「Source code」は配布アプリではありません。このリポジトリには案内文のみを置き、開発用ACCDB・VBAソース・開発一式は公開していません。

## 主な機能と操作

1. クイック検索・Access内蔵データ・GeoPackageからデータソースを選びます。
2. 市町村、大字、丁目・小字、地番を選び、地図を表示します。
3. 地図上で土地・基準点を選択し、出力形式と設定を選んで保存します。

SIMA／DXF／GeoJSON／KML出力、表示枠・指定範囲のSIMA／DXF出力、登記簿PDFを使ったDXFの注記、地図やSIMAからの案内図PDF、SIMAからGeoJSON・KMLへの変換に対応しています。

## 動作環境

- Windows 11 64bitを推奨。更新済みMicrosoft Access 64bitまたはAccess Runtime 64bit、Edge WebView2が必要です。
- [Access Runtimeをダウンロード](https://support.microsoft.com/ja-jp/access/download-and-install-microsoft-365-access-runtime)。このACCDEは32bit Accessには対応していません。
- GeoPackage機能は[QGISをインストール](https://qgis.org/download/)すると付属Pythonを利用できます。クイック検索・Access内蔵データには不要です。
- DXF設定・PDF読取の実行環境は同梱しています。
- 地理院地図背景・案内図にはインターネット接続が必要です。
- FHD、メモリ16GB、空き容量10GB以上、ローカルSSDを推奨します。

## 初回起動

展開した `法務省地図XML_市町村別_v1.3.accde` を開きます。起動がブロックされる場合は、このACCDEの「プロパティ」→「全般」で「許可する」があればチェックして適用してください。「読み取り専用」とは別の項目です。

詳しい手順はZIP内の「配布版_はじめに.txt」「Access版_操作手順.md」を確認してください。更新時は旧版の取込済みファイルに上書きせず、別フォルダーへ展開します。

[XMLデータの取得案内](https://front.geospatial.jp/moj-chizu-xml-readme/moj-chizu-xml-download/) ／ [公式配布ページ](https://chosashi-tsurumi.jp/xmlapp)

## 問い合わせ

不具合の際は、市町村名、地番、操作手順、期待した結果と実際の結果、Windows・Accessのバージョンをお知らせください。

[土地家屋調査士 鶴見事務所](https://chosashi-tsurumi.jp/)

本ツールは法務省その他の行政機関が提供・保証する公式ソフトウェアではありません。表示・出力結果は元資料と照合してください。

Copyright © 2026 土地家屋調査士 鶴見事務所. All rights reserved.
