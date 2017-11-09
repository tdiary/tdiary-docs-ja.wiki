# 概要
セクションの後ろにナビゲーションを追加するプラグイン。

以下の項目が追加されます。

* タグ(カテゴリ)
* このエントリを含むはてなブックマーク
* はてなブックマークコメント表示
* このエントリを含む del.icio.us
* このエントリを含む livedoor クリップ
* このエントリを含む Buzzurl
* Permalink

# 注意事項
* blogkitでは動きません
* セキュアな環境では動きません
* category_to_tag.rb と同時に使うことはできません
* アイコンイメージは相対パス「./images/」と設定しています。環境に応じて書き換えてください
* Permalinkやアイコンは用途に合わせてadd_section_leave_procから適当に削ってください
* 利用するには [JSON library for Ruby](http://rubyforge.org/projects/json/) が必要です。misc/lib 以下に配置してください
