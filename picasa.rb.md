# 概要
GoogleのPicasaWeb上にある写真を選んで日記に挿入する。

# 使い方
tdiary.confに以下の設定をする:

    @options['picasa.user']: 利用するPicasaWebのユーザID
    @options['picasa.default_size']: 日記上で表示する画像のサイズ(大きい方)

指定方法の例はこんな感じ:

    @options['picasa.user'] = 'hoge'
    @options['picasa.default_size'] = 512

あとは更新画面から「Get Picasa Web Albums List」をクリックすれば、直近のアルバム一覧が表示されるので、日記に掲載したい写真を選択すれば良い。現在利用中のスタイルに合わせて適切なタグが日記本文に埋め込まれる。

# 備考

# その他
