# VSCode

- 公式：[[Visual Studio Code]](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)
  - Microsoft:Learn:[[Visual Studio Code を使用して Docker コンテナーを開発環境として使用する]](https://docs.microsoft.com/ja-jp/learn/modules/use-docker-container-dev-env-vs-code/)

## 初期設定

### 日本語化

1. メニューバーから view > command palette を選択
2. configure display languageを入力
3. install additional laugageを選択
4. Japanese Language Pack for Visual Studio Codeをインストール
5. 再起動する

### UTF-8文字コードの文字化け対策（エンコード自動認識の設定)

1. ファイル　＞　ユーザ設定　＞　設定　をクリック
2. テキストボックスに「files」を入力
3. 「Files: Auto Guess Encoding」項目のOnにする
4. 再起動する

### Markdown PDFがProxy要因（chroniumのダウンロードエラー）で正常動作しない場合
1. setting.jsonを開く
2. setting.jsonにproxy設定を追加
```
    "http.proxy": "http://user:passwd@proxyserver:8080"
```

### 参考情報

- Qiita: [Visual Studio Code(VSCode)の初期設定](https://qiita.com/ucan-lab/items/daba38a597ab9c982de2)
- Qiita: [VSCode に必ず入れておきたい拡張機能](https://qiita.com/ucan-lab/items/e85931bf8276da43cc97)
- [Visual Studio CodeでProxy(認証あり)を設定する方法](https://yun-craft.com/software-crafts/vscode/02)

-------------------------
## VSCode拡張機能

### Markdown拡張
- [Markdown Extension Pack](https://marketplace.visualstudio.com/items?itemName=bat67.markdown-extension-pack)
：評価：★★★　必須。下記パッケージ（一部省略）が一括インストールされ便利
  - Markdown All in One:All you need for Markdown (keyboard shortcuts, table of contents, auto preview and more)
  - markdownlint:  Markdown/CommonMark linting and style checking

：評価：★★★　必須。
  - Excel to Markdown table: [ExcelやGoogleスプレッドシートをMarkdown出力するVS Codeの拡張機能「Excel to Markdown table」](https://dev.classmethod.jp/articles/excel-to-markdown-table/)参照
  - Markdown PDF: Convert Markdown file to pdf, html, png or jpeg file.
：評価：★★★　必須。
  - [Markdown Preview Enhanced](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced)
：評価：★★★　必須。
  - Markdown TOC: Generate TOC (table of contents) of headlines from parsed markdown file.
：評価：★★★　必須。
  - Markdown Table Prettifier: Makes tables more readable for humans.
  - Markdown Emoji: Adds :emoji: syntax support to VS Code's built-in Markdown preview.
  - Markdown Checkboxes - Adds support for Github's - [ ] and - [x] checkbox syntax to VS Code's built-in markdown preview.

-------------------------

## PlantUML（Markdown拡張)

UML各種記法等をテキストベースの独自記述形式で記述可能にするツール。
表示結果をHTML/PDF等に出力することも可能(画像表示画面でマウスを右クリックすると出力メニューが表示される）
- UML:シーケンス図、状態遷移図、ユースケース図、クラス図、アクティビティ図、コンポーネント図等
- ファイル形式：JSON、YAML等
- その他：Network diagram、ワイヤーフレーム、仕様及び記述言語 (SDL)、ガントチャート、マインドマップ等

<参考情報>
- 公式：[PlantUML概要](https://plantuml.com/ja/)：　各種チャートの記述例を含む
- Qiita:[PlantUML Cheat Sheet](https://qiita.com/ogomr/items/0b5c4de7f38fd1482a48)
- PlanetUML記述例: [[30_MarkdownPlantUML]]参照
 
### PlantUMLセットアップ

参考: [[Windows] PlantUMLの環境を設定する](https://qiita.com/koara-local/items/e7a7a7d68a4f99a91ab1)
1. VSCode のインストール
2. Java(Adopt OpenJDK Ver8)のインストール: [Download](https://adoptopenjdk.net/) 
<br>　※ Open Javaサイトよりjava jdk 8をダウンロード、Oracle Java 8 でもおそらく動作可能
3. GraphVizのインストール: [Download](https://graphviz.org/download/)　※　Windows 10用のstable版を利用
4. VSCに以下のアドオンを追加
    - Markdown Preview Enhanced
    - PlantUML: PlantUML形式の表示：　PlantUMLサポート

### 表示結果の印刷方法
1. PlantUMLを表示させる
2. 表示画面上で右クリックし、出力形式を選択する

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

-------------------------

### [Swagger Viewer](https://marketplace.visualstudio.com/items?itemName=Arjun.swagger-viewer)
yaml形式で記述されたOpenAPIをSwagger形式で表示するツール

<参考情報>
- Zenn: [VSCodeでSwaggerViewerを導入する](https://zenn.dev/nekoniki/articles/acd946cc349d1e)
- Zenn: [VScodeでOpenAPIを書くために便利なプラグイン一覧](https://zenn.dev/s_t_pool/articles/954dfe51b950c18d08e9)

#### Swagger Viewer利用方法
参考：　Zenn:[[VSCodeでSwaggerViewerを導入する]](https://zenn.dev/nekoniki/articles/acd946cc349d1e)
1. VSCode のインストール
2. VSCodeにSwagger Viewerアドオンを追加
3. VSCodeを再起動
4. yamlファイルでopen APIを作成
5. yamlファイルをSwagger Viewerで表示
    - 表示 > コマンドパレットを開き、"Preview Swagger"を入力.
    - または、ショートカットキー(Shift＋Alt+P)でも実行可能

### YAML to JSON
YAML⇔JSON形式への相互変換を可能とするプラグイン

<参考情報>
- Zenn: [YAML⇔JSON形式への相互変換が出来るVisual Studio Codeの便利なプラグインのご紹介](https://bsblog.casareal.co.jp/archives/4936)

### [Rest Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)

<参考情報>
- Qiita: [VSCodeでRESTクライアントを使って効率的にAPIを呼び出す](https://qiita.com/kawasukeeee/items/7bc5d948e3029c8a3a23)