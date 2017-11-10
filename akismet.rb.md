# 概要
http://akismet.com のspam判定サービスを使って、ツッコミやTrackBackのspamを排除する「Akismet spamフィルタ」を設定するためのプラグインです。

# 使い方
## (1) Akismet API keyを取得する
個人利用向けの フリーなAPIキー| http://akismet.com/personal/ を取得する。といっても読めばわかるとおり、 [WordPress.comのアカウント](http://wordpress.com/signup/)を取得するのと同義です。

メールによるconfirmation後、profileの編集画面に「Your API Key」という12桁の文字列が表示されるので、クリップボードにでもコピーしておきましょう。というか、英語がよくわからない人は[[このへん [[khttp://bd.dotted.jp/archives/92/]]を参照すると良いでしょう。

## (2) tDiary上で設定
プラグイン選択で「akismet.rb」を有効にす ると、「セキュリティ」の中に「Akismet spamフィルタ」が追加されるので、設定画面を開きます。(1)で取得したkeyを入力し、 フィルタを有効にしましょう。

なお、Akismetは日本語のコメントをspam扱いしがちという噂もあるので、spamフィルタの設定画面で「spamと判定されたツッコミを非表示にする」としておき、有無を言わさずに捨てられない ようにしておいた方がいいかも知れません

## (3) あとはspamが来るのを待つ

# 備考
[設定可][セキュア可]
