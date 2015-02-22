グラフ
======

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
| [Bubble（風船図）](https://developers.google.com/chart/interactive/docs/gallery/bubblechart) | × | ○ | 艦娘の育成状況（練度）を、艦種別に可視化しています。 |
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

ここでは、グラフを描画する命令（[設定](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Configurations-(ja))の`directives`・[コマンド ライン](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Command-Lines-(ja))の[無名引数](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Command-Lines-(ja)#%E5%91%BD%E4%BB%A4)）の詳細を解説します。

### 資材

資材をグラフ化したい場合、`"relation" : "Materials"`と指定します。

#### 折れ線グラフ

折れ線グラフで表現したい場合、`"chart" : "Line"`と指定します。

##### 基本資材

基本資材（燃料・弾薬・鋼材・ボーキサイト）をグラフ化したい場合、`"option" : "Resources"`と指定します。

Y軸を2軸にして高速修復材（バケツ）を表示するかどうかは、命令の`option`ではなく、設定の`chart.Resources.withRepair`で指定します。つまり、高速修復材の有無別にグラフを描き分ける場合は、命令群と設定ファイルを分ける必要があります。この仕様は将来的に変わる場合があります。

##### 例: 基本資材（燃料・弾薬・鋼材・ボーキサイト）と高速修復材の折れ線グラフ

* 手入力: `{ "agent": "Manual", "relation": "Materials", "chart": "Line", "option": "Resources" }`
* *航海日誌*: `{ "agent": "Logbook", "relation": "Materials", "chart": "Line", "option": "Resources" }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Materials", "chart": "Line", "option": "Resources" }`
* 三段式甲板: `{ "agent": "SandanshikiKanpan", "relation": "Materials", "chart": "Line", "option": "Resources" }`

![Line chart of history of resources and repair](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Line.Resources.ja.png)

ヴァージョン`0.2.0-beta`からは、基本資材を個別にグラフ化できるようになりました。`"option"`に以下のいずれかを指定すると、当該資材のみの折れ線グラフを出力できます。

* 燃料: `"Fuel"`
* 弾薬: `"Ammunition"`
* 鋼材: `"Steel"`
* ボーキサイト: `"Bauxite"`

##### 消耗品

消耗品（高速修復材（バケツ）・高速建造材（バーナー）・開発資材）をグラフ化したい場合、`"option" : "Consumables"`と指定します。

##### 例: 消耗品（高速修復材・高速建造材・開発資材）の折れ線グラフ

* 手入力: `{ "agent": "Manual", "relation": "Materials", "chart": "Line", "option": "Consumables" }`
* *航海日誌*: `{ "agent": "Logbook", "relation": "Materials", "chart": "Line", "option": "Consumables" }`
* *航海日誌拡張版*: `{ "agent": "LogbookEx", "relation": "Materials", "chart": "Line", "option": "Consumables" }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Materials", "chart": "Line", "option": "Consumables" }`
* 三段式甲板: `{ "agent": "SandanshikiKanpan", "relation": "Materials", "chart": "Line", "option": "Consumables" }`

![Line chart of history of consumables](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Line.Consumables.ja.png)

ヴァージョン`0.2.0-beta`からは、消耗品を個別にグラフ化できるようになりました。`"option"`に以下のいずれかを指定すると、当該資材のみの折れ線グラフを出力できます。

* 高速修復材（バケツ）: `"Repair"`
* 高速建造材（バーナー）: `"Construction"`
* 開発資材: `"Development"`

#### ローソク足グラフ

ローソク足グラフで表現したい場合、`"chart" : "Candlestick"`と指定します。

##### 資材

ローソク足グラフでは、グラフ化する資材を一つだけ`option`配列の最初の（0番目の）要素で指定します。

* 基本資材
    * 燃料: `"Fuel"`
    * 弾薬: `"Ammunition"`
    * 鋼材: `"Steel"`
    * ボーキサイト: `"Bauxite"`
* 消耗品
    * 高速修復材（バケツ）: `"Repair"`
    * 高速建造材（バーナー）: `"Construction"`
    * 開発資材: `"Development"`

##### 頻度

ローソク足の頻度（年足・月足・週足・日足）を`option`配列の最後の（1番目の）要素で指定します。

* 年足: `"Yearly"`
* 月足: `"Monthly"`
* 週足: `"Weekly"`
* 日足: `"Daily"`

##### 例: 開発資材のローソク足グラフ（週足）

* 手入力: `{ "agent": "Manual", "relation": "Materials", "chart": "Candlestick", "option": ["Development", "Weekly"] }`
* *航海日誌*: `{ "agent": "Logbook", "relation": "Materials", "chart": "Candlestick", "option": ["Development", "Weekly"] }`
* *航海日誌拡張版*: `{ "agent": "LogbookEx", "relation": "Materials", "chart": "Candlestick", "option": ["Development", "Weekly"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Materials", "chart": "Candlestick", "option": ["Development", "Weekly"] }`
* 三段式甲板: `{ "agent": "SandanshikiKanpan", "relation": "Materials", "chart": "Candlestick", "option": ["Development", "Weekly"] }`

![Candlestick chart of weekly fluctuations of development material](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Candlestick.Development,Weekly.ja.png)

##### 例: 燃料のローソク足グラフ（日足）

* 手入力: `{ "agent": "Manual", "relation": "Materials", "chart": "Candlestick", "option": ["Fuel", "Daily"] }`
* *航海日誌*: `{ "agent": "Logbook", "relation": "Materials", "chart": "Candlestick", "option": ["Fuel", "Daily"] }`
* *航海日誌拡張版*: `{ "agent": "LogbookEx", "relation": "Materials", "chart": "Candlestick", "option": ["Fuel", "Daily"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Materials", "chart": "Candlestick", "option": ["Fuel", "Daily"] }`
* 三段式甲板: `{ "agent": "SandanshikiKanpan", "relation": "Materials", "chart": "Candlestick", "option": ["Fuel", "Daily"] }`

![Candlestick chart of daily fluctuations of fuel](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Candlestick.Fuel,Daily.ja.png)


### 艦娘

艦娘をグラフ化したい場合、`"relation" : "Ships"`と指定します。

#### 風船図（バブル チャート）

風船図（バブル チャート）で表現したい場合、`"chart" : "Bubble"`と指定します。
このグラフには、現在のところ、`option`はありません（`"option" : "null"`と指定します）。

このグラフはヴァージョン`0.1.0-alpha`以降で出力できます。

##### 例: 艦娘の陣容の風船図（艦種毎の育成状況）

* 手入力: `{ "agent": "Manual", "relation": "Ships", "chart": "Bubble", "option": null }`
* *航海日誌*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Bubble", "option": null }`
* *航海日誌拡張版*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Bubble", "option": null }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Bubble", "option": null }`

![Bubble Chart of Bench Strength](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Bubble.ja.png)

#### 柱状グラフ（ヒストグラム）

柱状グラフ（ヒストグラム）で表現したい場合、`"chart" : "Histogram"`と指定します。

##### 縦軸

縦軸（隻数）のオプションはありません。

##### 横軸

横軸として用いる値を`option`で指定します。

* 練度（レヴェル）: `"Levels"`
* 経験値：`"Experiences"`

##### 例: 艦娘の練度（レヴェル）の柱状グラフ（ヒストグラム）

* 手入力: `{ "agent": "Manual", "relation": "Ships", "chart": "Histogram", "option": "Levels" }`
* *航海日誌*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Histogram", "option": "Levels" }`
* *航海日誌拡張版*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Histogram", "option": "Levels" }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Histogram", "option": "Levels" }`

![Histogram of levels of ships](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Histogram.Levels.ja.png)

#### 散布図

散布図で表現したい場合、`"chart" : "Scatter"`と指定します。

##### 縦軸

縦軸として用いる値を一つだけ`option`配列の最初の（0番目の）要素で指定します。

* 練度（レヴェル）: `"Levels"`
* 経験値：`"Experiences"`

……余談ですが、経験値で描画した場合には指数関数的に増加する必要経験値量が可視化できて、愕然とします。レヴェル100までの折り返し点がレヴェル88だったり、レヴェル130超の経験値が青天井だったり。

##### 横軸

縦軸として用いる値を一つだけ`option`配列の最後の（1番目の）要素で指定します。

* 経験値の降順：`"Experiences"`
* 着任（入手）の昇順：`"Arrival"`

##### 例: 艦娘の練度（レヴェル）の散布図（着任の昇順表示）

* 手入力: `{ "agent": "Manual", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Arrival"] }`
* *航海日誌*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Arrival"] }`
* *航海日誌拡張版*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Arrival"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Arrival"] }`

![Scatter chart of levels of ships, ascendant of arrival](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Levels,Arrival.ja.png)

##### 例: 艦娘の練度（レヴェル）の散布図（経験値の降順表示）

* 手入力: `{ "agent": "Manual", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Experiences"] }`
* *航海日誌*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Experiences"] }`
* *航海日誌拡張版*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Experiences"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Experiences"] }`

![Scatter chart of levels of ships, descendant of experiences](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Levels,Experiences.ja.png)

##### 例: 艦娘の経験値の散布図（着任の昇順表示）

* 手入力: `{ "agent": "Manual", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Arrival"] }`
* *航海日誌*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Arrival"] }`
* *航海日誌拡張版*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Arrival"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Arrival"] }`

![Scatter chart of experiences of ships, ascendant of arrival](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Experiences,Arrival.ja.png)

##### 例: 艦娘の経験値の散布図（経験値の降順表示）

* 手入力: `{ "agent": "Manual", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Experiences"] }`
* *航海日誌*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Experiences"] }`
* *航海日誌拡張版*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Experiences"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Experiences"] }`

![Scatter chart of experiences of ships, descendant of experiences](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Experiences,Experiences.ja.png)


グラフの便利な使い方
--------------------

TODO

* 凡例にマウス オーヴァーしてして線や点を淡く強調表示
* 凡例をクリック（複数可）して線や点を強調表示で固定
* 点や線にマウス オーヴァーしてして点の詳細（日時・貯蓄量・艦種・鑑娘名・練度・経験値など）を表示
* 点や線をクリック（複数可）して点の詳細表示を固定
* ……


グラフ ファイルの雛形
---------------------

このシステムは、グラフ ファイルの雛形（テンプレート）の穴埋めのために、[JsViews](http://www.jsviews.com/)を利用しています。

雛形ファイルを編集したい場合には、JsViewsの解説書などを参考にしてください。
