# 概要
文字の大きさを変化させながら表示するプラグインです。

# 使い方
    <%=gradient('str',first_size,last_size)%>
    str:        文字列
    first_size: 開始文字サイズ(数値、単位pt)
    last_size:  開始文字サイズ(数値、単位pt)

    例: 「こんなこともできます」を10ptから30ptに拡大
    <%=gradient 'こんなこともできます', 10, 30 %>

# 備考
[セキュア可] 

# その他
