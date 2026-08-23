## 参考
- 英公式:[TOP](https://code.visualstudio.com/)
| [Docs](https://code.visualstudio.com/docs)

- MS-Product:[[Visual Studio Code]](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)

## 拡張機能

### よく使う拡張機能

2026/8/23に最新版に併せて更新（最新版で不要となった拡張機能は削除する）

- 日本語メニュー表示: Japanese Language Pack for Visual Studio Code

- Git: 標準版で基本操作可能
  -　Git Extension Pack: GitLens等を含み、必要に応じ入れてもよい

- リモート開発:拡張が必要
  - リモート開発(WSL): TBD
  - リモート開発(Linux Server): TBD

- Markdown(Mermaidを含む) : 標準版で基本操作可能。以下は必要に応じ入れる
  - Markdown All in One: 見出し・リスト・目次・表・太字のショートカット。表示には関係しないが、Markdown 作業の定番。
  - Markdown Preview Enhanced : 印刷・PDF、数式や PlantUML も利用可能。標準プレビューと二重になるので、MPE を主にするならプレビューは MPE 側を使う。

- Python開発：以下の拡張を入れる

### 古い情報
#### [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack):Remote開発一式
- 参考：[WSL2+Docker+VSCodeの開発環境構築とPythonでWebアプリを試すまで](https://zenn.dev/kcabo/articles/c4f9b7fecc503a)

#### Git拡張プラグイン(Git Lens/Git Graph/Git History等)
- 参考: [VSCodeでGitソース管理時におすすめのプラグイン3選](https://codelikes.com/vscode-git-plugin/)


#### VS Code+WSL2でPythonのvenv環境を構築する
- 参考:[VS CodeとWSL2でPythonのローカル開発環境](https://snowtree-injune.com/2022/04/30/vscode-sl2-dj020/)

#### YAML to JSON: YAML⇔JSON形式への相互変換

#### [HEX Editor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.hexeditor): バイナリファイル編集
- 参考: [【VS Code】バイナリエディタプラグイン](https://tonkun-tech.com/vscode-binary-editor/)

#### Python拡張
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
