# 概要
[iddy.jp](http://iddy.jp/)を使ったプロフィールを表示するプラグイン。現在表示されるのは顔写真と名前のみ。iddy.jpのマイページへのリンクが生成される。

名前には、以下のルールが使われる:

* 本名を公開していれば本名
* 本名が未公開なら読み(ローマ字)
* 読みも未公開ならiddyのアカウント

メールアドレスを公開している場合には:

* サブメールアドレスがあればそれを
* なければメールアドレスを

を表示する。

# 使い方
サイドバーなどで以下のように指定する。

    <%=iddy 'iddyのアカウント'%>

# 備考
[セキュア不可]

# その他
append-css.rbなどを使って、以下のようなスタイルシートを設定するのが吉でしょう。

    div.iddy { text-align: center; }
    div.iddy img { border-width: 0px; }
    div.iddy span { display: block; }
    div.iddy span.iddy-mail { font-size: 80%; }
    span.iddy-powered { font-size: 50%; color: #888; }
