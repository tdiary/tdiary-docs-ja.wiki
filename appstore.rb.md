# Appstore Plugin for tDiary


## NAME (名前)

[appstore.rb](http://github.com/tdiary/tdiary-contrib/blob/plugin/appstore.rb) - [tDiary](http://www.tdiary.org/) のプラグインです。 
[iTunes](http://itunes.apple.com) のAppStoreに公開されているiOSアプリケーションの情報を日記に表示します。

## SYNOPSIS (概要・使用例)

### Wiki スタイルの場合

```
{{appstore_detail 'http://itunes.apple.com/jp/app/ibooks/id364709193?mt=8'}}
```

### tDiary スタイルの場合

```
<%! appstore_detail 'http://itunes.apple.com/jp/app/ibooks/id364709193?mt=8' %>
```

## DESCRIPTION (説明)

appstore.rb は、iTunesに公開されているiOSアプリケーション情報を、自分の日記の中に表示するためのプラグインです。
日記の本文の中で、iOSアプリケーション情報を表示したい位置に下記のように記述します。
以下のように表示されます。

![](http://farm6.static.flickr.com/5154/5842827078_4abe1e7128_o.png)

なお、tDiary3.0以降でないと動作しません。

* Wiki スタイルの場合

    ```
    {{appstore_detail 'itunes.apple.com 内のアプリケーション紹介URL'}}
    ```

* tDiary スタイルの場合

    ```
    <%! appstore_detail 'itunes.apple.com 内のアプリケーション紹介URL' %>
    ```

### パラメータ

### itune.appl.com 内のアプリケーション紹介URL

http://itunes.apple.comまたはiTunesからコピー可能なURLです。

### css

アイコン用画像を角丸にしたい場合は、append-css.rbプラグインを用いて以下の定義を追加してください。

```css
a.appstore img {
    order-radius: 20px 20px 20px 20px;
    -moz-border-radius: 20px 20px 20px 20px;
    -webkit-border-radius: 20px 20px 20px 20px;
    box-shadow: 1px 4px 6px 1px #999999;
    -moz-box-shadow: 1px 4px 6px 1px #999999;
    -webkit-box-shadow: 1px 4px 6px 1px #999999;
}
```

## DOWNLOAD (ダウンロード)

tdiary-contribのgemを利用している場合は、本プラグインも含まれているので利用可能です。

contribを手動で利用している場合は以下の手順に従って下さい。

1. appstore.rb と js/appstore.rb をダウンロードしてください。
   - [tdiary-contrib/plugin/appstore.rb](https://github.com/tdiary/tdiary-contrib/blob/master/plugin/appstore.rb)
   - [tdiary-contrib/js/appstore.js](https://github.com/tdiary/tdiary-contrib/blob/master/js/appstore.js)
1. appstore.rbを、 tDiary のプラグインディレクトリ (misc/plugin) にコピーしてください。
1. appstore.jsを、 tDiary のjavascriptディレクトリ (js) にコピーしてください。


## CHANGELOG (更新履歴)

* 2011-08-19: github.com/tdiary-contrib に登録
* 2017-11-10: wiki記事を改版

## DESIRED FEATURES

## BUGS

## AUTHOR

### tamoot

http://www.tamoot.net/d/20110819.html

## LICENSE

GPL で配布しています。
