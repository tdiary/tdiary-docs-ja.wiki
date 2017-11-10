# 概要
カテゴリ入力を補完してくれるプラグインです。

## 動作する様子

http://www.youtube.com/watch?v=ixQ4ayyqB5g をご覧ください。

# 使い方

# tDiary 3.2.0 からは core に取り込まれています。
# category_autocomplete.rb を有効にしてください
# javascriptがブラウザから参照可能となるよう、設定をお忘れ無く・・・

# 備考

以下の環境・条件で動作します。

## 環境

以下のいずれかのスタイルである場合
* tDiary
* Wiki
* gfm

## 条件


# 日記本文textarea内でキャレットが最後の行に存在する、かつ
# [あるいは[で始まる文字列を入力する、かつ
# 既存のカテゴリ文字列と一致した場合

# その他

* textarea最後の行のみに反応します、と書いたほうがいいかな・・・
* Firefox, Google Chromeでは動作を確認しています。
* IE の場合は、補完候補がキャレット位置に出ず、textareaの底に張り付くスタイルとなります。
    * 同梱している[caretposition.js](http://akiroom.github.com/caretposition.js/)の仕様です・・・orz
* その他のブラウザでは動作確認していません。
    * Operaはおかしな表示になるようです。
    
