# LIRSを出力するプラグイン
* 更新情報をLIRSフォーマットのファイルに吐き出します。
* プラグインを選択するだけで使用できます。

サーバのポートが80番以外であったり，SSLを用いてアクセスする場合は
tdiary.conf で @options['makelirs.url'] を設定してください．
    @options['makelirs.url'] = 'https://example.net:8080/diary/'

tdiary.confにおいて、@options['makelirs.file']にファイル名を指定すると、そのファイルを出力先のLIRSファイルとします。無指定時にはindex.rbと同じパスにantenna.lirsというファイルになります。
いずれも、Webサーバから書き込める権限が必要です。