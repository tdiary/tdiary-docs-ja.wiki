# 概要
セクションの末尾に、ソーシャルブックマーク(SBS)に投稿するリンクとカウンター(被ブックマーク数)を表示するプラグインです。

# 使い方
# プラグインを有効にします。
# 下記のリストの「組込み」以外のSBSはcontrib/misc/section_footer2/にあるYAMLファイルをお使いのデータパス(@data_path/cache/yaml)へコピーする必要があります。
## 例　livedoor クリップのリンクを追加する
### @data_path/cache/の下にyamlディレクトリを新規作成する
### contrib/misc/section_footer2/ldc.yamlを@data_path/cache/yamlにコピーする
# 全部のYAMLファイルを使うことも、一部だけ使うこともできます。お好みのSBSに合わせて組み合わせてください。
# 設定ページの「その他」にある項目「Section Footer Button」で表示させたいSBSにチェックマークを入れて保存します。

現在対応しているソーシャルブックマークは以下の通り。

* Delicious (組込み)
* buzzurl (buzzurl.yaml)
* fc2 (fc2.yaml)
* はてなブックマーク (組込み)
* ライブドアクリップ (ldc.yaml)
* Yahoo!ブックマーク(yahoo.yaml)
* Twitter(組込み, retweet.yaml)
* facebook (組込み)
* Google +1 (組込み)

# 備考
* 利用するには、[JSON library for Ruby](http://rubyforge.org/projects/json/) または、RubyGemsの[json](http://flori.github.com/json/)が必要です。
    * [JSON library for Ruby](http://rubyforge.org/projects/json/) を利用を利用する場合は、misc/lib以下に配置してください
[セキュア不可]
