# 概要
最近のトラックバックをリストアップするプラグインです。

# 使い方
    <%=recent_trackback3%>
をヘッダなどに書く。

tdiary.conf に設定できるオプションは以下のとおり。
### @options['recent_trackback3.cache']
受信したTrackBackを保存しておくファイル名. (@cache_path/recent_trackbacks)
### @options['recent_trackback3.cache_size']
キャッシュに保存しておくTrackBackの件数．(50)
### @options['recent_trackback3.n']
表示するTrackBack件数．(3)
### @options['recent_trackback3.sep']
各TrackBack間に挿入する文字列．(&nbsp)
### @options['recent_trackback3.date_format']
日付フォーマット．("(#{@date_format} %H：%M)")
----
開発板である2.1系では、設定画面から各種設定を行うことができます。
## 表示するTrackBackの数
最大表示数(未指定時:3)

## 日付フォーマット
日付のフォーマットを指定します(未指定時:日記の日付表記+「時:分」)。利用できるフォーマットについては[Rubyリファレンスマニュアル - Time](http://www.ruby-lang.org/ja/man/index.cgi?cmd=view;name=Time#strftime)を参照。


## 一覧に表示しない名前

無視する名前(いくつもある場合は,で区切って並べる)を指定します。
## ツリー表示機能

### ツリー表示機能を使用する
ツリー表示機能を利用する場合はチェックボックスをONにします。

### ツリー表示時のタイトルの長さ

ツリー表示機能を使用する時のタイトルの長さを文字数で指定します。ツリー表示機能を使用しない場合には関係ありません。

### 生成するHTMLのテンプレート

各TrackBackをどのようなHTMLで表示するかを指定します．


# 備考
[セキュア不可]

# その他
