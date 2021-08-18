# VSCode
- 公式：[[Visual Studio Code]](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)
  - Microsoft:Learn:[[Visual Studio Code を使用して Docker コンテナーを開発環境として使用する]](https://docs.microsoft.com/ja-jp/learn/modules/use-docker-container-dev-env-vs-code/)

### 参考情報
- Qiita:[[Visual Studio Code(VSCode)の初期設定]](https://qiita.com/ucan-lab/items/daba38a597ab9c982de2)
- Qiita:[[VSCode に必ず入れておきたい拡張機能]](https://qiita.com/ucan-lab/items/e85931bf8276da43cc97)
- Qiita:[[VS CodeでDocker開発コンテナを便利に使おう]](https://qiita.com/Yuki_Oshima/items/d3b52c553387685460b0)


-------------------------
# VSCodeでPlantUMLを利用

### 参考情報
- 公式：[PlantUML概要](https://plantuml.com/ja/)：　各種チャートの記述例を含む

- Qiita:[PlantUML Cheat Sheet](https://qiita.com/ogomr/items/0b5c4de7f38fd1482a48)
- Qiita:[Visual Studio CodeでPlantUMLを使うメモ (Windows編)](https://gist.github.com/yoggy/bd68b3f1f55dbd742bea71424ca66564)
: インストール方法も記載

## 概要
テキストベースの独自記述言語で各種記法（下記例）を記述可能なツール。
- UML:シーケンス図、状態遷移図、ユースケース図、クラス図、アクティビティ図、コンポーネント図等
- ファイル形式：JSON、YAML等
- その他：Network diagram、ワイヤーフレーム、仕様及び記述言語 (SDL)、ガントチャート、マインドマップ等
 
<特徴>
- VSCodeのプラグインとして利用可能
- 表示結果をHTML/PDF等にも出力可能：画像表示画面でマウスを右クリックするとメニューが表示されPDFや画像生成が可能


## VSCへのPlantUMLセットアップ方法
1. VSCode のインストール: [Download](https://code.visualstudio.com/)
2. Java(Adopt OpenJDK Ver8)のインストール: [Download](https://adoptopenjdk.net/) 
　※ Open Javaサイトよりjava jdk 8をダウンロード、Oracle Java でもおそらく動作可能
3. GraphVizのインストール: [Download](https://graphviz.org/download/)　※　stable版を利用
4. VSCに以下のアドオンを追加
    - Markdown Preview Enhanced
    - PlantUML: PlantUML形式の表示：　PlantUMLサポート
    - OpenAPI (Swagger) Editor : yaml形式のOpenAPIの表示

## PlanetUML記述例
[[60_Markdown_PlantUML]]参照


---------------------------------------------

# VSCodeでSwaggerを利用

### 参考情報
- 公式：[Swagger Viewer](https://marketplace.visualstudio.com/items?itemName=Arjun.swagger-viewer)
- 公式：[OpenAPI (Swagger) Editor](https://omathin.com/2020/08/01/visualstudiocode-swagge-viewer/) 
 : Swagger viewer類似ツールとして、同様な機能を持つ
- [Visual Studio CodeでSwagger viewerを導入する方法](https://qiita.com/ogomr/items/0b5c4de7f38fd1482a48)
- Zenn:[[VSCodeでSwaggerViewerを導入する]](https://zenn.dev/nekoniki/articles/acd946cc349d1e)
- Zenn:[[VScodeでOpenAPIを書くために便利なプラグイン一覧]](https://zenn.dev/s_t_pool/articles/954dfe51b950c18d08e9)

<特徴>
- VSCodeのプラグインだけで利用可能で導入が簡単
- yamlファイルで記述されたOpenAPI文書をSwaggerドキュメントの表示・実行が可能　※　表示形式が素晴らしい

### VSCへのSwagger Viewerセットアップ
1. VSCode をインストール
2. VSCodeにSwagger Viewerアドオンを追加
3. VSCodeを再起動
4. yamlファイルでopen APIを作成
5. yamlファイルをSwagger Viewerで表示
    - 表示 > コマンドパレットを開き、"Preview Swagger"を入力.
    - または、ショートカットキー(Shift＋Alt+P)でも実行可能


