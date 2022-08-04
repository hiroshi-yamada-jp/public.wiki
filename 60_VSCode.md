# リファレンス情報

## 公式
- 公式：[[Visual Studio Code]](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)
　　- VSCodeでWSLを利用する方法:[WSLサブシステムでVSCodeの使用を開始する](https://docs.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-vscode)

- [Microsoft-Learn](https://docs.microsoft.com/ja-jp/learn/)
  - VSCodeでDockerコンテナーを開発環境として利用する方法:[VisualStudioCodeを使用してDockerコンテナーを開発環境として使用する](https://docs.microsoft.com/ja-jp/learn/modules/use-docker-container-dev-env-vs-code/)

## 参考情報

- Qiita: [Visual Studio Code(VSCode)の初期設定](https://qiita.com/ucan-lab/items/daba38a597ab9c982de2)
- Qiita: [VSCode に必ず入れておきたい拡張機能](https://qiita.com/ucan-lab/items/e85931bf8276da43cc97)
- [Visual Studio CodeでProxy(認証あり)を設定する方法](https://yun-craft.com/software-crafts/vscode/02)


## 初期セットアップ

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

-------------------------
## VSCode拡張機能

[[60_VSCodeEX1]]を参照