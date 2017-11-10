# 概要
改行する。{ { '`<br />`' } }を入れるだけのプラグイン。

# 使い方
wiki書法(blogwikiを含む)で強制的に改行するtipsとして、{ { '`<br />`' } } があります。
いちいちこれを書くのが面倒なので、pluginにしました。
きっと、誰かが作っているに違いないと思うのですが、探すのが面倒なので、作成しました。

    本文中の改行したい場所に、{{cr}}、または、{{br}}を記入します。

これをコピーして、br.rbにするか、ここから[ダウンロード](http://www.kohashi.org/dev/br.rb.html)してください。

    # -*- coding: utf-8 -*-
    # br.rb
    #
    # You can redistribute freely
    #
    
    def br
    '<br />'
    end
    
    def cr
    '<br />'
    end

# 備考
たぶん、制限事項はないでしょう。

# その他
なんでも
