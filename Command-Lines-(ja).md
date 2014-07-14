コマンド ライン
===============

はじめに
--------

このページは、 *Microsoft Windows* に詳しい方へ向けて書かれています。普通に使うだけであれば、このページの内容を理解する必要は全くありません。


実行方法
--------

*KanColle Logistics Visualizer* は、[一般的な実行方法](http://msdn.microsoft.com/ja-jp/library/cc364500.aspx)の通りに、コマンド ライン インターフェース（CLI）でも実行できます。

```
cscript "本体（`visualizer.wsf`）のパス" "引数1" "引数2" ...
```

なお、`//nologo`を指定することで、バナー（処理系（WSH）の起動時文言）を表示させなくすることができます。

```
cscript //nologo C:/path/to/visualizer.wsf
```

[処理系のその他のオプション](http://msdn.microsoft.com/ja-jp/library/cc392525.aspx)も、必要に応じて使用できます。

なお、意味があるかどうかは別として、`cscript`の代わりに`wscript`を指定することも可能です。その場合、CLIではなくGUIで実行されます。


引数
----

引数を与えることで、システムの動作を変更することができます。

WSHの引数についての一般的な解説は、以下のウェブ ページなどを参照してください。

* [＠IT > Windows Server Insider > 基礎解説 演習方式で身につけるチェック式WSH超入門：第10回　WScriptオブジェクトを利用する（1） (3/3)](http://www.atmarkit.co.jp/ait/articles/0705/17/news121_3.html)


### 名前なし引数

#### 命令

このシステムに対する命令を指定します。

命令を指定しない場合、[設定ファイル](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Configurations-(ja))に記載している[`directives`](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Configurations-(ja)#directives)を命令として使います。

命令の詳細は、`agent`（エージェント（専用ブラウザーやプロキシー））・`relation`（データの種類）・`chart`（グラフの種類）・`option`（オプション）を、`.`（半角ドット）区切りで記述します。

設定ファイルではこれらの命令の詳細は順不同ですが、コマンド ライン引数では順序関係がありますので、お気を付けください。

例えば、 *航海日誌* の資材データを用いて、消耗品の折れ線グラフを出力したい場合は、設定ファイルで以下のように記述しているものを、

```
{
    "agent"         : "Logbook",
    "relation"      : "Materials",
    "chart"         : "Line",
    "option"        : "Consumables"
}
```

……コマンド ライン引数では以下のように記述します。

```
"Logbook.Materials.Line.Consumables"
```

`option`（オプション）が配列の場合は、`,`（半角カンマ）で区切ります。

例えば、 *航海日誌* の艦娘データを用いて、艦娘の練度（レヴェル）を着任順に並べた散布図を出力したい場合は、設定ファイルで以下のように記述しているものを、

```
{
    "agent"         : "Logbook",
    "relation"      : "Ships",
    "chart"         : "Scatter",
    "option"        : [
        "Levels",
        "Arrival"
    ]
}
```

……コマンド ライン引数では以下のように記述します。

```
"Logbook.Ships.Scatter.Levels,Arrival"
```

つまり、できあがるグラフ ファイル名の、拡張子を除いた部分を、命令の引数として使えるということになります。

複数の命令を与える場合、半角スペースなどで区切ってください。

```
"Logbook.Materials.Line.Resources" "Logbook.Materials.Line.Consumables"
```

なお、コマンド ラインでの命令に、`ignore`はありません。


### 名前つき引数

#### `/configuration`

設定ファイルのパスを指定します。

* 例: `/configuration:"./alternative-configuration.json"`

これを指定しない場合、本体（`visualizer.wsf`）に記載してある設定ファイル（つまり、本体と同じディレクトリー（フォルダー）にある`configuration.json`）を使用します。


### 備考

現在の所、ここで紹介したもの以外は、引数はありません。

命令や設定ファイルのパス以外の設定は、[設定ファイル](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Configurations-(ja))で指定する必要があります。例えば、「基本資材は全期間表示したいが、消耗品は過去1週間分だけ表示したい」場合は、複数の設定ファイルを切り替えて実行することで実現できます。


便利な記法
----------

Windowsのコマンド ラインでは、改行は`^`でエスケープできます（UNIXen系のシェルにおける`\`の位置付けです）。バッチ ファイルでは、改行と字下げ（インデント）を用いて、見やすく書き換えやすい書法を採用することをお薦めします。

```
cscript //nologo C:/path/to/visualizer.wsf ^
    "Logbook.Materials.Line.Resources" ^
    "Logbook.Materials.Line.Consumables"
```


応用
----

コマンド ラインでの実行方法は、様々な応用が利きます。以下はその一例です。

* タスク スケジューラーに登録して、定期的（1時間毎など）・自動的に実行する
* いくつかの設定ファイルを用意し、それぞれに対応するバッチ ファイルを実行することで、設定ファイルの書き換えなしに、細かい設定の違いを反映したグラフ ファイルを生成する

ここでは詳細な記述は控えますが、便利な使い方を思い付きましたら、是非教えてください。
