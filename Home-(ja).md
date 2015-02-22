KanColle Logistics Visualizer
=============================

この文書は、[*KanColle Logistics Visualizer（艦これ 兵站図示儀）*](https://github.com/gardejo/js-kancolle-logistics-visualizer)についての説明書です。

Note: [English edition](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki) is (partially) available.


目次
----

* 基本文書（この文書です）
    * [特長](#%E7%89%B9%E9%95%B7)
    * [配布物の内容](#%E9%85%8D%E5%B8%83%E7%89%A9%E3%81%AE%E5%86%85%E5%AE%B9)
    * [環境](#%E7%92%B0%E5%A2%83)
    * [依存関係](#%E4%BE%9D%E5%AD%98%E9%96%A2%E4%BF%82)
    * [インストール](#%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
    * [使い方](#%E4%BD%BF%E3%81%84%E6%96%B9)
    * [アンインストール](#%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
* [設定](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Configurations-%28ja%29)
* [データ](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Relations-%28ja%29)
* [グラフ](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Charts-%28ja%29)
* [コマンド ライン](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Command-Lines-%28ja%29)
* [FAQ（よくある質問と回答）](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/FAQ-%28ja%29)


特長
----

* 簡単インストール・簡単実行
    * インストールはファイルを置いて数行の設定を施すだけ！
    * あとは毎回ワンクリックで実行できます
    * タスク スケジューラーに登録して定期的・自動的に実行するなど、活用の幅を拡げられます
* Google Visualization APIを駆使した多彩なグラフ
    * 兵站や育成計画の分析・検討も *Excel* 要らずです
    * 単なる画像ではない、インタラクティヴなグラフを描画できます
        * マウス オーヴァーやマウス クリックによる、点や線の強調表示ができます（複数箇所の強調も可能です）
            * 「期間内の資材の変化量はどのくらいか」「軽巡洋艦の育成状況を強調表示したい」などなど、活用法は自由自在
* グラフのカスタマイズも簡単・便利
    * 横線の本数や刻み値を自動かつ自然に（資源は切りのいい1000刻み、経験値も5レヴェル毎など）
        * 面倒な設定なしに自動で、かつ、人間が直感的に読みやすい、という二律背反を解決
    * かゆいところに手が届く親切設計
        * 設定ファイルで自由設定し、何となれば、雛形ファイルを変更可能です
* FLOSS（無料かつ自由なオープン ソース ソフトウェア）としてGitHubにて公開中
    * 誰でも、どんな使い方でも、無料で自由に使えます
    * 規約違反に当たるような怪しい処理を行っていないことが、誰でも確認できます
    * 制約が極端に少ないMITライセンスを採用しているので、改造も思いのままです

### ギャラリー

グラフ描画の命令について、詳しくは[グラフの詳細設定](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Charts-(ja)#%E3%82%B0%E3%83%A9%E3%83%95%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A8%AD%E5%AE%9A)を確認してください。

#### 資材（資源）グラフ

##### 基本資材（燃料・弾薬・鋼材・ボーキサイト）と高速修復材の折れ線グラフ

![Line chart of history of resources and repair](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Line.Resources.ja.png)

##### 消耗品（高速修復材・高速建造材・開発資材）の折れ線グラフ

![Line chart of history of consumables](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Line.Consumables.ja.png)

##### 開発資材のローソク足グラフ（週足）

![Candlestick chart of weekly fluctuations of development material](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Candlestick.Development,Weekly.ja.png)

##### 燃料のローソク足グラフ（日足）

![Candlestick chart of daily fluctuations of fuel](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Candlestick.Fuel,Daily.ja.png)


#### 艦娘グラフ

##### 艦娘の陣容の風船図（艦種毎の育成状況）

![Bubble Chart of Bench Strength](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Bubble.ja.png)

* 縦軸: 艦種の平均練度（レヴェル）を示します（予備艦を除いて算出しています）。
* 横軸: 艦種の総隻数を示します（予備艦を除いて算出しています）。
* 大きさ: 艦種の戦力化された（閾値の練度（レヴェル）以上の）艦娘の隻数を示します。
* 色: 錬成（戦力化）の達成率を示します（戦力化隻数を総隻数で割った商）。

##### 艦娘の練度（レヴェル）の柱状グラフ（ヒストグラム）

![Histogram of levels of ships](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Histogram.Levels.ja.png)

##### 艦娘の練度（レヴェル）の散布図（着任の昇順表示）

![Scatter chart of levels of ships, ascendant of arrival](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Levels,Arrival.ja.png)

##### 艦娘の練度（レヴェル）の散布図（経験値の降順表示）

![Scatter chart of levels of ships, descendant of experiences](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Levels,Experiences.ja.png)

##### 艦娘の経験値の散布図（着任の昇順表示）

![Scatter chart of experiences of ships, ascendant of arrival](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Experiences,Arrival.ja.png)

##### 艦娘の経験値の散布図（経験値の降順表示）

![Scatter chart of experiences of ships, descendant of experiences](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Experiences,Experiences.ja.png)


配布物の内容
------------

このプログラムを構成するすべてのファイルは、以下の通りです。

...

いずれも、文字コードはUTF-8（BOM付き）・改行コードはCR+LFです。これは、Windowsのメモ帳（notepad.exe）で編集されることを考慮したためです。


環境
----

以下の内容を心に留めておいてください。

* このシステムは *WSH（Windows Script Host）* 環境で稼働します。ゲスト言語は *JScript* です（ *JavaScript* ではありません）。
* 以下の環境での稼働実績があります。
    * Windows XP Professional （32ビット, 日本語版） + SP3
        * 註: Microsoftのサポートが終了しているので、使用しないでください。
    * Windows Vista Home Premium （32ビット, 日本語版） + SP1
    * Windows 7 Ultimate （64ビット, 日本語版） + SP1
    * Windows 8.1 Professional （32ビット, 日本語版）
    * Windows 8.1 Professional （64ビット, 日本語版）
* 最新の *ECMAScript* との仕様の相違点を吸収するため、橋渡し用のライブラリーとして `lib/polyfill.js` を同梱しています。
* *ECMAScript* 仕様に準拠している（つもりな）ので、一部の *ActiveX* 系の処理を書き換えれば、 *node.js* で稼働することも不可能ではありません。
* なお、このスクリプト実行時や、出力されたグラフ ファイルの閲覧時には、外部スクリプト ライブラリーの読み込みのために、インターネットに接続されている必要があります。


依存関係
--------

このシステムは以下の外部スクリプト ライブラリーを使います。

* 以下のライブラリーはこのシステムの実行時にCDNから自動的にダウンロードされます。
    * [JSON2](http://cdnjs.cloudflare.com/ajax/libs/json2/20130526/json2.min.js)
    * [JsRender](http://cdn.jsdelivr.net/jsrender/1.0.0beta/jsrender.min.js)
* 以下のライブラリーはグラフ ファイルの閲覧時に自動的にダウンロードされます。
    * [Google Visualization API](https://developers.google.com/chart/interactive/docs/reference)


インストール
------------

このシステムのインストール方法は以下の通りです。

1. お使いのWindows環境に *WSH（Windows Script Host）* コンポーネントが存在しなければ、[Microsoftのウェブサイト](http://www.microsoft.com/ja-jp/search/DownloadResults.aspx?q=Windows%20Script%20Host)からダウンロードしてインストールしてください。
    * ほとんどの場合は予め存在していますので、この手順は不要です。
    * 判らなければ、この手順は一旦飛ばしてください。
2. [配布物（圧縮ファイル）](https://github.com/gardejo/js-kancolle-logistics-visualizer/releases/download/v0.2.0-beta/kclv-0.2.0-beta.zip)を適当な場所へ展開（解凍）します。
    * 配布用の圧縮ファイルは、[リリース ノート](https://github.com/gardejo/js-kancolle-logistics-visualizer/releases)のページからもリンクを張っています。
        * GitHubの[KCLVホーム ページ](https://github.com/gardejo/js-kancolle-logistics-visualizer)の`Download ZIP`などのボタンからダウンロードできる圧縮ファイル（`js-kancolle-visualizer-*.zip`）は、 **開発者向け** のスナップ ショットです。これをダウンロード・展開（解凍）しても、開発環境（Git・Node.jsなど）がなければ実行できませんので、お気を付けください。
    * ヴァージョン アップの際は、[リリース ノート](https://github.com/gardejo/js-kancolle-logistics-visualizer/releases)で特別な言及がなければ、ファイルを全て上書きコピーしてください。
        * 設定ファイル`configuration.json`や雛形ディレクトリー（フォルダー）`template`を **カスタマイズしている場合** には、それらは **上書きしない** でください。
        * 設定ファイルの仕様に変更がある（カスタマイズしている設定ファイルを書き換える必要がある）場合は、その旨をリリース ノートで言及します。
3. **[説明書](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Configurations-(ja))を参考にして** 、設定ファイル `configuration.json` を適切に設定します。
    * 入力するログ ファイルの位置や、出力するグラフの種類・詳細などを設定します。
    * 設定内容をWebブラウザーで編集・出力できる便利なツール *[KCLV Config Generator](http://kancolle.s601.xrea.com/kclv/)* を、 *[@kcInputAux](https://twitter.com/kcInputAux)* さんにお作りいただきました。こちらも是非ご活用ください！

おすすめの配置を以下に示します。配布物に含まれる設定ファイルの見本でも、これを想定しています。

```
C:\path\to\kancolle\
    KCLV\
        visualizer.wsf ← 本体（これを実行します）
        configuration.json ← 設定ファイル
        chart\ ← グラフの出力先のフォルダー
            ...
        template\ ← グラフの雛形のフォルダー
            ...
        lib\
            kclv.js
            polyfill.js
        materials.csv ← 手動入力の資材履歴（任意）
        ships.csv ← 手動入力の艦娘一覧（任意）
        LICENSE
        README.html
    KCRDB\ ← KCRDBのフォルダー（任意）
        KCRDB.exe
        KCRDB-materialhistory.log ← KCRDBの資材履歴（自動出力）
        KCRDB-shiplist.csv ← KCRDBの艦娘一覧（手動出力）
        ...
    logbook\ ← 航海日誌のフォルダー（任意）（ログ出力先は設定で変更可）
        logbook.jar
        資材ログ.csv ← 航海日誌の資材履歴（自動出力）
        所有艦娘一覧.csv ← 航海日誌の艦娘一覧（手動出力）
        ...
    logbookex\ ← 航海日誌拡張版のフォルダー（任意）（ログ出力先は設定で変更可）
        logbook.exe
        logbook.jar
        資材ログ.csv ← 航海日誌の資材履歴（自動出力）
        所有艦娘一覧 1.csv ← 航海日誌の艦娘一覧（手動出力）
        所有艦娘一覧 2.csv ← 航海日誌の艦娘一覧（手動出力）
        所有艦娘一覧 3.csv ← 航海日誌の艦娘一覧（手動出力）
        所有艦娘一覧 4.csv ← 航海日誌の艦娘一覧（手動出力）
        ...
%LocalAppData%\
    SandanshikiKanpan\ ← 三段式甲板のログ出力先フォルダー（任意）
        log\
            bauxite.0.4.dat
            bucket.0.4.dat
            bullet.0.4.dat
            burner.0.4.dat
            devMaterial.0.4.dat
            fuel.0.4.dat
            steel.0.4.dat
```


使い方
------

1. 処理したいログ ファイルを用意します。
    * 手入力の場合
        * *[Wiki](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Relations-%28ja%29)* を参照して、資材履歴や艦娘一覧を所定の書式（CSV）で記述し、例えば`materials.csv`や`ships.csv`などのファイルに保存します。
    * *航海日誌* または *航海日誌拡張版* の場合
        * `資材ログ.csv`は、自動で出力されています。
        * `所有艦娘一覧.csv`は、手動で保存してください。
            * `[所有艦娘一覧]`ウィンドウの`[ファイル]`メニューから`[CSVファイルに保存]`アイテムを選択する
    * *KCRDB* の場合
        * 資材ログ`KCRDB-materialhistory.log`は、`[設定]`ウィンドウ - `[ログ1]`タブ - `[資源履歴を記録]`チェック ボックスをオンにすれば、自動で出力されます。
        * 所有艦娘一覧は、以下のいずれかの手段で、`KCRDB-shiplist.csv`などの名前で手動で保存してください。
            * `[CSV出力]`ボタン - `[出力するCSVの選択]`ウィンドウで`[所持している艦娘の一覧]`ラジオ ボタンをオンにして`[OK]`ボタンを押下する
            * `[全艦娘一覧]`ウィンドウまたは`[艦娘グループ]`ウィンドウを右クリックし、コンテキスト メニューから`[表示中の艦娘一覧をCSVに出力]`アイテムを選択する
    * *三段式甲板* の場合
        * 資材ログは、 `fuel.0.4.dat`・`bullet.0.4.dat`・`steel.0.4.dat`・`bauxite.0.4.dat`・`burner.0.4.dat`・`bucket.0.4.dat`・`devMaterial.0.4.dat`として、自動で出力されています。
2. `visualizer.wsf`ファイルをダブル クリックします。
3. `chart` ディレクトリー（フォルダー）に出力されたグラフ ファイルを開いて、グラフを閲覧します。

註: [CLI（コマンド ライン インターフェース）](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Command-Lines-%28ja%29)でも操作できます。


アンインストール
----------------

このシステムのアンインストール方法は以下の通りです。

1. インストールしたディレクトリー（フォルダー）を削除します。これだけで完了です。
    * レジストリーは一切触れていませんので、ご安心ください。
    * グラフ ファイルは、初期設定ではインストールしたディレクトリー（フォルダー）配下の `chart` ディレクトリー（フォルダー）に出力されています。これらが必要な場合は、別の場所に退避してください。
    * グラフ ファイルの出力先を設定ファイル `configuration.json` で変更していて、それらが不要な場合は、それらも併せて削除してください。
