# 絵日記プラグイン機能追加版
* 追加機能は、画像ファイルをアップロードしたとき、その画像のwidthまたはheightが設定してある値より大きければ、その縮小画像を自動作成します。さらに、日記を書くときに、`<%=image 0,'ほげ'%>`などとすると、縮小画像を表示し、元の画像へリンクを張ります。対応する画像形式は、jpeg, png, gif, bmp, tiffです。（ドキュメントより抜粋）
* http://shimoi.s26.xrea.com/hiki/hiki.cgi?TdiaryEnikkiEx
    @options['image.dir'] = '/your/home/public_html/tdiary/images/'
    @options['image.url'] = './images/'
    @options['image_ex.previewsize'] = 300
    @options['image_ex.yearlydir'] = 0
    @options['image_ex.useresize'] = 0 # ←コレがポイント

* image_size (http://raa.ruby-lang.org/project/image_size/) 必須です。さらに、サムネイルを作成する画像形式にあわせて ImageMagick(jpg), netpbm(png)も必要です。
* Ver 0.4が公開されています。
