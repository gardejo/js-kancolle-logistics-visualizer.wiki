設定
====

* 設定内容をWebブラウザーで編集・出力できる便利なツール *[KCLV Config Generator](http://kancolle.s601.xrea.com/kclv/)* を、 *[@kcInputAux](https://twitter.com/kcInputAux)* さんにお作りいただきました。こちらも是非ご活用ください！
* 設定ファイルは[JSON (JavaScript Object Notation)](https://ja.wikipedia.org/wiki/JavaScript_Object_Notation)という書式で、テキスト ファイルとして保存します。
* 初期設定では、本体（Windowsスクリプト ファイル`visualizer.wsf`）と同じディレクトリー（フォルダー）に`configuration.json`という名前のファイルを読み込みます。
    * [コマンド ライン オプション](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Command-Lines-(ja)#configuration)`/configuration`で、別のファイルを読み込むこともできます。
    * 本体（Windowsスクリプト ファイル`visualizer.wsf`）を書き換えることで、別のファイルを読み込むこともできます。
        * ジョブID`visualize`のリソース`configuration`で、ファイルのパスを指定します。カレント ディレクトリーからの相対パス、または絶対パスで指定します。
* 設定ファイルの文字コードはUTF-8です。BOM (Byte Order Mark)は付与してもしなくても構いません。
    * Windowsの *メモ帳（`notepad.exe`）* を使う場合、`[名前を付けて保存]`ダイアログ ボックスの`[文字コード]`リスト ボックスで、`[UTF-8]`を選んでください。
* 設定ファイルの改行コードはCR+LF（Windows式）でもLF（OSX, UNIXen式）でも構いません。


データ型
--------

設定ファイルでは、以下のようなJSONのデータ型を用いています。

* `string`
    * 文字列です。
        * 例: `"KanColle"`, `"5-5"`
* `number`
    * 数値です。
        * 例: `58`, `3.14`
* `boolean`
    * 真偽値です。
        * 例: `true`（真）, `false`（偽）
* `null`
    * 空データです。
* `Array`
    * 配列です。
        * 例: `["KanColle", 168, true, null]`
    * `Array.<string>`は、`string`からなる値（要素）を備えた配列を意味します。
        * 例: `["58", "2-3", "休みたいでち"]`
* `Object`
    * オブジェクトですが、ここでは`Object.<string, *>`、すなわち、`string`をキーとし、`*`（何らかのデータ型）を値とする連想配列（辞書）として理解すると良いでしょう。
        * 例: `{"2-3" : "Orel", "E-4": "Iron Bottom Sound"}`

`Array`と`Object`は、以下の例のように、複合的なデータ構造体を構成しえます。

```
directives: [
    { "agent": "Logbook", "relation": "Ships", "chart": "Scatter",
      "option": ["Levels", "Arrival"] },
    { "agent": "Logbook", "relation": "Ships", "chart": "Scatter",
      "option": ["Experiences", "Arrival"] },
    { "agent": "KCRDB", "relation": "Materials", "chart": "Line",
        "option": "Resources" },
    { "agent": "KCRDB", "relation": "Materials", "chart": "Line",
        "option": "Consumables" }
]
```

型の違反は（特に明記している場合を除いて）認められません。例えば、`number`型を期待している設定場所に`string`型の値を指定するなどの行為です。こうした場合には、エラーが発生したり、システムが意図通りには稼働しなかったりします。


設定項目一覧
------------

**省略可能** という記載のない設定項目は、全て必須指定です。

* <span id="directives">`directives`</span>: システムに対する命令群の設定です。この設定は[ジョブの引数](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Command-Lines-(ja)#%E5%91%BD%E4%BB%A4)によって上書きされます。
    * <span id="directives.*.ignore">`directives.*.ignore`: **省略可能**</span>
        * この命令の処理を飛ばすかどうかを指定します。多くの命令を予め設定ファイルに記載しておいて、必要な命令のみを有効にするための設定です。コメント アウトの代わりに使用できます。
        * 型: `boolean`
            * `true`で処理を飛ばします。
            * `false`で処理します（処理を飛ばしません）。
        * 省略した場合や、`null`を指定した場合には、`false`を指定したものとして取り扱われます。
    * `directives.*.agent`
        * 入力として用いるログ ファイルを生成したエージェント（専用ブラウザーやプロキシーなど）を指定します。
        * 型: `string`
            * `"Manual"`でエージェントなし（手入力したログを使う）
            * `"Logbook"`で *航海日誌*
            * `"LogbookEx"`で *航海日誌拡張版*
            * `"SandanshikiKanpan"`で *三段式甲板*
            * `"KCRDB"`で *KCRDB*
    * `directives.*.relation`
        * グラフ化する情報（データ）の種類を指定します。
        * 型: `string`
            * `"Materials"`で資材
            * `"Ships"`で艦娘
    * `directives.*.chart`
        * グラフの種類を指定します。
        * 型: `string`
            * `"Line"`で折れ線グラフ
            * `"Candlestick"`でローソク足グラフ
            * `"Scatter"`で散布図
            * `"Histogram"`でヒストグラム
        * 情報（データ）の種類とグラフの種類には、特定の組み合わせ方があります。詳しくは[データとグラフの対応表](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Charts-(ja)#%E3%83%87%E3%83%BC%E3%82%BF%E3%81%A8%E3%82%B0%E3%83%A9%E3%83%95%E3%81%AE%E5%AF%BE%E5%BF%9C%E8%A1%A8)を確認してください。
    * `directives.*.option`
        * グラフの詳細を指定します。
            * 折れ線グラフで描画する資材の種類
            * ローソク足グラフで描画する資材の種類
            * ローソク足の期間の単位（年足・月足・週足・日足）
            * 艦娘の強さの指標（練度（レヴェル・経験値））
            * 艦娘の並び順（経験値順・着任（入手）順）
            * ……などなど
        * 型: `string`または`Array.<string>`（文字列を要素として持つ配列）
            * **詳しくは[グラフの詳細設定](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Charts-(ja)#%E3%82%B0%E3%83%A9%E3%83%95%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A8%AD%E5%AE%9A)を確認してください。**
* `notice`
    * ジョブ（一連の処理）の実行完了時に通知するかどうかを指定します。
        * 通知内容は、[`directives`](#directives) のJSON表現です。
        * [`directives.*.ignore`](#directives.%2A.ignore) が`true`である命令は、`null`で上書きして表現されます。
    * 型: `boolean`
        * `true`で通知します。
        * `false`で通知しません。
    * `null`を指定した場合には、`false`を指定したものとして取り扱われます。
    * GUIで（`wscript.exe`で）実行した場合にはダイアログ ボックスに、CLIで（`cscript.exe`で）実行した場合には標準出力に、それぞれ表示します。
* `agent`: エージェント（専用ブラウザーやプロキシーなど）の設定です。
    * `agent.Manual`: 手入力したログのための設定です。手入力したログを使わない場合は **省略可能** です。
        * `agent.Manual.path`: パスの設定です。
            * `agent.Manual.path.Materials`
                * 資材履歴ログ ファイルの[パス](#%E3%83%91%E3%82%B9)を指定します。
                * 型: `string`
                    * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`"./materials.csv"`としています。
                    * 配布物に同梱しているログファイルの見本は`"./materials-sample.csv"`にありますので、ファイル名を変えるなどしてお使いいただけます。
            * `agent.Manual.path.Ships`
                * 艦娘一覧ファイルの[パス](#%E3%83%91%E3%82%B9)を指定します。
                * 型: `string`
                    * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`"./ships.csv"`としています。
                    * 配布物に同梱しているログファイルの見本は`"./ships-sample.csv"`にありますので、ファイル名を変えるなどしてお使いいただけます。
    * `agent.Logbook`: *航海日誌* の設定です。 *航海日誌* を使わない場合は **省略可能** です。
        * `agent.Logbook.path`: パスの設定です。
            * `agent.Logbook.path.Materials`
                * 資材履歴ログ ファイルの[パス](#%E3%83%91%E3%82%B9)を指定します。
                * 型: `string`
                    * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`"../logbook/資材ログ.csv"`としています。
            * `agent.Logbook.path.Ships`
                * 艦娘一覧ファイルの[パス](#%E3%83%91%E3%82%B9)を指定します。
                * 型: `string`
                    * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`"../logbook/所有艦娘一覧.csv"`としています。
    * `agent.LogbookEx`: *航海日誌拡張版* の設定です。 *航海日誌拡張版* を使わない場合は **省略可能** です。
        * `agent.LogbookEx.path`: パスの設定です。
            * `agent.LogbookEx.path.Materials`
                * 資材履歴ログ ファイルの[パス](#%E3%83%91%E3%82%B9)を指定します。
                * 型: `string`
                    * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`"../logbookex/資材ログ.csv"`としています。
            * `agent.LogbookEx.path.Ships`
                * 艦娘一覧ファイルの[パス](#%E3%83%91%E3%82%B9)を指定します。
                * 型: `string`
                    * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`"../logbookex/所有艦娘一覧 1.csv"`としています。
    * `agent.SandanshikiKanpan`: *三段式甲板* の設定です。 *三段式甲板* を使わない場合は **省略可能** です。
        * `agent.SandanshikiKanpan.path`: パスの設定です。
            * `agent.SandanshikiKanpan.path.*`
                * 資材履歴ログ ファイルの[パス](#%E3%83%91%E3%82%B9)を指定します。
                    * `"Fuel"`（燃料）・`"Ammunition"`（弾薬）・`"Steel"`（鋼材）・`"Bauxite"`（ボーキサイト）・`"Repair"`（高速修復材）・`"Construction"`（高速建造材）・`"Development"`（開発資材）のそれぞれについて指定します。
                * 型: `string`
                    * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`"%LocalAppData%/SandanshikiKanpan.*.0.4.dat"`としています。
    * `agent.KCRDB`: *KCRDB* の設定です。 *KCRDB* を使わない場合は **省略可能** です。
        * `agent.KCRDB.path`: パスの設定です。
            * `agent.KCRDB.path.Materials`
                * 資材履歴ログ ファイルの[パス](#%E3%83%91%E3%82%B9)を指定します。
                * 型: `string`
                    * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`"../KCRDB/KCRDB-materialhistory.log"`としています。
            * `agent.KCRDB.path.Ships`
                * 艦娘一覧ファイルの[パス](#%E3%83%91%E3%82%B9)を指定します。
                * 型: `string`
                    * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`"../KCRDB/KCRDB-ships.csv"`としています。
* `relation`: データの設定です。
    * `relation.values`: **省略可能**
        * グラフに描画する数値について、ある時点のある資材について複数の値がログ ファイルに記述されている場合（ *KCRDB* の資材履歴など）に、どの値を使うかを指定します。
        * 型: `string`
            * `"High"`で最高値
            * `"Average"`で平均値（小数点以下は四捨五入されます）
            * `"Low"`で最低値
        * 省略した場合や、`null`または上記以外の文字列を指定した場合は、`"Low"`を指定したものとして取り扱われます。
    * <span id="relatoin.duration">`relation.duration`</span>: **省略可能**
        * グラフに描画する期間を、過去n日分として指定します。
        * 型: `number`
            * 例: `7`（7日分）, `30`（30日分）
        * `null`の場合、下記の [`relation.inception`](#relation.inception)と [`relation.expiration`](#relation.expiration)で明示的に指定します。
            * なお、 **全期間を指定したい場合** には、この`relation.duration`と、`relation.inception`と、`relation.exception`の全てを`null`に指定します。
        * 小数点以下を指定した場合は、値が整数に切り上げられます（ [`Date#setDate()`](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Date/setDate)の仕様によります）。
    * <span id="relation.inception">`relation.inception`</span>: **省略可能**
        * グラフに描画する期間の始期を明示的に指定します。
        * 型: `string`
            * ローカル日時を`"YYYY/MM/DD HH:MM:SS"`形式で指定します。例: `"2013/04/23 00:00:00"`
        * 省略した場合や、`null`を指定した場合には、協定世界時（UTC）`1970/01/01 00:00:00`相当のローカル日時（日本標準時では、`1970/01/01 09:00:00`）を指定したものとして取り扱われます（ [`Date()`](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Date)の仕様によります）。
        * [`relation.duration`](#relation.duration)の値が`null` **以外** の場合は、この設定にかかわらず、 [`relation.duration`](#relation.duration) から算出された日時が始期となります。
        * 実行環境（あなたのPCなど）のタイム ゾーンが日本標準時（JST）でない場合（日本国以外に設置されたコンピューターで実行した場合など）も、艦これサーヴァーのタイム ゾーン（JST）にかかわらず、ローカル日時を指定してください。
    * <span id="relation.expiration">`relation.expiration`</span>: **省略可能**
        * グラフに描画する期間の満期を明示的に指定します。
        * 型: `string`
            * ローカル日時を`"YYYY/MM/DD HH:MM:SS"`形式で指定します。例: `"2038/01/19 12:14:07"`
        * 省略した場合や、`null`を指定した場合には、現在日時を指定したものとして取り扱われます。
        * [`relation.duration`](#relation.duration)の値が`null` **以外** の場合は、この設定にかかわらず、現在日時が満期となります。
        * 実行環境（あなたのPCなど）のタイム ゾーンが日本標準時（JST）でない場合（日本国以外に設置されたコンピューターで実行した場合など）も、サーヴァーのタイム ゾーン（JST）にかかわらず、ローカル日時を指定してください。
* `chart`: グラフの設定です。
    * `chart.path`: グラフ関連のパスの設定です。
        * `chart.path.template`
            * 雛形ファイルが格納されているディレクトリー（フォルダー）を指定します。
            * 型: `string`
                * [パス](#%E3%83%91%E3%82%B9)を指定します。
                * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`"template"`としています。
        * `chart.path.chart`
            * グラフ ファイルを出力するディレクトリー（フォルダー）を指定します。
            * 型: `string`
                * [パス](#%E3%83%91%E3%82%B9)を指定します。
                * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`"chart"`としています。
    * `chart.redraw`: **省略可能**
        * グラフ ファイルを開いているブラウザーのウィンドウ サイズが変化した時に、グラフを再描画するかどうかを指定します。
        * 型: `boolean`
            * `true`で再描画します。
            * `false`で再描画しません。ウィンドウ サイズが変化した時に、グラフを再描画したい場合は、グラフ ファイルを手動で再読込します。
        * 特定のブラウザーで特定の設定がなされていると、再描画のループが発生しえます。その場合には閲覧に堪えないため、この設定を無効（`false`）にしてください。
        * 省略した場合や、`null`を指定した場合には、`false`を指定したものとして取り扱われます。
    * `chart.continuous`: **省略可能** **`0.2.0-beta`以降**
        * 資材グラフ（折れ線グラフとローソク足グラフ）について、横軸（時間軸）の間隔を一定にするかどうかを指定します。
        * 型: `boolean`
            * `true`で連続値（時間軸を一定にする）として描画します。
                * グラフの横軸は一定の時間間隔に従って描画されるようになります。
            * `false`で離散値（時間軸を一定にしない）として描画します。
                * グラフの横軸は不連続の値となります。
        * 省略した場合や、`null`を指定した場合には、`false`を指定したものとして取り扱われます。
        * `true`にすると、縦補助線が自動で引かれます。
            * この刻み値の設定方法は、現在はありません。
        * `true`にすると、環境（お使いのコンピューターやブラウザーの性能）やデータ量によっては、グラフ ファイルを開いてからグラフが描画されるまで、少しだけ余分に時間が掛かるようになります。
        * [APIドキュメント](https://google-developers.appspot.com/chart/interactive/docs/customizing_axes#Discrete_vs_Continuous)もご覧ください。具体的には以下のようになります。
            * 取得したデータの単位時間あたりの量（ログの行数）は、ゲームの操作頻度（母港に戻った頻度）によって変化し得ます。例えば睡眠中や仕事中はログが一行も増えません。
            * 能動的な資材の獲得（遠征・任務・資材課金など）や消費（出撃・開発・大型艦建造など）をしない場合、自然回復を示す線の傾きは、`true`では一定に、`false`では可変になります。
            * 「ログ取得開始日には張り付いていて20行のログを残し、次の日には放置気味で2行のログのみ残している」場合の挙動は以下の通りです。
                * `true`では横軸の前半に20データを、後半に2データをまばらに描画します。
                * `false`では横軸全体に22データを均等に割り振って描画します。
    * `chart.hollowIsRising`: **省略可能**
        * ローソク足グラフのローソク足について、終値が始値よりも高い（上昇局面であった）ときに陽線として描画するかどうかを指定します。
        * 型: `boolean`
            * `true`で陽線（白抜き）として描画します。
            * `false`で陰線（塗り潰し）として描画します。
        * 省略した場合や、`null`を指定した場合には、`false`を指定したものとして取り扱われます。
        * 東アジア圏（日・中/台・韓など）では`true`が[妥当です](https://en.wikipedia.org/wiki/Candlestick_chart#Candlestick_chart_topics)。一方、その他の地域では`false`が妥当です。
    * `chart.Materials`: 資材（基本資材と消耗品）共通の設定です。
        * `chart.Materials.Horizontal`: **省略可能** 横軸（日時）の設定です。
            * `chart.Materials.Horizontal.step`: **省略可能** **`0.2.0-beta`以降**
                * 縦線（横軸の格子線）の刻み値を指定します。
                    * `chart.continuous`が`true`の場合のみ作用します。
                * 型: `string`
                    * `"Daily"`で一日（午前0時）ごと
                    * `"Weekly"`で月曜日（午前0時）ごと
                    * `"Monthly"`で一月（各月一日午前0時）ごと
                    * `"Yearly"`で一年（元旦の午前0時）ごと
                * 省略した場合や、`null`を指定した場合、グラフの描画範囲に合わせて適切な刻み値が採用されます。
                    * グラフの範囲が中長期にわたる場合、`"Weekly"`とすることをお勧めします。
            * `chart.Materials.Horizontal.minorGridlines`: **省略可能** **`0.2.0-beta`以降**
                * 縦線（横軸の格子線）の間に挟む縦補助線（横軸の補助格子線）の数を指定します。
                * 型: `number`
                    * 7分割したい場合は、`6`を指定します。
                * 省略した場合や、`0`または`null`を指定した場合には、横補助線を描画しません。
                * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`6`としています。`chart.Materials.horizontal.step`の`"Weekly"`と組み合わせることで、1週毎に縦線を、1日毎に縦補助線を、それぞれ引いています。
    * `chart.Resources`: 資材履歴グラフ（折れ線グラフとローソク足グラフ）の設定です。
        * `chart.Resources.withRepair`: **省略可能**
            * 資材履歴の折れ線グラフの出力を2軸にする（高速修復材（バケツ）の表示を追加する）かどうかを指定します。
            * 型: `boolean`
                * `true`で2軸にします（高速修復材を表示します）。
                * `false`で2軸にしません（高速修復材を表示しません）。
            * 省略した場合や、`null`を指定した場合には、`false`を指定したものとして取り扱われます。
            * 2軸目の各種の設定は`chart.Consumables.*`の設定に必ずしも準拠しません。これは横線を基本資材（燃料・弾薬・鋼材・ボーキサイト）に合わせるための措置です（そうでないと、横線が入り乱れて見難くなってしまいます）。
        * `chart.Resources.vertical`: 縦軸（資材の数量）の設定です。
            * `chart.Resources.vertical.level`: **省略可能**
                * 資材の自然回復上限値を、艦隊司令部レヴェルとして設定します。
                * 型: `number`
                    * 例: `80`, `115`, `120`など
                * 指定した艦隊司令部レヴェルに基づいて、資材の自然回復上限値を自動で計算し、グラフの補助線として描画します。
                * 省略した場合や、`0`や`null`を指定した場合は、補助線を描画しません。
                * 自然回復を無駄にしないように資材を使う場合などに、補助線は有用です。
            * <span id="chart.Resources.vertical.step">`chart.Resources.vertical.step`</span>: **省略可能**
                * 横線（縦軸の格子線）の刻み値を指定します。
                * 型: `number`
                    * 例: `5000`, `1000`など。
                * 省略した場合や、`null`を指定した場合、`chart.Resources.vertical.minimum`（最小値）と`chart.Resources.vertical.maximum`（最大値）の間を`chart.Resources.vertical.gridlines`で指定した本数で刻みます。
                    * グラフを定期的に閲覧する習慣がある場合は、できるだけ数値を指定することをお薦めします。
                    * 切りのいい数値を指定すると、グラフが見やすくなって便利です。
                    * 資材を6桁（10万や30万など）溜めた履歴をグラフ化すると、見本の設定値`5000`では刻み値が細かすぎるかもしれません。その場合は、`10000`や`50000`などの大きめの値とすることも検討してください。
            * `chart.Resources.vertical.maximum`: **省略可能**
                * 縦軸（資材の数量）について、描画範囲の上限を指定します。
                * 型: `number`
                    * 例: `20000`（[嘘やん……](https://www.google.co.jp/search?q=%E5%90%84%E8%B3%87%E6%9D%90%E4%BA%8C%E4%B8%87%E3%81%A7%E5%8D%81%E5%88%86%E3%81%AA%E3%81%AE%E3%82%88)）, `300000`など
                * 省略した場合や、`null`を指定した場合は、（実績値を元にして）最適な値が自動的に選択されます。
                    * 特別な意図がなければ、`null`を指定することをお薦めします。
                * [`chart.Resources.vertical.step`](#chart.Resources.vertical.step)が指定されている場合、最大値を超えるその最小倍数に切り上げられます。
            * `chart.Resources.vertical.minimum`: **省略可能**
                * 縦軸（資材の数量）について、描画範囲の下限を指定します。
                * 型: `number`
                    * 例: `0`, `10000`など
                * [`chart.Resources.vertical.step`](#chart.Resources.vertical.step)が指定されている場合、最小値以下のその最大倍数に切り上げられます。
                * 省略した場合や、`null`を指定した場合は、（実績値を元にして）最適な値が自動的に選択されます。
                * 備蓄と消費の振幅が激しい鎮守府の場合、尻に火が付いている状態を可視化するため、`0`を指定することをお薦めします。
                * 備蓄と消費が釣り合っている鎮守府で、振幅を敢えて強調したい場合には、`null`を指定しても構いません。
                * 備蓄が半ば趣味と化して、日々溜まっていく資材を見て悦に入りたい場合には、敢えて`0`を指定して、日々高くなっていく山を鑑賞するのも趣があって良いでしょう。
            * `chart.Resources.vertical.gridlines`: **省略可能**
                * 横線（縦軸の格子線）の数を指定します。
                * 型: `number`
                * 省略した場合や、`0`または`null`を指定した場合には、自動で横線が引かれます。このとき、[`chart.Resources.vertical.step`](#chart.Resources.vertical.step)が指定されていると、その刻み値毎に横線が引かれます。
                * `null`をお薦めします。
            * `chart.Resources.vertical.minorGridlines`: **省略可能**
                * 横線（縦軸の格子線）の間に挟む横補助線（縦軸の補助格子線）の数を指定します。
                * 型: `number`
                    * 5分割したい場合は、`4`を指定します。
                * 省略した場合や、`0`または`null`を指定した場合には、横補助線を描画しません。
                * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`4`としています。[`chart.Resources.vertical.step`](#chart.Resources.vertical.step)の`5000`と組み合わせることで、`5000`毎に横線を、`1000`毎に横補助線を、それぞれ引いています。
    * `chart.Consumables`: 消耗品履歴グラフの設定です。
        * `chart.Consumables.vertical`: 縦軸（資材の数量）の設定です。
            * <span id="chart.Consumables.vertical.step">`chart.Consumables.vertical.step`</span>: **省略可能**
                * 横線（縦軸の格子線）の刻み値を指定します。
                * 型: `number`
                    * 例: `100`など。
                * 省略した場合や、`null`を指定した場合には、`chart.Consumables.vertical.minimum`（最小値）と`chart.Consumables.vertical.maximum`（最大値）の間を`chart.Consumables.vertical.gridlines`で指定した本数で刻みます。
                    * グラフを定期的に閲覧する習慣がある場合は、できるだけ数値を指定することをお薦めします。
            * `chart.Consumables.vertical.maximum`: **省略可能**
                * 縦軸（資材の数量）について、描画範囲の上限を指定します。
                * 型: `number`
                    * 例: `1000`, `3000`など
                * `null`を指定した場合は、（実績値を元にして）最適な値が自動的に選択されます。
                    * 特別な意図がなければ、`null`を指定することをお薦めします。
                * [`chart.Consumables.vertical.step`](#chart.Consumables.vertical.step)が指定されている場合、最大値を超えるその最小倍数に切り上げられます。
                * 資材履歴グラフの2軸目でもこの設定は有効です。
            * `chart.Consumables.vertical.minimum`: **省略可能**
                * 縦軸（資材の数量）について、描画範囲の下限を指定します。
                * 型: `number`
                    * 例: `0`, `10000`など
                * [`chart.Consumables.vertical.step`](#chart.Consumables.vertical.step)が指定されている場合、最小値以下のその最大倍数に切り上げられます。
                * 省略した場合や、`null`を指定した場合には、（実績値を元にして）最適な値が自動的に選択されます。
                * 資材履歴グラフの2軸目でもこの設定は有効です。資材の下限を`0`とし、消耗品の下限は`null`として、高速修復材の振幅のみ目立たせるようなことも可能です。
            * `chart.Consumables.vertical.gridlines`: **省略可能**
                * 横線（縦軸の格子線）の数を指定します。
                * 型: `number`
                * 省略した場合や、`0`または`null`を指定した場合には、自動で横線が引かれます。このとき、[`chart.Consumables.vertical.step`](#chart.Consumables.vertical.step)が指定されていると、その刻み値毎に横線が引かれます。
                * `null`をお薦めします。
            * `chart.Consumables.vertical.minorGridlines`: **省略可能**
                * 横線（縦軸の格子線）の間に挟む横補助線（縦軸の補助格子線）の数を指定します。
                * 型: `number`
                    * 5分割したい場合は、`4`を指定します。
                * 省略した場合や、`0`または`null`を指定した場合には、横補助線を描画しません。
                * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`4`としています。[`chart.Consumables.vertical.step`](#chart.Consumables.vertical.step)の`100`と組み合わせることで、`100`毎に横線を、`20`毎に横補助線を、それぞれ引いています。
    * `chart.Ships`: 艦娘一覧の散布図の設定です。現在のところ、柱状グラフ（ヒストグラム）の設定はありません。
        * `chart.Ships.abbreviate`: **省略可能**
            * 艦種を略号で表示するか、そのまま表示するかを指定します。
            * 型: `boolean`
                * `true`で略号で表示します。
                    * `DD`, `駆逐`など。実際のラベルは言語毎に`legend.*.Ships.abbreviation`で指定します。
                * `false`で略号で表示しません（そのまま表示します）。
                    * `Destroyer`, `駆逐艦`など。実際のラベルは言語毎に`legend.*.Ships.classification`で指定します。
            * 省略した場合や、`null`を指定した場合には、`false`を指定したものとして取り扱われます。
        * `chart.Ships.mothballLevel`: **省略可能** **`0.1.0-alpha`以降**
            * 予備艦（ダブった艦娘など）をグラフに表示するか否かの閾値を、艦娘の練度（レヴェル）で指定します。
            * 型: `number`
                * `0`（全ての艦娘を表示）・`1`（レヴェル1以下の艦娘を非表示／レヴェル1超（2以上）の艦娘のみ表示）など
            * 省略した場合や、`null`を指定した場合には、`0`を指定したものとして取り扱われます。
        * `chart.Ships.backups`: **省略可能** **`0.2.0-beta`以降**
            * **玄人向けの設定です。** 風船図（バブル チャート）から除外したい「控えの艦娘」を、艦娘のID（`api_id`）で指定します。
                * IDはログや散布図のツール ティップで確認できます。
                * この指定は艦娘の練度（レヴェル）に基づく指定`chart.Ships.mothballLevel`と重複します。
                * 高い練度のオリョール クルージング用潜水艦娘は、散布図には「所有艦娘」として描画したとしても、錬成状況を確認したい風船図（バブル チャート）では除外したい場合などに便利です。`chart.Ships.mothballLevel`で高い練度を指定しなくても、個別の艦娘を除外指定できます。
                * 風船図（バブル チャート）以外のグラフ（散布図など）には作用しません。`chart.Ships.mothballLevel`をお使いください。
            * 型: `Array.<number>`
                * `[]`（除外指定しない）・`[88]`（IDが88の艦娘を除外指定）・`[2, 4, 11]`（IDが2・4・11の艦娘を除外指定）など
            * 省略した場合や、`null`を指定した場合には、`[]`を指定したものとして取り扱われます。
        * `chart.Ships.horizontal`: 横軸（着任順または経験値順）の設定です。
            * `chart.Ships.horizontal.step`: **省略可能**
                * 縦線（横軸の格子線）の刻み値を指定します。
                * 型: `number`
                    * 例: `10`など。
                * 省略した場合や、`null`を指定した場合には、`chart.Ships.horizontal.minimum`（最小値）と`chart.Ships.horizontal.maximum`（最大値）の間を`chart.Ships.horizontal.gridlines`で指定した本数で刻みます。
                    * グラフを定期的に閲覧に閲覧する習慣がある場合は、できるだけ数値を指定することをお薦めします。
            * `chart.Ships.horizontal.maximum`: **省略可能**
                * 横軸の最大値を、最大艦娘保有枠の値として指定します。
                * 型: `number`
                    * 例: `100`, `190`など。
                * 省略した場合や、`null`を指定した場合には、実際のデータから最大値を算出します。
            * `chart.Ships.horizontal.minimum`: **省略可能**
                * 横軸の最小値を、最大艦娘保有枠の値として指定します。
                * 型: `number`
                    * 例: `0`など。
                * 省略した場合や、`null`を指定した場合には、実際のデータから最小値を算出します。
            * `chart.Ships.horizontal.gridlines`: **省略可能**
                * 縦線（横軸の格子線）の数を指定します。
                * 型: `number`
                * 省略した場合や、`0`または`null`を指定した場合には、自動で縦線が引かれます。このとき、[`chart.Ships.horizonal.step`](#chart.Ships.horizontal.step)が指定されていると、その刻み値毎に縦線が引かれます。
                * `null`をお薦めします。
            * `chart.Ships.horizontal.minorGridlines`: **省略可能**
                * 縦線（横軸の格子線）の間に挟む縦補助線（横軸の補助格子線）の数を指定します。
                * 型: `number`
                    * 2分割したい場合は、`1`を指定します。
                * 省略した場合や、`0`または`null`を指定した場合には、縦補助線を描画しません。
                * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`1`としています。[`chart.Ships.horizontal.step`](#chart.Ships.horizontal.step)の`10`と組み合わせることで、`10`毎に縦線を、`5`毎に縦補助線を、それぞれ引いています。
        * `chart.Ships.vertical`: 縦軸（練度（レヴェル）または経験値）の設定です。
            * `chart.Ships.vertical.level`: **省略可能**
                * 縦軸の基線を、練度（レヴェル）で指定します。この値は、艦娘の育成状況を示す風船図で、戦力化された艦娘の閾値（戦力化された艦娘の数を、風船の大きさとして表現します）としても使います。
                * 型: `number`
                * 省略した場合や、`null`を指定した場合には、`0`を指定したものとして取り扱われます。
                * 基線に達していない艦娘でも、[`minimum`](chart.Ships.vertical.minimum)で指定したグラフの最小値を上回れば、グラフに描画されます。
                * 実戦投入可能な練度の目安として用いることをお薦めします。一般的に、体感では回避・命中がレヴェル`70`程度から安定し始めると言われています。<sup>\[要出典\]</sup>
            * <span id="chart.Ships.vertical.step">`chart.Ships.vertical.step`</span>: **省略可能**
                * 横線（縦軸の格子線）の刻み値を指定します。
                * 型: `number`
                    * 例: `5`, `10`など。
                * 省略した場合や、`null`を指定した場合には、`chart.Ships.vertical.minimum`（最小値）と`chart.Ships.vertical.maximum`（最大値）の間を`chart.Ships.vertical.gridlines`で指定した本数で刻みます。
            * `chart.Ships.vertical.maximum`: **省略可能**
                * 縦軸の最大値を、練度（レヴェル）で指定します。
                * 型: `number`
                * 省略した場合や、`null`を指定した場合には、実際のデータから最大レヴェルを算出します。
                * [`chart.Ships.vertical.step`](#chart.Ships.vertical.step)が指定されている場合、最大値を超えるその最小倍数に切り上げられます。
                * オプションが`Experiences`である場合、指定したレヴェルに相当する経験値に読み替えられます。
            * <span id="chart.Ships.vertical.minimum">`chart.Ships.vertical.minimum`</span>: **省略可能**
                * 縦軸の最小値を、練度（レヴェル）で指定します。
                * 型: `number`
                * 省略した場合や、`null`を指定した場合には、実際のデータから最小レヴェルを算出します。
                * [`chart.Ships.vertical.step`](#chart.Ships.vertical.step)が指定されている場合、最小値以下のその最大倍数に切り下げられます。
                * オプションが`Experiences`である場合、指定したレヴェルに相当する経験値に読み替えられます。
            * `chart.Ships.vertical.gridlines`: **省略可能**
                * 横線（縦軸の格子線）の数を指定します。
                * 型: `number`
                    * 縦軸全体を2分割したい場合は、`1`を指定します。
                * 省略した場合や、`null`または`0`を指定した場合には、[`chart.Ships.vertical.step`](chart.Ships.vertical.step)に基づいて、横線を自動で描画します。
                    * 特別な意図がなければ、`null`を指定することをお薦めします。
            * `chart.Ships.vertical.minorGridlines`: **省略可能**
                * 横線（縦軸の格子線）の間に挟む横補助線（縦軸の補助格子線）の数を指定します。
                * 型: `number`
                    * 2分割したい場合は、`1`を指定します。
                * 省略した場合や、`0`または`null`を指定した場合には、横補助線を描画しません。
                * オプションが`Experiences`である場合、横補助線を描画しません。
                    * その代わり、[`chart.Ships.verticalstep`](chart.Ships.vertical.step)を細分して表示します。
                        * 例えば`chart.Ships.vertical.step`が`10`・`chart.Ships.vertical.minorGridlines`が`1`の場合、`chart.Ships.vertical.step`に`5`を指定したものとして取り扱われます。
                        * 細分後の`chart.Ships.vertical.step`の小数点以下は切り捨てられます。
                    * これにより、`Levels`の場合と同様の格子線を実現しています。
                * 配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)では`1`としています。[`chart.Ships.vertical.step`](chart.Ships.vertical.step)の`10`と組み合わせることで、オプションが`Levels`であれば10レヴェル毎に横線・5レヴェル毎に横補助線を、オプションが`Experiences`であれば5レヴェル毎に横線を、それぞれ引いています。
* `locale`
    * グラフの（凡例などの）言語を指定します。
    * 型: `string`
        * `"ja"`で日本語
        * `"en"`で英語
    * その他の言語を指定した場合、必ず[`legend`](#legend)以下に新たに設定を加えてください。
        * 例: `"eo"`（エスペラント）を指定した場合、`legend.eo.*`の完全なオブジェクトが必要です。
    * 実際のラベルは言語毎に[`legend`](#legend)で指定します。
* <span id="legend">`legend`</span>: グラフの凡例の設定です。
    * `legend.*.dateTime`
        * 各グラフの日時のラベルを指定します。
        * 型: `string`
    * `legend.*.Resources`: 資材履歴グラフ（折れ線グラフとローソク足グラフ）の凡例の設定です。
        * `legend.*.Resources.title`
            * 題名を指定します。
            * 型: `string`
        * `legend.*.Resources.Fuel`, `legend.*.Resources.Ammunition`, `legend.*.Resources.Steel`, `legend.*.Resources.Bauxite`
            * 各資材のラベルを指定します。
            * 型: `string`
    * `legend.*.Consumables`: 消耗品履歴グラフ（折れ線グラフとローソク足グラフ）の凡例の設定です。
        * `legend.*.Consumables.title`
            * 題名を指定します。
            * 型: `string`
        * `legend.*.Consumables.Repair`, `legend.*.Consumables.Construction`, `legend.*.Consumables.Development`
            * 各資材の凡例を指定します。
            * 型: `string`
    * `legend.*.Ships`: 艦娘一覧（散布図と柱状グラフ（ヒストグラム））の凡例の設定です。
        * `legend.*.Ships.title`
            * 題名の共通部分を指定します。
            * 型: `string`
        * `legend.*.Ships.Levels`
            * 題名の接尾辞（練度（レヴェル））を指定します。
            * 型: `string`
        * `legend.*.Ships.Experiences`
            * 題名の接尾辞（経験値）を指定します。
            * 型: `string`
        * `legend.*.Ships.classification.*`
            * 艦種名のラベルを指定します。
            * 型: `string`
        * `legend.*.Ships.abbreviation.*`
            * 艦種略号のラベルを指定します。
            * 型: `string`

TODO: グラフの画像を使って、設定項目が効く箇所を図示する予定です。


文法の注意点
------------

JSONは、[初期化ファイル（INIファイル）](http://ja.wikipedia.org/wiki/INI%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)や[YAML (YAML Ain't Markup Language)](http://ja.wikipedia.org/wiki/YAML)などの書式と異なり、人間による読み書きに必ずしも優れていない、厳格な文法を備えています。

JSONには、直感的でない記述や、間違えやすい記述など、いくつかの注意点があります。また、このシステムは[CoC: Convention over Configuration（設定より規約）](http://ja.wikipedia.org/wiki/%E8%A8%AD%E5%AE%9A%E3%82%88%E3%82%8A%E8%A6%8F%E7%B4%84)の方針を採用しているため、記述に一定の決まり事が存在します。

配布物に同梱している[設定ファイル（の見本）](https://github.com/gardejo/js-kancolle-logistics-visualizer/blob/master/configuration.json)を参考にしたり、上記の仕様を確認したりすれば、基本的には問題は起きえません。設定ファイル関連でエラーが出たり、システムを意図したとおりに動かせなかったりした場合には、今一度、以下の内容をご確認ください。

* 注釈（コメント）の記載や、記述の無効化（コメント アウト）はできません。
    * JavaScriptと異なり、`/* ... */`や`// ...`のようなコメントを含めることができません。
    * コメントが必要な場合は、既存のキーと衝突しないキーの値として記載してください。
        * 例えば、`"__comment__" : "コメント"`などとしてコメントを記載します。
        * 例えば、`"language" : "en"`を`"__language" : "en"`として無効化し、その代わりに`"language" : "ja"`と記載します。
* `Object`の要素（キーと値の組）は順不同です。
* `Array`（配列）の要素には順序関係があります。
* `Object`や`Array`のプロパティー（要素）の末尾に、`,`（カンマ）は **付与できません** 。
    * 付与すると文法違反となります。
        * `SyntaxError: 識別子、文字列または数がありません。`（英語環境では`Expected identifier, string or number`）というエラーが帰るでしょう。
* キーの文字列は`""`（ダブル クォーテーション）で **括ります** 。
    * 括らないと文法違反となります。
        * `SyntaxError: JSON.parse`というエラーが帰るでしょう。
    * JavaScript等では括らなくても動作しますが、JSONでは必ず括る必要があります。
* `boolean`を意味する`true`, `false`は、`""`で **括りません** 。
    * 括ると`"true"`や`"false"`という`string`として解釈されるので、真偽値で評価すると常に`true`となり、システムがあなたの意図通りには稼働しません。
* 無指定を意味する`null`は`""`で **括りません** 。
    * 括ると`"null"`という`string`として解釈されるので、大抵の場合はシステムがあなたの意図通りには稼働しません。
* `number`は`""`で **括りません** 。
    * 括ると`"58"`という`string`として解釈されるので、大抵の場合はシステムがあなたの意図通りには稼働しません。
        * 例えば`"58" + 110`という処理があれば、結果は`168`でも`"168"`でもなく`"58110"`となります。
* `string`は`""`で **括ります** 。
    * 括らないと文法違反となります。
        * `SyntaxError: JSON.parse`というエラーが帰るでしょう。
* `"..."`や`{...}`や`[...]`の、引用符や括弧の対応漏れがないか、確認してください。
* 全角と半角は *区別されます* 。
    * 例えば`"Ｍａｔｅｒｉａｌｓ"`ではなく`"Materials"`と指定する必要があります。<del>著者は全角英数字を見ると蕁麻疹を発症します。</del>
* 大文字と小文字は *区別されます* 。
    * 例えば`"materials"`ではなく`"Materials"`と指定する必要があります。
* 単数形と複数形を混同しないようにしてください。
    * 例えば`"Material"`ではなく`"Materials"`と指定する必要があります。


パス
----

### パスの指定方法

設定ファイル・ログ ファイル・雛形ファイル・グラフ ファイルのパス（所在）は、絶対パスと相対パスのどちらでも指定できます。

パスの区切り文字は`/`（半角スラッシュ）です。`\\`（半角バック スラッシュ）にしなくて結構です。

#### 絶対パス

* `C:/path/to/foo.txt`
    * `C:`ドライヴ以下、`path`ディレクトリー（フォルダー）以下、`to`ディレクトリー（フォルダー）にある`foo.txt`を指定しています。
* TODO: UNCパス
* TODO: URI

#### 相対パス

* `a.txt`または`./a.txt`
    * 基点と同じディレクトリー（フォルダー）にある`a.txt`を指定しています。
* `b/c.txt`または `./b/c.txt`
    * 基点のディレクトリー（フォルダー）以下、`b`ディレクトリー（フォルダー）にある`c.txt`を指定しています。
* `../d/e.txt`
    * 基点の親ディレクトリー（フォルダー）以下、`d`ディレクトリー（フォルダー）にある`e.txt`を指定しています。

#### パスの区切り文字の補足

パスの区切り文字を`/`（半角スラッシュ）ではなく`\`（半角バック スラッシュ（フォントによっては半角エン サイン））とすることも可能ですが、その場合は`\\`のように **必ず二重に記述する** 必要があります。

これは、`\`がエスケープ記号であるため、後続する文字との組み合わせで、意図していたものと違う設定になってしまうことがあるためです。例えば、`C:\ijn\bb\nagato`という謎のパスがあったとして、それをそのまま`"C:\ijn\bb\nagato"`と記載すると、`\b`がバック スペース・`\n`が改行として扱われたり、`\i`が無視されて単なる`i`として扱われるため、

```
C:ijnb
agato
```

のように解釈されてしまいます。必ず`"C:\\ijn\\bb\\nagato"`と指定してください。

### 注意点

* 本体（Windowsスクリプト ファイル`visualizer.wsf`）をダブルクリックするなどしてGUIで実行する場合、相対パスの基点は本体のあるディレクトリー（フォルダー）となります。
* 本体（Windowsスクリプト ファイル`visualizer.wsf`）をCLIで実行する場合、相対パスの基点はカレント ディレクトリーとなります。
* 出力先のディレクトリー（フォルダー）は、事前に作成しておいてください。
* 必要に応じて、適切な権限を付与しておいてください。
    * 設定ファイル・ログ ファイル・雛形ファイルは読み取り権限、グラフ ファイルは書き込み権限が必要です。
    * 通常は特段意識せずとも適切な権限がありますので心配ありません。
    * NAS・外付けHDD・ファイル サーヴァーなどにあるファイルを取り扱う場合などに、意識しておいてください。
    * タスク スケジューラにタスクを登録する場合には、特に注意が必要です。実行ユーザーを自分や`Administrator`にするか、或いは実行ユーザーについて関係するファイルに対して適切な権限を付与してください。

### エージェントのログ出力先の補足

[余談ですが](http://ja.wikipedia.org/wiki/%E5%8F%B8%E9%A6%AC%E9%81%BC%E5%A4%AA%E9%83%8E#.E7.89.B9.E5.BE.B4)、 *航海日誌* のログ出力先ディレクトリー（フォルダー）を *Dropbox* の同期先ディレクトリー（フォルダー）にしておくと、自宅のPCと出先のタブレットPCとの間でログを共有できて色々捗ります。

[余談を続けますと](http://ja.uncyclopedia.info/wiki/%E5%8F%B8%E9%A6%AC%E9%81%BC%E5%A4%AA%E9%83%8E)、 *KCRDB* の場合は出力先を指定できませんが、 *Dropbox* の同期先ディレクトリー（フォルダー）に置いたファイルへのシンボリック リンクを`KCRDB.exe`のあるディレクトリー（フォルダー）に作ることで対応できます。常時同期ではなく *KCRDB* を終了した時点で同期が始まります。リンクの向きを逆にするとうまく同期できませんのでお気を付けください。


展望
----

このシステムは現在はβ版の段階にあるため、設定ファイルの構成が今後変わる可能性があります。