# 概要
ツッコミの数でランキング

# 使い方
    <%= comment_rank(max,'sep','except') %>
### max
最大表示数(未指定時:5)
### sep
セパレータ(未指定時:空白)
### except
無視する名前(いくつもある場合は,で区切って並べる)

    簡単な使い方
    <%= comment_rank %>

    複数の except の指定
    <%= comment_rank(5,' ','hoge','fuga') %>
# 備考
[セキュア可]

# その他
> Copyright (C) 2002 by zoe `<http://www.kasumi.sakura.ne.jp/~zoe/tdiary/>`
> 
> Original: http://www.kasumi.sakura.ne.jp/~zoe/tdiary/?date=20011221#p02
> Modified: by TADA Tadashi `<http://sho.tdiary.net/>`
