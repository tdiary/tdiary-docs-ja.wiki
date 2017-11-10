# Flickr Plugin for tDiary

## NAME (名前)

[flickr.rb](http://coderepos.org/share/browser/platform/tdiary/plugin/flickr.rb) - [tDiary](http://www.tdiary.org/) のプラグインです。 
[Flickr](http://flickr.com/) の写真を日記に表示します。

## SYNOPSIS (概要・使用例)

### Wiki スタイルの場合

```
{{flickr 65023466}}
{{flickr 65023466, 'square'}}
{{flickr_right 65023466, 'square'}}
```

### tDiary スタイルの場合

```
`<%! flickr 65023466 %>`
`<%! flickr 65023466, 'square' %>`
`<%! flickr_right 65023466, 'square' %>`
```

## DESCRIPTION (説明)

flickr.rb は、写真共有サイト Flickr に載せた写真を、自分の日記の中に表示するためのプラグインです。
日記の本文の中で、写真を表示したい位置に下記のように記述します。

Wiki スタイルの場合

```
{{flickr 写真ID, '写真サイズ'}}

{{flickr_right 写真ID, '写真サイズ'}}
```

tDiary スタイルの場合

```
`<%! flickr 写真ID, '写真サイズ' %>`

`<%! flickr_right 写真ID, '写真サイズ' %>`
```

### パラメータ

### 写真ID
Flickr に登録された写真に、一意に付けられる番号です。画像IDは Flickr で画像を表示したときの URL に含まれています。
### 写真サイズ（省略可）
表示する画像の大きさを 'square', 'thumbnail', 'small', 'medium', 'large' から指定します。値を省略すると、設定画面で指定した大きさで表示します。

### 位置指定

写真を日記の右側に表示したい場合は、 flickr_right を使います。

```
{{flickr_right 65023466}}
{{flickr_right 65023466, 'thumbnail'}}
```

### サイズ指定

ID が 65023466 の写真をサムネイルサイズ ('thumbnail') で表示するには、以下のように記述します。

```
{{flickr 65023466, 'thumbnail'}}
```

同じ写真を中程度のサイズ ('medium') で表示するには、以下のように記述します。

```
{{flickr 65023466, 'medium'}}
```

同じ写真をデフォルトのサイズで表示するには、以下のように記述します。

```
{{flickr 65023466}}
```

### その他

* img タグ (要素) の title および alt 属性には、 Flickr で設定したタイトルが付与されます。

## DOWNLOAD (ダウンロード)

flickr.rb と ja/flickr.rb をダウンロードしてください。

* [plugin/flickr.rb](http://svn.coderepos.org/share/platform/tdiary/plugin/flickr.rb)
* [plugin/ja/flickr.rb](http://svn.coderepos.org/share/platform/tdiary/plugin/ja/flickr.rb)

## INSTALL (インストール)

ダウンロードしたファイルを、 tDiary のプラグインディレクトリ (misc/plugin) にコピーしてください。

* ja/flickr.rb
* flickr.rb

## CHANGELOG (更新履歴)

* [2676] 2007-12-6: CodeRepos に登録

## DESIRED FEATURES

## BUGS

## AUTHOR

* [Committers/machu](http://coderepos.org/share/wiki/Committers/machu)

## LICENSE

GPL で配布しています。
