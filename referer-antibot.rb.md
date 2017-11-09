# 概要
検索エンジンの巡回BOTには「本日のリンク元」を見せないようにする。
これにより、無関係な検索語でアクセスされることが減る(と予想される)

# 使い方
インストールするだけで動作します。

# 備考
[セキュア可]

# その他
tdiary.confにて、巡回BOTを指定することができます。

### @options['bot']
ターゲットにする巡回BOTのUser-Agentを追加する配列。無指定時は["googlebot", "Hatena Antenna", "moget@goo.ne.jp"]のみ

なお、disp_referrer.rbプラグインには同等の機能が含まれているので、disp_referrerを導入済みの場合にはこのプラグインを入れる必要はない
