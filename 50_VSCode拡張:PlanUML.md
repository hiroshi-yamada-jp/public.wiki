## PlantUML公式：[PlantUML概要](https://plantuml.com/ja/)：　各種チャートの記述例を含む

### 概要: UML各種記法をテキストベースで記述でき、その表示結果をHTML/PDF等に出力可能
- UML:シーケンス図、状態遷移図、ユースケース図、クラス図、アクティビティ図、コンポーネント図等
- ファイル形式：JSON、YAML等
- その他：Network diagram、ワイヤーフレーム、仕様及び記述言語 (SDL)、ガントチャート、マインドマップ等

### セットアップ方法
参考: [[Windows] PlantUMLの環境を設定する](https://qiita.com/koara-local/items/e7a7a7d68a4f99a91ab1)
1. VSCode のインストール
2. Java(Adopt OpenJDK Ver8)のインストール: [Download](https://adoptopenjdk.net/) 
<br>　※ Open Javaサイトよりjava jdk 8をダウンロード、Oracle Java 8 でもおそらく動作可能
3. GraphVizのインストール: [Download](https://graphviz.org/download/)　※　Windows 10用のstable版を利用
4. VSCに以下のアドオンを追加
    - Markdown Preview Enhanced
    - PlantUML: PlantUML形式の表示：　PlantUMLサポート

### Tips

#### PlantUML:表示結果をHTML/PDFに出力する方法
- 図を表示させ、その表示画面上で右クリックし、出力形式を選択する
