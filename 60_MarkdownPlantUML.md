## 記述例
- 公式：[PlantUML 概要](https://plantuml.com/ja/)  ※　詳細はこちらを参照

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


