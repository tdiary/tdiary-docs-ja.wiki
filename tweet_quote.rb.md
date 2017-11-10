# 概要
日記に Twitter のツイートを埋め込むプラグインです。

# 設定
このプラグインは Twitter API v1.1 を利用しているため，あらかじめ以下の設定値を取得する必要があります．

* Consumer key
* Consumer secret
* Access token
* Access token secret

これらの項目は以下の URL から作成し取得できます．

* https://dev.twitter.com/apps/new

必要な項目を入力し，アプリケーションを作成したら，アプリケーションの説明画面で，上記の 4 項目を取得できます．

それぞれ tDiary の設定画面に入力することで，プラグインを有効にできます．

# 使い方
    <%=tweet_quote '<tweet_id>')%>

# 備考
設定可
