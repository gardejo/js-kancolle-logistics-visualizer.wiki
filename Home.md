KanColle Logistics Visualizer
=============================

This Wiki describe [*KanColle Logistics Visualizer*](https://github.com/gardejo/js-kancolle-logistics-visualizer) in detail.

Note: [Japanese edition](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Home-(ja)) is available. （[日本語版](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Home-%28ja%29)があります）


Table of Contents
-----------------

* Home (This page) (or, [Japanese edition](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Home-%28ja%29))
    * [Feature](#feature)
    * [Contents of the Distribution](#contents-of-the-distribution)
    * [Environment](#environment)
    * [Dependencies](#dependencies)
    * [Installation](#installation)
    * [Usage](#usage)
    * [Uninstallation](#uninstallation)
* [Configurations](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Configurations) (or, [Japanese edition](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Configurations-%28ja%29))
* [Relations](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Relations) (or, [Japanese edition](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Relations-%28ja%29))
* [Charts](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Charts) (or, [Japanese edition](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Charts-%28ja%29))
* [Command Lines](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Command-Lines) (or, [Japanese edition](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Command-Lines-%28ja%29))
* [FAQ](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/FAQ) (or, [Japanese edition](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/FAQ-%28ja%29))


Feature
-------

...

### Gallery

#### Materials Chart

##### Line Chart of History of Resources (Fuel, Ammo, Steel and Bauxite) + Instant Repair

* *Logbook*: `{ "agent": "Logbook", "relation": "Materials", "chart": "Line", "option": "Resources" }`
* *Logbook Expanded Edition*: `{ "agent": "LogbookEx", "relation": "Materials", "chart": "Line", "option": "Resources" }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Materials", "chart": "Line", "option": "Resources" }`
* *Sandanshiki Kanpan*: `{ "agent": "SandanshikiKanpan", "relation": "Materials", "chart": "Line", "option": "Resources" }`

![Line chart of history of resources and repair](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Line.Resources.en.png)

##### Line Chart of History of Consumables (Instant Repair, Instant Construction and Development Material)

* *Logbook*: `{ "agent": "Logbook", "relation": "Materials", "chart": "Line", "option": "Consumables" }`
* *Logbook Expanded Edition*: `{ "agent": "LogbookEx", "relation": "Materials", "chart": "Line", "option": "Consumables" }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Materials", "chart": "Line", "option": "Consumables" }`
* *Sandanshiki Kanpan*: `{ "agent": "SandanshikiKanpan", "relation": "Materials", "chart": "Line", "option": "Consumables" }`

![Line chart of history of consumables](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Line.Consumables.en.png)

##### Weekly Candlestick Chart of Development Material

* *Logbook*: `{ "agent": "Logbook", "relation": "Materials", "chart": "Candlestick", "option": ["Development", "Weekly"] }`
* *Logbook Expanded Edition*: `{ "agent": "LogbookEx", "relation": "Materials", "chart": "Candlestick", "option": ["Development", "Weekly"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Materials", "chart": "Candlestick", "option": ["Development", "Weekly"] }`
* *Sandanshiki Kanpan*: `{ "agent": "SandanshikiKanpan", "relation": "Materials", "chart": "Candlestick", "option": ["Development", "Weekly"] }`

![Candlestick chart of weekly fluctuations of development material](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Candlestick.Development,Weekly.en.png)

##### Daily Candlestick Chart of Fuel

* *Logbook*: `{ "agent": "Logbook", "relation": "Materials", "chart": "Candlestick", "option": ["Fuel", "Daily"] }`
* *Logbook Expanded Edition*: `{ "agent": "LogbookEx", "relation": "Materials", "chart": "Candlestick", "option": ["Fuel", "Daily"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Materials", "chart": "Candlestick", "option": ["Fuel", "Daily"] }`
* *Sandanshiki Kanpan*: `{ "agent": "SandanshikiKanpan", "relation": "Materials", "chart": "Candlestick", "option": ["Fuel", "Daily"] }`

![Candlestick chart of daily fluctuations of fuel](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Materials.Candlestick.Fuel,Daily.en.png)


#### Ships (Combined Fleet Girls) Chart

##### Bubble Chart of Bench Strength (Condition of ships training by ship classification)

* *Logbook*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Bubble", "option": null }`
* *Logbook Expanded Edition*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Bubble", "option": null }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Bubble", "option": null }`

![Bubble Chart of Bench Strength](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Bubble.en.png)

##### Histogram of Levels of Ships

* *Logbook*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Histogram", "option": "Levels" }`
* *Logbook Expanded Edition*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Histogram", "option": "Levels" }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Histogram", "option": "Levels" }`

![Histogram of levels of ships](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Histogram.Levels.en.png)

##### Scatter Chart of Levels of Ships (Ascendant of Arrival)

* *Logbook*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Arrival"] }`
* *Logbook Expanded Edition*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Arrival"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Arrival"] }`

![Scatter chart of levels of ships, ascendant of arrival](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Levels,Arrival.en.png)

##### Scatter Chart of Levels of Ships (Descendant of Experience Points)

* *Logbook*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Experiences"] }`
* *Logbook Expanded Edition*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Experiences"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Scatter", "option": ["Levels", "Experiences"] }`

![Scatter chart of levels of ships, descendant of experiences](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Levels,Experiences.en.png)

##### Scatter Chart of Experience Points of Ships (Ascendant of Arrival)

* *Logbook*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Arrival"] }`
* *Logbook Expanded Edition*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Arrival"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Arrival"] }`

![Scatter chart of experiences of ships, ascendant of arrival](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Experiences,Arrival.en.png)

##### Scatter Chart of Experience Points of Ships (Descendant of Experience Points)

* *Logbook*: `{ "agent": "Logbook", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Experiences"] }`
* *Logbook Expanded Edition*: `{ "agent": "LogbookEx", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Experiences"] }`
* *KCRDB*: `{ "agent": "KCRDB", "relation": "Ships", "chart": "Scatter", "option": ["Experiences", "Experiences"] }`

![Scatter chart of experiences of ships, descendant of experiences](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/image/chart/0.2.0/Ships.Scatter.Experiences,Experiences.en.png)


Contents of the Distribution
----------------------------

It describes contents of the distribution file.

...


Installation
------------

To install this system,

1. If your Windows environment has no *WSH (Windows Script Host)* component, download it via [website of Microsoft](http://www.microsoft.com/en-us/search/DownloadResults.aspx?q=Windows%20Script%20%20Host) and install it.
    * Since it was built beforehand, the process is almost always not necessary.
    * If you do not understand it, skip the process for a while.
2. Decompress [the distribution (compressed file)](https://github.com/gardejo/js-kancolle-logistics-visualizer/releases/download/v0.2.0-beta/kclv-0.2.0-beta.zip) into suitable location.
    * When version upgrade, in the case that the author makes no particular reference in [a release note](https://github.com/gardejo/js-kancolle-logistics-visualizer/releases), overwrite copy the whole file.
        * **Do not overwrite** a configuration file `configuration.json` and a template directory (folder) `template`, **if you customize them**.
        * In case of any changes in a specification for a configuration (and you must rewrite it), the author will mention it on a release note.
3. Configure right the `configuration.json`, the configuration file. Please **refer to the [Wiki](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Configurations) page** for more details .
    * Configure a location of log files which input to, kinds and details of a chart which output to, etc.
    * *[@kcInputAux](https://twitter.com/kcInputAux)* wrote *[KCLV Config Generator](http://kancolle.s601.xrea.com/kclv/)*, a handy tool that lets us edit and output a configuration with Web browsers. Please use it!

...


Usage
-----

1. Prepare log files for visualization.
    * If you use manually inputted log:
        * Fill out designated forms as a materials history and a ships roster, and save `materials.csv` and `ships.csv` with reference to *the [Wiki](https://github.com/gardejo/js-kancolle-logistics-visualizer/wiki/Relations) page*.
    * If you use *Logbook* or *Logbook Expanded Edition*:
        * Materials log was outputted automatically as `資材ログ.csv`.
        * Output ships roster manually as `所有艦娘一覧.csv`.
            * Select `[所有艦娘一覧]` (Roster of owned ships) window - `[ファイル]` (File) menu - `[CSVファイルに保存]` (Output as CSV file) item.
    * If you use *KCRDB*:
        * Materials log was outputted automatically as `KCRDB-materialhistory.log`, if you turn on the `[設定]`(Configuration) window - `[ログ1]` (Log 1) tab - `[資源履歴を記録]` (Record materials history) check box.
        * Output ships roster manually such as `KCRDB-shiplist.csv` by any way of the following:
            * Turn on the `[CSV出力]` (CSV output) button - `[出力するCSVの選択]` (Select outputting CSV) window - `[所持している艦娘の一覧]` (Roster of owned ships) radio button, and press the `[OK]` button.
            * Right click `[全艦娘一覧]` (Roster of all ships) window or `[艦娘グループ]` (Ships group) window, and select `[表示中の艦娘一覧をCSVに出力]` (Output displaying ships roster as CSV) item in the context menu.
    * If you use *Sandanshiki Kanpan*:
        * Materials logs were outputted automatically as `fuel.0.4.dat`, `bullet.0.4.dat`, `steel.0.4.dat`, `bauxite.0.4.dat`, `burner.0.4.dat`, `bucket.0.4.dat` and `devMaterial.0.4.dat`.
2. Double click `visualizer.wsf` file.
3. Open a chart file which outputted to `chart` directory (folder), and browse a chart.

Note: It can be run via the [CLI (Command Line Interface)](https://github.com/gardejo/js-kancolle-logistics-visualizer/Command-Line).


Uninstallation
--------------

To uninstall this system,

1. Remove installed directory (folder). That is it for the uninstallation.
    * Please be assured of the process. The system does not touch your registry.
    * Chart files are outputted to `chart` directory (folder) under the installed directory (folder), in default configuration. If you need it, please save it to another location.
    * If you change the output location of charts by `configuration.json`, the configuration file, and if you do not need it, please remove also it.


Environment
-----------

Please keep in mind below:

* The system runs on *WSH (Windows Script Host)* environment on Microsoft Windows. A guest language is (not *JavaScript* but) *JScript* .
* I demonstrate this system in environments below:
    * Windows XP Professional (32bit, Japanese edition) + SP3
        * Note: Since it is goes to end of life, do not use it.
    * Windows Vista Home Premium (32bit, Japanese edition) + SP1
    * Windows 7 Ultimate (64bit, Japanese edition) + SP1
    * Windows 8.1 Professional (32bit, Japanese edition)
    * Windows 8.1 Professional (64bit, Japanese edition)
* The system includes `lib/polyfill.js`, a bridge library, to absorb the difference of specification between it and the latest ECMAScript.
* Since the system is/maybe compliant with the specification of latest ECMAScript, that you run it at *node.js* is not impossible, if you rewrite some processes about *ActiveX* .
* Your environment should be connected to the Internet for loading external libraries, when you run the system and you browse a outputted chart file.


Dependencies
------------

The system uses external script libraries below:

* These libraries will be downloaded automatically when running the system.
    * [JSON2](http://cdnjs.cloudflare.com/ajax/libs/json2/20130526/json2.min.js)
    * [JsRender](http://cdn.jsdelivr.net/jsrender/1.0.0beta/jsrender.min.js)
* This library will be downloaded automatically when browsing a chart file.
    * [Google Visualization API](https://developers.google.com/chart/interactive/docs/reference)
