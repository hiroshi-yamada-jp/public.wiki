# VSCode
- 公式：[[Visual Studio Code]](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)
  - Microsoft:Learn:[[Visual Studio Code を使用して Docker コンテナーを開発環境として使用する]](https://docs.microsoft.com/ja-jp/learn/modules/use-docker-container-dev-env-vs-code/)

### 参考情報
- Qiita:[[Visual Studio Code(VSCode)の初期設定]](https://qiita.com/ucan-lab/items/daba38a597ab9c982de2)
- Qiita:[[VSCode に必ず入れておきたい拡張機能]](https://qiita.com/ucan-lab/items/e85931bf8276da43cc97)
- Qiita:[[VS CodeでDocker開発コンテナを便利に使おう]](https://qiita.com/Yuki_Oshima/items/d3b52c553387685460b0)

- Zenn:[[VSCodeでSwaggerViewerを導入する]](https://zenn.dev/nekoniki/articles/acd946cc349d1e)
- Zenn:[[VScodeでOpenAPIを書くために便利なプラグイン一覧]](https://zenn.dev/s_t_pool/articles/954dfe51b950c18d08e9)


-------------------------
## VSCodeでPlantUMLを利用する

### 参考情報
- 公式：[PlantUML 概要](https://plantuml.com/ja/)
- Qiita: [PlantUML Cheat Sheet](https://qiita.com/ogomr/items/0b5c4de7f38fd1482a48)

テキストベースの独自記述言語で各種UML図等を記述可能なツール。

[UML図]
- シーケンス図、状態遷移図（ステートマシン図）、ユースケース図
- クラス図、オブジェクト図、アクティビティ図、コンポーネント図、配置図等

[その他]
- JSON data、YAML data
- Network diagram (nwdiag)
- ワイヤーフレーム
- アーキテクチャ図
- 仕様及び記述言語 (SDL)
- Ditaa
- ガントチャート
- マインドマップ
- WBS図(作業分解図)
- AsciiMath や JLaTeXMath による、数学的記法
- ER図

<特徴>
- VSCodeのプラグインとして利用可能
- 表示結果をHTML/PDF等にも出力可能：
　画像表示した画面でマウスを右クリックするとメニューが表示されPDFや画像生成が可能

<備考>
- 設計ドキュメントツールとして必須レベルの完成度
- 各種チャートの記述例は、公式ドキュメント(https://plantuml.com/ja/)を参照


### VSCへのPlantUMLセットアップ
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


<参考資料>
- Qiita:[Visual Studio CodeでPlantUMLを使うメモ (Windows編)](https://gist.github.com/yoggy/bd68b3f1f55dbd742bea71424ca66564)


## PlanetUML記述例

### シーケンス図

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

---------------------------------------------

## VSCodeでSwaggerを利用する

<特徴>
- VSCodeのプラグインだけで利用可能で導入が簡単
- yamlファイルで記述されたOpenAPI文書をSwaggerドキュメントの表示・実行が可能　※　表示形式が素晴らしい


<参考資料>
- 公式：[Swagger Viewer](https://marketplace.visualstudio.com/items?itemName=Arjun.swagger-viewer)
- [Visual Studio CodeでSwagger viewerを導入する方法](https://qiita.com/ogomr/items/0b5c4de7f38fd1482a48)

<備考>　Swagger viewer類似ツールとして、以下も同様な機能を持つ
- 公式：[OpenAPI (Swagger) Editor](https://omathin.com/2020/08/01/visualstudiocode-swagge-viewer/)

### VSCへのSwagger Viewerセットアップ
1. VSCode をインストール
1. VSCodeに以下のアドオンを追加
    - Swagger Viewer : yaml形式のOpenAPIの表示
1. VSCodeを再起動
1. yamlファイルでopen APIを作成する
1. yamlファイルをSwagger Viewerで表示する。
　※　表示 > コマンドパレットを開き、"Preview Swagger"を入力する。
　※　または、ショートカットキー(Shift＋Alt+P)でも実行可能
