# 概要
Bing APIを使った検索プラグインです(検索プラグインはtDiary 3.0からのサポート)。

# 使い方
search-bing.rbを有効にし、tdiary.confに以下のオプションを設定する。Bing AppIdは[Developer Center](http://www.bing.com/developers/createapp.aspx)で作成できる。

    @options['search-bing.appid'] = 'あなたのAppId'
    @options['search.result_filter'] = 日別ページのURLフィルタ

「@options['search.result_filter']」は、例えば「%r|/\d{8}\.html$|」と指定することで、検索にかかったURLのうち「YYYYMMDD.html」形式のもの(つまり日別ページ)のみを表示させることができる。

# 備考
[セキュア不可] など
