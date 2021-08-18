- 公式：[PlantUML 概要](https://plantuml.com/ja/)  ※　詳細はこちらを参照
- Qiita: [PlantUML Cheat Sheet](https://qiita.com/ogomr/items/0b5c4de7f38fd1482a48)

## 概要
テキストベースの独自記述言語で各種記法（下記例）を記述可能なツール。
- UML:シーケンス図、状態遷移図、ユースケース図、クラス図、アクティビティ図、コンポーネント図等
- ファイル形式：JSON、YAML等
- その他：Network diagram、ワイヤーフレーム、仕様及び記述言語 (SDL)、ガントチャート、マインドマップ等
 
<特徴>
- VSCodeのプラグインとして利用可能
- 表示結果をHTML/PDF等にも出力可能：画像表示画面でマウスを右クリックするとメニューが表示されPDFや画像生成が可能

## VSCへのPlantUMLセットアップ方法
- 参考資料：Qiita:[Visual Studio CodeでPlantUMLを使うメモ (Windows編)](https://gist.github.com/yoggy/bd68b3f1f55dbd742bea71424ca66564)

1. VSCode のインストール
　[Download](https://code.visualstudio.com/)
1. Java(Adopt OpenJDK Ver8)のインストール: Graphvizの動作に必要
　[Download](https://adoptopenjdk.net/) 
　※ Open Javaサイトよりjava jdk 8をダウンロード、Oracle Java でも動作可能
1. GraphVizのインストール
　[Download](https://graphviz.org/download/)　※　stable版を利用
1. VSCに以下のアドオンを追加
    - Markdown Preview Enhanced
    - PlantUML: PlantUML形式の表示　※　これがPlantUML
    - OpenAPI (Swagger) Editor : yaml形式のOpenAPIの表示　※ これは別ツールだが併せてインストールすると便利

## PlanetUML利用方法
[PlantUML公式サイト](https://plantuml.com/ja/) を参照。以下に、記述例の一例を示す。

### シーケンス図

<pre>
```plantuml
@startuml
/' タイトル定義 '/
title シーケンス図#1 各種図形の例＆色付け＆コメント

/' 各種図形の定義 '/
participant participant as Foo #silver
actor       actor       as Foo1
boundary    boundary    as Foo2 #orange
control     control     as Foo3 #pink
entity      entity      as Foo4 #red
database    database    as Foo5 #lightblue
collections collections as Foo6 #white
queue       queue       as Foo7 #lightgreen

/' シーケンスの記述 '/
Foo -> Foo1 : To actor 
Foo -> Foo2 : To boundary
Foo -> Foo3 : To control
Foo -> Foo4 : To entity
Foo -> Foo5 : To database
Foo -> Foo6 : To collections
Foo -> Foo7: To queue
@enduml
```
</pre>

### 状態遷移図

<pre>
```plantuml
@startuml
/' タイトル定義 '/
title 状態遷移図#1

hide empty description
/' 状態定義 '/
Idle : Idle状態
Ready : Ready状態
Run : Run状態

/' 状態遷移 '/
[*] --> Idle
Idle -> Idle
Idle -> Ready
Ready -> Run
Run -> Ready
Ready --> [*]

@enduml
```
</pre>

### タイミングチャート
<pre>
```plantuml
@startuml
/' タイトル定義 '/
title タイミングチャート#1

robust "ウェブブラウザ" as WB
concise "ユーザ" as WU

@0
WU is アイドル
WB is アイドル

@100
WU -> WB : URL
WU is 要求中
WB is 処理中

@300
WB -> WU : 結果
WB is 待機
WU is 処理中

@600
WU is 完了

@enduml
```
</pre>

### json
<pre>
```plantuml
@startjson
#highlight "any_list"

{
"Numeric": 123,
"String ": "abc",
"Bool": false,
"String_list": ["v1a", "v2b", "v3c"],
"Bool_list": [true, false, true],
"any_list": ["string",10.53,true,null,["ABC",20]]
}
@endjson
```
</pre>

## ファイルのインポート
<pre>
1. CSVファイルのインポート
@import "dir1/file1.csv"

2. yamlファイルのインポート
@import "dir1/swagger.yaml"
</pre>

## Tips
### MarkDownファイルにStyleシートを適用

参考：[VSCodeのMarkdownPreviewEnhancedでPuppeteerを利用してPDF出力するとき用紙設定を行う方法](https://www.exceedsystem.net/2020/11/13/how-to-configure-pdf-export-options-in-mce-extension-of-vscode/)

ファイルの先頭に以下を記述する。xxx_style.lessは、自分で定義する。
<pre>
id: "xxx_style"
puppeteer:
  format: "A4"
---
@import "xxx_style.less"
</pre>


