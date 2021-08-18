## 参考
- 公式：[PlantUML 概要](https://plantuml.com/ja/) ※　各種チャートの記載例もあり
- Qiita: [PlantUML Cheat Sheet](https://qiita.com/ogomr/items/0b5c4de7f38fd1482a48)

## 概要
テキストベースの独自記述言語で各種記法（下記参照）を記述可能なツール。
- UML:シーケンス図、状態遷移図、ユースケース図、クラス図、アクティビティ図、コンポーネント図等
- ファイル形式：JSON、YAML等
- その他：Network diagram、ワイヤーフレーム、仕様及び記述言語 (SDL)、ガントチャート、マインドマップ等
 
<特徴>
- VSCodeのプラグインとして利用可能
- 表示結果をHTML/PDF等にも出力可能：
　画像表示した画面でマウスを右クリックするとメニューが表示されPDFや画像生成が可能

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
    - PlantUML: PlantUML形式の表示　※すばらしい
    - OpenAPI (Swagger) Editor : yaml形式のOpenAPIの表示　※すばらしい

## PlanetUML記述例
記載例は[PlantUML公式サイト](https://plantuml.com/ja/) を参照。
以下に、一例を示す。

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