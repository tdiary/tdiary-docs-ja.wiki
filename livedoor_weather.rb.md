# 概要
[Weather Hacks - livedoor 天気情報](http://weather.livedoor.com/weather_hacks/)を利用して日記に天気情報を埋め込むプラグイン

# 使い方
インストールしたら、設定画面で天気情報を取得する都市IDを設定してください。日記更新時に天気情報を取得します。
デフォルトでは日記の一日単位上部に天気情報を埋め込みます。

## CSS
    div.lwws {
	  text-align: right;
	  font-size: 0.8em;
    }
上記のように設定すると見やすくなります。

## プラグイン呼び出し
例えば(Wikiスタイルの例)
    ||今日||明日||明後日
    ||{{lwws_today}}||{{lwws_tomorrow}}||{{lwws_dayaftertomorrow}}
と書くと三日分の天気が表で表示されます。
サイドバーなどに使うとかっこいいかもしれません。

## キャッシュファイル
天気情報はxml形式で
    @cache_path/lwws/YYYYMMDD.xml
というファイルに保存しています。
