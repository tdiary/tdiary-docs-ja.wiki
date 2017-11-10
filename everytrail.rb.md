# 概要
everytrail.com上に作成した地図を、日記に貼るためのプラグインです。everytrail.comが提供しているiframeを使ったタグを、tDiary向けに少しいじって使っています。

# 使い方
    <%=everytrail trip_id, label, size%>
    
    trip_id: 地図のID。URL中に含まれている数値。
    label: iframe非対応端末で日記を見たときに表示される文字列。無指定時には表示されない。
    size: 地図の大きさ。横と縦を配列で指定する。無指定時は[400,300]。
