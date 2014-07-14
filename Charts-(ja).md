グラフ
======

ごめんなさい、このページは書きかけです。


データとグラフの対応表
----------------------

このシステムは、グラフ化のために[Google Visualization API (Google Charts)](https://developers.google.com/chart/)を利用しています。

当該APIによって描画できるグラフの一覧は[Chart Gallery](https://developers.google.com/chart/interactive/docs/gallery)で確認できます。

このシステムで対応しているグラフは、以下の対応表の通りです。まだ少ないですが、活用法を見出したら是非お教えください。

凡例

* ○ : 対応しています。
* × : 現時点では対応していません。

| グラフ＼データ | 資材 | 艦娘 | 備考 |
| --------------:|:----:|:----:|:---- |
| [Annotation（注釈付きグラフ）](https://developers.google.com/chart/interactive/docs/gallery/annotationchart) | × | × | 活用法は未定です。資材の折れ線グラフの豪華版などに使えるかもしれません。 |
| [Bar（横棒グラフ）](https://developers.google.com/chart/interactive/docs/gallery/barchart) | × | × | 活用法は未定です。 |
| [Bubble（風船図）](https://developers.google.com/chart/interactive/docs/gallery/bubblechart) | × | × | 活用法は未定です。艦娘の艦種別の何かに使えるかもしれません。横軸：艦数・縦軸・平均練度・風船の大きさ：実用練度以上の艦数……など。 |
| [Calendar（カレンダー）](https://developers.google.com/chart/interactive/docs/gallery/calendar) | × | × | 活用法は未定です。出撃や遠征のログから、艦隊活動頻度などを可視化できるかもしれません。 |
| [Candlestick（ローソク足グラフ）](https://developers.google.com/chart/interactive/docs/gallery/candlestickchart) | ○ | × | 年足・月足・週足・日足で、資材の増減を可視化しています。 |
| [Column（縦棒グラフ）](https://developers.google.com/chart/interactive/docs/gallery/columnchart) | × | × | 活用法は未定です。出撃・建造・開発の回数（資材増）と遠征の回数（資材減）を可視化し、資材の折れ線グラフと重ねることを検討しています。 |
| [Diff（微分グラフ）](https://developers.google.com/chart/interactive/docs/gallery/diffchart) | × | × | 活用法は未定です。 |
| [Histogram（柱状グラフ・ヒストグラム）](https://developers.google.com/chart/interactive/docs/gallery/piechart) | × | ○ | 艦娘の育成状況（練度または経験値）を、艦種別に積み上げて可視化しています。 |
| [Interval（区間グラフ）](https://developers.google.com/chart/interactive/docs/gallery/intervals) | × | × | 活用法は未定です。資材のローソク足グラフで、移動平均線を描けるかもしれません。 |
| [Line（折れ線グラフ）](https://developers.google.com/chart/interactive/docs/gallery/linechart) | ○ | × | 資材（燃料・弾薬・鋼材・ボーキサイトの基本資材と、高速修復材・高速建造材・開発資材の消耗品）の履歴を折れ線グラフで可視化しています。 |
| [Pie（分円図・円グラフ）](https://developers.google.com/chart/interactive/docs/gallery/piechart) | × | × | 活用法は未定です。遠征・出撃・艦娘ドロップなどを可視化できるかもしれません。 |
| [Sankey（流量図・サンキー ダイアグラム）](https://developers.google.com/chart/interactive/docs/gallery/sankey) | × | × | 活用法は未定です。遠征と消耗品の獲得相関図や、出撃と艦娘ドロップの相関図などを可視化できるかもしれません。 |
| [Scatter（散布図）](https://developers.google.com/chart/interactive/docs/gallery/scatterchart) | × | ○ | 艦娘の育成状況（練度または経験値）を、艦種別に可視化しています。着任順と経験値順の並べ替えにも対応しています。 |
| [SteppedArea（段状変化面積グラフ）](https://developers.google.com/chart/interactive/docs/gallery/steppedareachart) | × | × | 活用法は未定です。 |
| [Timelines（時系列図）](https://developers.google.com/chart/interactive/docs/gallery/timeline) | × | × | 活用法は未定です。出撃や遠征のログから、艦隊活動状況などを可視化できるかもしれません。 |
| [TreeMap（樹状マップ）](https://developers.google.com/chart/interactive/docs/gallery/treemap) | × | × | 活用法は未定です。艦娘の育成状況を可視化できるかもしれません。 |
| [Trendline（趨勢線グラフ）](https://developers.google.com/chart/interactive/docs/gallery/trendlines) | × | × | 活用法は未定です。 |

なお、エージェント（専用ブラウザーやプロキシー）とデータの対応表は、[データ](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Relations-(ja))のページにあります。


グラフの詳細設定
----------------

...


グラフ ファイルの雛形
---------------------

このシステムは、グラフ ファイルの雛形（テンプレート）の穴埋めのために、[JsViews](http://www.jsviews.com/)を利用しています。

雛形ファイルを編集したい場合には、JsViewsの解説書などを参考にしてください。
