# 概要
モバイル環境での表示を高速化する[AMP](https://www.ampproject.org)に対応するプラグイン

# 使い方

設定画面でamp.rbプラグインを有効にするだけで使えます。

日記の個別ページにて、AMP対応ページへのリンクをheadタグ内に出力します。AMP対応のリンクは、日記URLの末尾に ?plugin=amp というクエリを付与したものになります。

    <link rel="amphtml" href="http://example.com/20170101.html?plugin=amp">

AMP対応ページにアクセスすると、AMP仕様に対応した日記ページを出力します。

# 備考
[設定可][セキュア不可]

# その他

iframeやscriptタグを埋め込んだページはAMP対応できない場合があります。
