# リファレンス情報

## 公式
- 公式：[[Visual Studio Code]](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)
  - WSL利用:[WSLサブシステムでVSCodeの使用を開始する](https://docs.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-vscode)

- [Microsoft-Learn](https://docs.microsoft.com/ja-jp/learn/)
  - Dockerコンテナーの利用方法:[VisualStudioCodeを使用してDockerコンテナーを開発環境として使用する](https://docs.microsoft.com/ja-jp/learn/modules/use-docker-container-dev-env-vs-code/)

## 参考情報

- Qiita: [Visual Studio Code(VSCode)の初期設定](https://qiita.com/ucan-lab/items/daba38a597ab9c982de2)
- Qiita: [VSCode に必ず入れておきたい拡張機能](https://qiita.com/ucan-lab/items/e85931bf8276da43cc97)
- [Visual Studio CodeでProxy(認証あり)を設定する方法](https://yun-craft.com/software-crafts/vscode/02)


## セットアップ

### 日本語化
1. メニューバーから view > command palette を選択
2. configure display languageを入力し、`install additional laugage`を選択
3. Japanese Language Pack for Visual Studio Codeをインストールし、再起動

### UTF-8文字コードの文字化け対策（エンコード自動認識の設定)
1. ファイル　＞　ユーザ設定　＞　設定　をクリック
2. テキストボックスに「files」を入力
3. 「Files: Auto Guess Encoding」項目のOnにして、再起動

### プロキシーの設定
1. ファイル　＞　ユーザ設定　＞　設定　をクリック
2. テキストボックスに「proxy」を入力し、必要な設定を行う

---------------------------------
## Tips

### VScodeでファイル比較：コマンドパレット > Compare
- 参考：[VS Codeでファイルを比較し、差分（diff）を表示するには](https://atmarkit.itmedia.co.jp/ait/articles/1806/08/news028.html)

### VScodeでJSONファイルを整形：コマンドパレット > 右クリックし"ドキュメントのフォーマット"を選択 　(Shift + Alt + F)
- 参考：[VS CodeによるJSON整形](https://shigeo-t.hatenablog.com/entry/2018/03/02/050000)


### Remote-WSL:VSCodeからWSL2にDockerなしで接続:下記参照
- 参考：[WSL2+Docker+VSCodeの開発環境構築とPythonでWebアプリを試すまで](https://zenn.dev/kcabo/articles/c4f9b7fecc503a)

### Remote WSL: WSL上のファイルをVSCodeで操作する
- 参考：[Linux 用 Windows サブシステムで Visual Studio Code の使用を開始する](https://docs.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-vscode)
```bash
# 1. VSCodeにRemote WSL 拡張機能をインストールする
# 2-1. WSLを起動し、WSL側で`code .`コマンドを入力しすると、VSCodeが起動されるので、任意ファイルの作成・編集を行う
# 2-2  または、Windows上で直接WSL上のファイルを選択し、VSCodeで作成・編集を行う
```

### Markdown PDFがProxy要因（chroniumダウンロードエラー）で正常動作しない場合の対応
1. setting.jsonを開き、proxy設定を追加
```
    "http.proxy": "http://user:passwd@proxyserver:8080"
```

## VSCode拡張機能
- [[50_VSCodeEX1]]
