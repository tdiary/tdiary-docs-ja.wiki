# 概要
更新通知サーバにpingを送信します。

# 使い方
プラグイン本体の他に、言語リソース（/misc/plugin/ja/ping.rb または /misc/plugin/en/ping.rb）をインストールする必要があります。

ping.rbを選択して使える状態にすると、設定メニューに「更新通知」という項目が増えます。これを選ぶと、更新通知を送るping URLを指定できます。

ping URLは1行にひとつずつ指定することで、複数の更新通知サイトを登録できます。ただし、あまりたくさん登録すると、時間がかかりすぎて日記の更新がタイムアウトしてしまい、すべてのサイトに更新情報を送れなくなる可能性があります。

# 備考
[設定可][セキュア可]

# 更新通知サーバの例
日本語で使える更新通知サーバのping URLです。他にあれば追記してください。

### Myblog
http://ping.myblog.jp
### ココログ
http://ping.cocolog-nifty.com/xmlrpc
### Bloggers.jp
http://ping.bloggers.jp/rpc/
### Bulkfeeds
http://bulkfeeds.net/rpc
### BlogPeople
http://www.blogpeople.net/servlet/weblogUpdates
### goo BLOG
http://blog.goo.ne.jp/XMLRPC
### MyblogList
http://ping.myblog.jp/
### テクノラティ
http://rpc.technorati.jp/rpc/ping
### livedoor Reader
http://rpc.reader.livedoor.com/ping
### twitbackr
http://twitbackr.com
http://blogsearch.google.co.jp/ping/RPC2
http://pingoo.jp/ping/
http://api.my.yahoo.co.jp/RPC2
http://rpc.reader.livedoor.com/ping
http://ping.fc2.com
http://blog-search.net/up.php
