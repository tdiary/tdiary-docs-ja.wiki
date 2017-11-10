# 概要
mod_rewriteが使える環境で、セクションのパーマリンクを「20110123p01.html」のような形式にするプラグインです。

# 使い方
* 設定画面から有効にしてください。
* [[section_permalink.rb]]と一緒に使ってください。

# 備考

# その他

.htaccess などには以下のような記述してください。

    <IfModule mod_rewrite.c>
    RewriteEngine on
    RewriteRule ^([0-9\-]+)p?([0-9]*)\.html$ ?date=$1&p=$2 [L]
    </IfModule>

詳しい設定は mod_rewrite のマニュアルを参照してください。
