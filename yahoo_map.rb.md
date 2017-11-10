# 概要
[Yahoo!地図](http://map.yahoo.co.jp/)を埋め込むプラグインです。JavaScriptを利用してスクロール可能な地図を提供します。

# 使い方

## 事前に設定しておくこと

プラグインを使う際には、[Yahoo!デベロッパーID](http://e.developer.yahoo.co.jp/webservices/register_application)の[アプリケーションID](http://help.yahoo.co.jp/help/jp/developer/developer-06.html)を設定しておく必要があります。アプリケーションIDはtDiaryの設定画面のYahoo! Japan Application IDから設定できます。

## 日記本文での使い方

    {{yahoo_map lat, long}}
    {{yahoo_map lat, long, :size => size}}
    {{yahoo_map lat, long, :layer => layer}}
    {{yahoo}_map lat, long, :size => size, :layer => layer}}
    
    lat: 緯度、数値は10進数表記
    long: 経度、数値は10進数表記

緯度経度はYahoo!地図のURLに含まれています。測地系は世界測地系です。Yahoo!地図のURLをそのまま使う場合は気する必要ありません。

以下オプション

    layer: 地図の縮尺。1〜20段階を指定できます。1が広域、20が詳細にあたります。デフォルトは17です。
    size: 地図を表示するサイズ。'small', 'medium', 'large' のいずれかを指定できます。

# その他
任意の場所に設置できますが、実際のスクリプトはヘッダとフッタに展開されます。

# 入手先
[yahoo_map.rb](http://coderepos.org/share/browser/platform/tdiary/plugin/yahoo_map.rb)
