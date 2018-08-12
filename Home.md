# coverageWeb
OpenStreetMap coverage in japan Web server
このリポジトリは OpenStreetMapの日本でのPOI別カバレッジ状況を示すデータです。
 [http://surveyor.mydns.jp/coverage/](http://surveyor.mydns.jp/coverage/)
 
==========
 
# Webサイト [POI別カバレッジ状況](https://yuuhayashi.github.io/coverageWeb) について

 * 本家サイトは[http://surveyor.mydns.jp/coverage/](http://surveyor.mydns.jp/coverage/)ですが、`GitHub Pages`でも見ることができます。  
[GitHub版](https://yuuhayashi.github.io/coverageWeb)のほうがおすすめです。


# Contents

[国土交通省国土政策局「国土数値情報」](http://nlftp.mlit.go.jp/ksj/gmlold/index.html)をもとにhayashiが編集・加工したものです。

* 国土交通省国土政策局「国土数値情報」の各POIの位置情報に対して、OpenStreetMapに対応するPOIが存在するかどうかを調べたものです。
* 調査結果はCSVファイルとして出力されます。
* 「国土数値情報」に対するOpenStreetMapのマッピング率を集計して出力しています。（全国／都道府県別）
* データは定期的に更新されます。更新ごとにブランチを作成して過去のマッピング率を記録しておきます。

## フォルダ構成


# News

* 2018-08-11 SoTM Japan で発表しました。
  [slide PDF](SoTMjp20180810.pdf)

--------

このGitHubのリポジトリは1.0Gbyteを超える予定です。

1.0Gbyteを超えると、このリポジトリを「`yuuhayashi/osmCoverage2018xx`」へリネームし、「`yuuhayashi/osmCoverage`」を新規に作り直す予定です。