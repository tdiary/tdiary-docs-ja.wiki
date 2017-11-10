# 概要
指定したURLのページをフェッチし，titleタグから見出しを抽出する．

オプションを指定することで，サイト名を付加したり，見出しから不要な文字列を削除することができる．

# 使い方
・`<%=news 'URL', 'HEADING'%>`

・`<%=ref 'URL', 'HEADING'%>`

・`<%=via 'URL', 'HEADING'%>`

URL：参照したいページのURL． 

HEADING：見出し．自動抽出された見出しが気に入らない場合自分で指定するため． 

# 備考

[設定可][セキュア不可]

# 公開場所
http://expserver.homelinux.net/~peo/hiki/hiki.cgi?ref_tools.rb
