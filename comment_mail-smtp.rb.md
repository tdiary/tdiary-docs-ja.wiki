# 概要
ツッコミがあった時にメールで知らせます。メールの送信方法にはSMTPを使います。

# 使い方
インストールするだけで使えます。設定画面の「ツッコミメール」から、必要な情報を入力してください。

環境によっては、tdiary.confで以下の設定が必要です。

### @options['comment_mail.smtp_host']
メール送信に使うSMTPサーバのホスト名。無指定時は「'localhost'」
### @options['comment_mail.smtp_port']
メール送信に使うSMTPサーバのポート番号。無指定時は「25」

# 備考
[設定可][セキュア可]

# その他
設定画面で指定可能なオプションは、tdiary.confからも設定可能です。詳しくはcomment_mail-smtp.rbのヘッダを見てください。
