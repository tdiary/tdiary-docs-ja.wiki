# 概要
Twitterへのリンクになる[GO2WEB20のFollow meバッヂ](http://www.go2web20.net/twitterFollowBadge/)を貼るプラグインです。IEでのエラー対策を組み込んであります。

# 使い方
ヘッダかフッタの任意の場所に記述して下さい。

    <% twitter_badge( 'account', :label => 'follow-me', ...) %>
    
    account: あなたのTwitterアカウント

以下オプション(「:OPTION => VALUE」の形式)

    :label: 「Follow me」などのラベル。任意のものは指定できません。
    :color: バッヂの色。CSSでの指定に準じます。
    :side: ページの左右どちらに貼るか。'r'か'l'。
    :top: ページトップからの距離(px)。
    :delay: IE対策のために表示を遅らせます。無指定時「5」(秒)

# 備考
任意の場所に記述できますが、実際のスクリプトはフッタに挿入されます。
