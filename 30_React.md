## 公式
- React(v18.x):[TOP](https://ja.react.dev/)
 | [APIリファレンス](https://ja.react.dev/reference/react)

- Next.js:[TOP](https://nextjs.org/)


## 参考
- 入門・チュートリアル
  - 英:[w3c_school](https://www.w3schools.com/react/default.asp)
  - Qiita  2024年08月18日:[これ1本でReactの基本がマスターできる！初心者チュートリアル！](https://qiita.com/Sicut_study/items/d520f9a858506b81e874)

- JSX
  - [Reactで使用するJSXとは？ | JavaScript構文を徹底解説します](https://high-career.jp/2022/02/28/jsx/)
  - [Reactで使用するJSXの基本をわかりやすく解説](https://kinsta.com/jp/knowledgebase/what-is-jsx/)

## 利用方法

### CDNを使ったhtmlファイルの実行（テスト的用途)
下記URLのReact Directly in HTMLサンプル参照
- w3c_school:[React Getting Started](https://www.w3schools.com/react/react_getstarted.asp)

### npxコマンドで動作環境Reactを作って実行する場合

Step1. node.jsのインストール

Step2. React環境インストール先ディレクトリに移動し、npxコマンドで環境をインストール
```bash
> cd <target_dir>
> npx create-react-app <xxx>
```

Step3. 作成ディレクトリに移動し、アプリを起動
```bash
> cd <xxx>
> npm start
```

Step4. ブラウザでlocalhost:3000にアクセスし、動作確認

Step5. srcディレクトリ以下のアプリ(App.js/index.js等)を更新

Step6. Step3からStep4を実行し、変更アプリの動作確認
