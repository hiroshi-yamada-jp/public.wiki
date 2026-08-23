## 参考
- 英公式:[TOP](https://code.visualstudio.com/)
| [Docs](https://code.visualstudio.com/docs)

- MS-Product:[[Visual Studio Code]](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)

## よく使う拡張機能
2026/8/23の最新バージョに併せて必要な拡張機能を更新（最新版で不要となった拡張機能は削除すること）

#### 日本語メニュー表示
- Japanese Language Pack for Visual Studio Code

#### Git: 標準で操作可能だが、必要に応じ以下を追加
-　Git Extension Pack: GitLens/gitigonore等を含む

#### リモート開発:拡張が必要
- リモート開発(WSL): TBD
- リモート開発(Linux Server): TBD

#### Markdown(Mermaidを含む) : 標準版で操作可能だが、必要に応じ以下を追加
- Markdown All in One: 見出し・リスト・目次・表・太字のショートカット。表示には関係しないが、Markdown 作業の定番。
- Markdown Preview Enhanced : 印刷・PDF、数式や PlantUML も利用可能。標準プレビューと二重になるので、MPE を主にするならプレビューは MPE 側を使う。

#### Python開発：以下の拡張を入れる
- python(+Pylance/Python Debugger/Python Environment): Python動作環境＆デバッガ一式。
- Ruff: lint + format + import 整理。Flake8 / Black / isort の代替。Black Formatter や isort、Pylint 拡張は入れないほうが衝突がない。
- Jupyter:  .ipynb の実行、変数・DataFrame 表示。カーネル用の jupyter パッケージは環境側に入れる。
- autoDocstring（njpwerner.autodocstring）— docstring 雛形

### 旧情報
#### [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack):Remote開発一式
- 参考：[WSL2+Docker+VSCodeの開発環境構築とPythonでWebアプリを試すまで](https://zenn.dev/kcabo/articles/c4f9b7fecc503a)

#### [HEX Editor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.hexeditor): バイナリファイル編集
- 参考: [【VS Code】バイナリエディタプラグイン](https://tonkun-tech.com/vscode-binary-editor/)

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
