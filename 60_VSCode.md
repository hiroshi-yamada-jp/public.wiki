## 参考
- 英公式:[TOP](https://code.visualstudio.com/)
| [Docs](https://code.visualstudio.com/docs)

- MS-Product:[[Visual Studio Code]](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)

## 拡張機能

#### Japanese Language Pack for Visual Studio Code:日本語化

#### [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack):Remote開発一式
- 参考：[WSL2+Docker+VSCodeの開発環境構築とPythonでWebアプリを試すまで](https://zenn.dev/kcabo/articles/c4f9b7fecc503a)

#### Git拡張プラグイン(Git Lens/Git Graph/Git History等)
- 参考: [VSCodeでGitソース管理時におすすめのプラグイン3選](https://codelikes.com/vscode-git-plugin/)

#### [Swagger Viewer](https://marketplace.visualstudio.com/items?itemName=Arjun.swagger-viewer): OpenAPI(Swagger)ファイル表示
- 参考:Zenn:[VSCodeでSwaggerViewerを導入する](https://zenn.dev/nekoniki/articles/acd946cc349d1e)

#### VS Code+WSL2でPythonのvenv環境を構築する
- 参考:[VS CodeとWSL2でPythonのローカル開発環境](https://snowtree-injune.com/2022/04/30/vscode-sl2-dj020/)

#### YAML to JSON: YAML⇔JSON形式への相互変換

#### [HEX Editor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.hexeditor): バイナリファイル編集
- 参考: [【VS Code】バイナリエディタプラグイン](https://tonkun-tech.com/vscode-binary-editor/)

#### [Markdown Extension Pack](https://marketplace.visualstudio.com/items?itemName=bat67.markdown-extension-pack):Markdown拡張一式

#### PlantUML:PlantUMLのMarkdown記法サポート
- [[50_VSCode拡張:PlanUML]]を参照

#### Python拡張　※　個人的にはPyCharmのほうが開発効率が良い
- 参考:Qiita:[Python+VSCodeにおすすめの拡張機能](https://qiita.com/momotar47279337/items/73157407ae824751afc4)

#### JavaScript拡張:[[50_VSCode拡張:JavaScript]]

## Tips

#### UTF-8文字コードの文字化け対策（エンコード自動認識の設定):ファイル　＞　ユーザ設定　＞　設定
1. ファイル　＞　ユーザ設定　＞　設定　をクリック
2. テキストボックスに「files」を入力
3. 「Files: Auto Guess Encoding」項目をOnにして、再起動

#### Proxyの設定: ファイル　＞　ユーザ設定　＞　設定
1. ファイル　＞　ユーザ設定　＞　設定　をクリック
2. テキストボックスに「proxy」を入力し、必要な設定を行う

#### ファイル比較：コマンドパレット > Compare
- 参考：[VS Codeでファイルを比較し、差分（diff）を表示するには](https://atmarkit.itmedia.co.jp/ait/articles/1806/08/news028.html)

#### ファイル整形：JSONファイルを開いた状態で"ドキュメントのフォーマット"を選択

#### WSL上のファイルをVSCodeで操作
1. 「WSL」 拡張機能をインストール
2. WSLを起動し、WSL側で`code .`コマンドを入力すると、VSCodeが起動されるので、任意ファイルの作成・編集を行う
※　Windows上で直接WSL上のファイルを選択し、VSCodeで作成・編集を行うことも可能

#### Markdown PDFがProxy要因（chroniumダウンロードエラー）で正常動作しない場合の対応
1. setting.jsonを開き、proxy設定を追加
```
    "http.proxy": "http://user:passwd@proxyserver:8080"
```

#### 使い方:MarkDownファイルにStyleシートを適用する方法
- 参考：[VSCodeのMarkdownPreviewEnhancedでPuppeteerを利用してPDF出力するとき用紙設定を行う方法](https://www.exceedsystem.net/2020/11/13/how-to-configure-pdf-export-options-in-mce-extension-of-vscode/)

ファイルの先頭に以下を記述。xxx_style.lessは、自分で定義する。
<pre>
id: "xxx_style"
puppeteer:
  format: "A4"
---
@import "xxx_style.less"
</pre>
