# 概要
最近更新のあったエントリを新しい順に表示します。また、RDF(RSS)ファイルの生成も行います。

BlogKitに付属しています。通常の日記で使ってもあまり意味がありません。

# 使い方
    <%=whatsnew_list max, limit%>
    max:   表示するエントリの数(省略時5)
    limit: エントリタイトルの表示文字数(省略時20)

# 備考
[設定可][セキュア不可]

BlogKitを使っていない通常の日記でRDF(RSS)を生成したい時には、makerss.rbを使いましょう。(output_rdf.rbプラグインはobsoleteです)
