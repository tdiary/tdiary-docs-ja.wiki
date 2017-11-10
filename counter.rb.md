# 概要
訪問者数を「全て」「今日」「昨日」に分けて表示します。

http://ponx.s5.xrea.com/hiki/ja/counter.rb.html

# 使い方
サイドバー等で表示させる際には以下のように記述します。
    <ul>
    <li>合計：<%=counter%></li>
    <li>今日：<%=counter_today%></li>
    <li>昨日：<%=counter_yesterday%></li>
    </ul>
