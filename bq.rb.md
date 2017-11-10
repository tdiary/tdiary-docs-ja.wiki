# 概要
blockquoteを使った引用を生成する

# 使い方
## tDiaryスタイル
    <%=bq <<QUOTE, 'Wikiと掲示板の融合','http://www.csl.sony.co.jp/person/masui/UnixMagazine/'
    Wikiの利点
    -誰でもどこからでも議論に加われる。
    -簡単にWebページを作れる
    -1人で使う場合もそれなりに便利である。
    QUOTE
    %>

    <%=bq <<QUOTE, 'title', 'url'
    src
    QUOTE
    %>
* src:   引用するテキスト
* title: 引用元のタイトル
* url:   引用元のURL

## Wikiスタイル
    {{bq 'src','title','url'}}


# 備考
[セキュア可]

# その他
引用元タイトルをうまく表示するには、スタイルシートでp.sourceを定義する必要があります。

CSSの記述例:

    p.source {
     margin-top: 0.3em;
     text-align: right;
     font-size: 0.9em;
    }
