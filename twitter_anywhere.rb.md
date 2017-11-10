# 概要
[Twitter@Anywhere](https://dev.twitter.com/docs/anywhere/welcome)を利用可能にするプラグインです。

# 使い方

## 事前設定

# [Twitter@Anywhere](https://dev.twitter.com/docs/anywhere/welcome) にて該当する tDiaryを登録し、OAuthのConsumer Keyを取得してください
# contribからプラグインを取得し、配置してください
## jsファイルとrbファイル2つあります。注意してください
# 設定画面からtwitter_anywhere.rbを有効にしてください
# Twitter Anywhere の設定を開いてください
# Consumer Keyを保存してください


## hovarcardの利用

* 日記本文中の @username という文字列に対して、自動的にtwitter.comへのリンクを生成します。また、マウスカーソルをあわせると、ユーザの詳細情報が表示されます。

* 特定の要素にhovercardsを有効としたい場合、設定画面から CSS Selectorを指定可能です。

## フォロー用ボタンの配置

    <%=follow_button 'username''%>
    {{follow_button 'username'}}

## tweetbox の配置

    <%=tweet_box 'label', 'contents'%>
    {{tweet_box 'label', 'contents'}}

### 引数

|| label || tweetbox上部に表示される文字列です。省略可。
|| contents || tweetboxへ事前に入力されている文字列です。ハッシュタグや特定ユーザ名等を指定する使い方が可能です。省略可。

    例
    {{tweet_box 'tdiary.org 向けつぶやき', '#tDiary'}}

# 備考

* Twitter@Anywhereのjavascriptがロードされるため、表示時間に若干の遅延が発生する可能性があります。

# その他

* 登録されているURL以外のtDiaryでConsumer Keyを利用すると、しばらくはhovercardsは使えますがそのうち使えなくなります。ローカルに配置しているtDiaryの場合は、以下を参考にしてみてください。(未検証)
    * http://thomasbillenstein.com/jTweetsAnywhere/registration-details-and-local-server-setup/
