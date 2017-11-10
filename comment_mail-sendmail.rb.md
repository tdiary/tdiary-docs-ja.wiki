* ツッコミをメールで通知してくれるプラグイン。

以下 comment_mail-sendmail.rb より転載：

    # comment_mail_sendmail.rb $Revision: 1.4 $
    #
    # sendmailを使ってツッコミをメールで知らせる
    #   入れるだけで動作する。
    #
    # Options:
    #   設定画面から指定できるもの(ツッコミメール系プラグイン共通):
    #     @options['comment_mail.enable']
    #          メールを送るかどうかを指定する。true(送る)かfalse(送らない)。
    #          無指定時はfalse。
    #     @options['comment_mail.header']
    #          メールのSubjectに使う文字列。振り分け等に便利なように指定する。
    #          実際のSubjectは「指定文字列:日付-1」のように、日付とコメント番号が
    #          付く。ただし指定文字列中に、%に続く英字があった場合、それを
    #          日付フォーマット指定を見なす。つまり「日付」の部分は
    #          自動的に付加されなくなる(コメント番号は付加される)。
    #          無指定時には空文字。
    #     @options['comment_mail.receivers']
    #          メールを送るアドレス文字列。カンマで区切って複数指定できる。
    #          無指定時には日記筆者のアドレスになる。
    #  
    #   tdiary.confでのみ指定できるもの:
    #     @options['comment_mail.sendmail']
    #          sendmailコマンドのパスを指定する。
    #          無指定時には「'/usr/sbin/sendmail'」。
    #
    # Copyright (c) 2003 TADA Tadashi <sho@spc.gr.jp>
    # You can distribute this file under the GPL.

以下、tDiary-users「[つっこんだ人のIPアドレスが知りたい](http://tdiary-users.sourceforge.jp/cgi-bin/wiki.cgi?%A4%C4%A4%C3%A4%B3%A4%F3%A4%C0%BF%CD%A4%CEIP%A5%A2%A5%C9%A5%EC%A5%B9%A4%AC%C3%CE%A4%EA%A4%BF%A4%A4)」より：

    自分で設置している人なら、ツッコミ通知メールに表示させることができます。
    
    skel/mail.rtxt (および skel/mail.rtxt.en) に
    
    IP: <%=ENV['REMOTE_ADDR']%>
    
    と記入します。
    
    ちなみに突っ込みをmailで送る、を設定していないと見ることは出来ません。
