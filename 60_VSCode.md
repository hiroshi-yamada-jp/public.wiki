# VSCode
- 公式：[[Visual Studio Code]](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)
  - Microsoft:Learn:[[Visual Studio Code を使用して Docker コンテナーを開発環境として使用する]](https://docs.microsoft.com/ja-jp/learn/modules/use-docker-container-dev-env-vs-code/)

### 参考情報
- Qiita:[[Visual Studio Code(VSCode)の初期設定]](https://qiita.com/ucan-lab/items/daba38a597ab9c982de2)
- Qiita:[[VSCode に必ず入れておきたい拡張機能]](https://qiita.com/ucan-lab/items/e85931bf8276da43cc97)
- Qiita:[[VS CodeでDocker開発コンテナを便利に使おう]](https://qiita.com/Yuki_Oshima/items/d3b52c553387685460b0)


-------------------------
# Markdown拡張

## よく使うプラグイン
- [Markdown Preview Enhanced](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced)
：評価：★★★　必須。
- [PlantUML](https://marketplace.visualstudio.com/items?itemName=jebbs.plantuml)
：評価：★★★　必須。詳細は下記参照
- [Markdown Extension Pack](https://marketplace.visualstudio.com/items?itemName=bat67.markdown-extension-pack)
以下のパッケージ(一部略）を含むAll-In-Pack
：評価：TBD。これだけで主要機能は全てインストールされるので便利そう
  - Markdown All in One:All you need for Markdown (keyboard shortcuts, table of contents, auto preview and more).
  - markdownlint:  Markdown/CommonMark linting and style checking
  - Excel to Markdown table: [ExcelやGoogleスプレッドシートをMarkdown出力するVS Codeの拡張機能「Excel to Markdown table」](https://dev.classmethod.jp/articles/excel-to-markdown-table/)参照
  - Markdown PDF: Convert Markdown file to pdf, html, png or jpeg file.
  - Markdown Preview Enhanced: 下記参照
  - Markdown TOC: Generate TOC (table of contents) of headlines from parsed markdown file.
  - Markdown Table Prettifier: Makes tables more readable for humans.
  - Markdown Emoji: Adds :emoji: syntax support to VS Code's built-in Markdown preview.
  - Markdown Checkboxes - Adds support for Github's - [ ] and - [x] checkbox syntax to VS Code's built-in markdown preview.


## PlantUML
テキストベースの独自記述言語で各種記法（下記例）を記述可能なツール。
また、表示結果をHTML/PDF等に出力可能(画像表示画面でマウスを右クリックするとメニュー表示される）
- UML:シーケンス図、状態遷移図、ユースケース図、クラス図、アクティビティ図、コンポーネント図等
- ファイル形式：JSON、YAML等
- その他：Network diagram、ワイヤーフレーム、仕様及び記述言語 (SDL)、ガントチャート、マインドマップ等

### 参考情報
- 公式：[PlantUML概要](https://plantuml.com/ja/)：　各種チャートの記述例を含む
- Qiita:[PlantUML Cheat Sheet](https://qiita.com/ogomr/items/0b5c4de7f38fd1482a48)
- Qiita:[Visual Studio CodeでPlantUMLを使うメモ (Windows編)](https://gist.github.com/yoggy/bd68b3f1f55dbd742bea71424ca66564)
: インストール方法も記載
 
### PlantUMLセットアップ方法
1. VSCode のインストール
2. Java(Adopt OpenJDK Ver8)のインストール: [Download](https://adoptopenjdk.net/) 
　※ Open Javaサイトよりjava jdk 8をダウンロード、Oracle Java でもおそらく動作可能
3. GraphVizのインストール: [Download](https://graphviz.org/download/)　※　stable版を利用
4. VSCに以下のアドオンを追加
    - Markdown Preview Enhanced
    - PlantUML: PlantUML形式の表示：　PlantUMLサポート
    - OpenAPI (Swagger) Editor : yaml形式のOpenAPIの表示

### PlanetUML記述例
[[60_Markdown_PlantUML]]参照

-------------------------
# Swagger拡張

## よく使うプラグイン
- [Swagger Viewer](https://marketplace.visualstudio.com/items?itemName=Arjun.swagger-viewer)
- [OpenAPI (Swagger) Editor](https://omathin.com/2020/08/01/visualstudiocode-swagge-viewer/) 

## Swagger Viewer
yamlファイルで記述されたOpenAPIをSwagger形式で表示・実行可能なツール。

### 参考情報
- [Visual Studio CodeでSwagger viewerを導入する方法](https://qiita.com/ogomr/items/0b5c4de7f38fd1482a48)
- Zenn:[[VSCodeでSwaggerViewerを導入する]](https://zenn.dev/nekoniki/articles/acd946cc349d1e)
- Zenn:[[VScodeでOpenAPIを書くために便利なプラグイン一覧]](https://zenn.dev/s_t_pool/articles/954dfe51b950c18d08e9)

### Swagger Viewerセットアップ
1. VSCode のインストール
2. VSCodeにSwagger Viewerアドオンを追加
3. VSCodeを再起動
4. yamlファイルでopen APIを作成
5. yamlファイルをSwagger Viewerで表示
    - 表示 > コマンドパレットを開き、"Preview Swagger"を入力.
    - または、ショートカットキー(Shift＋Alt+P)でも実行可能
