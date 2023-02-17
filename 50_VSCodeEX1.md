# VSCode拡張機能

### Markdown拡張
- [Markdown Extension Pack](https://marketplace.visualstudio.com/items?itemName=bat67.markdown-extension-pack)
：下記パッケージ（一部省略）が一括インストールされ便利
  - Markdown All in One:All you need for Markdown (keyboard shortcuts, table of contents, auto preview and more)
  - markdownlint:  Markdown/CommonMark linting and style checking
  - Markdown PDF: Convert Markdown file to pdf, html, png or jpeg file.
  - Markdown Preview Enhanced:
  - Markdown TOC: Generate TOC (table of contents) of headlines from parsed markdown file.
  - Markdown Table Prettifier: Makes tables more readable for humans.
  - Markdown Emoji: Adds :emoji: syntax support to VS Code's built-in Markdown preview.
  - Markdown Checkboxes - Adds support for Github's - [ ] and - [x] checkbox syntax to VS Code's built-in markdown preview.

### Markdown拡張:PlantUML
UML各種記法をテキストベースで記述可能。表示結果をHTML/PDF等に出力も可能
- UML:シーケンス図、状態遷移図、ユースケース図、クラス図、アクティビティ図、コンポーネント図等
- ファイル形式：JSON、YAML等
- その他：Network diagram、ワイヤーフレーム、仕様及び記述言語 (SDL)、ガントチャート、マインドマップ等

<参考情報>
- 公式：[PlantUML概要](https://plantuml.com/ja/)：　各種チャートの記述例を含む
- PlanetUML記述例: [[30_MarkdownPlantUML]]参照
 
#### セットアップ方法
参考: [[Windows] PlantUMLの環境を設定する](https://qiita.com/koara-local/items/e7a7a7d68a4f99a91ab1)
1. VSCode のインストール
2. Java(Adopt OpenJDK Ver8)のインストール: [Download](https://adoptopenjdk.net/) 
<br>　※ Open Javaサイトよりjava jdk 8をダウンロード、Oracle Java 8 でもおそらく動作可能
3. GraphVizのインストール: [Download](https://graphviz.org/download/)　※　Windows 10用のstable版を利用
4. VSCに以下のアドオンを追加
    - Markdown Preview Enhanced
    - PlantUML: PlantUML形式の表示：　PlantUMLサポート

#### PlantUML:表示結果をHTML/PDFに出力する方法
1. PlantUMLを表示させる
2. 表示画面上で右クリックし、出力形式を選択する

#### PlantUML:MarkDownファイルにStyleシートを適用する方法

参考：[VSCodeのMarkdownPreviewEnhancedでPuppeteerを利用してPDF出力するとき用紙設定を行う方法](https://www.exceedsystem.net/2020/11/13/how-to-configure-pdf-export-options-in-mce-extension-of-vscode/)

ファイルの先頭に以下を記述する。xxx_style.lessは、自分で定義する。
<pre>
id: "xxx_style"
puppeteer:
  format: "A4"
---
@import "xxx_style.less"
</pre>

-------------------------

### [Swagger Viewer](https://marketplace.visualstudio.com/items?itemName=Arjun.swagger-viewer)
: yaml形式のOpenAPIの表示ツール

<利用方法>
1. VSCodeにSwagger Viewerアドオンを追加し、VSCodeを再起動
2. yamlファイルをSwagger Viewerで表示: 表示 > コマンドパレットを開き、"Preview Swagger"を入力

### [YAML to JSON](https://marketplace.visualstudio.com/items?itemName=ahebrank.yaml2json)
: YAML⇔JSON形式への相互変換を可能とするプラグイン

## JavaScript拡張
<参考記事>
- []()
- []()




