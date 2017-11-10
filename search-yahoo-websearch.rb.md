# 概要
[Yahoo!デベロッパーネットワークのウェブ検索API](http://developer.yahoo.co.jp/webapi/search/websearch/v2/websearch.html)を使った検索プラグインです(検索プラグインはtDiary 3.0からのサポート)。

# 使い方
search-yahoo-websearch.rbを有効にし、tdiary.confに以下のオプションを設定する。AppIdは[Yahoo!デベロッパーネットワーク](https://e.developer.yahoo.co.jp/webservices/register_application)で作成できる。

    @options['search-yahoo-websearch.appid'] = 'あなたのAppId'
    @options['search-yahoo-websearch.premium'] = アップグレード版を利用する場合はtrueを指定する

# 備考
ウェブ検索APIには[通常版](http://developer.yahoo.co.jp/webapi/search/websearch/v2/websearch.html)と[アップグレード版](http://developer.yahoo.co.jp/webapi/search/premium.html)が存在します。利用される際には、利用条件を確認してください．
