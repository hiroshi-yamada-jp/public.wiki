## 公式
- Vue.js: [Top](https://vuejs.org/)
| [Examples](https://vuejs.org/examples)
- V3日本版: [Vue.js](https://v3.ja.vuejs.org/)
| [API](https://v3.ja.vuejs.org/api/)

- Nuxt.js: [Top](https://nuxtjs.org/ja/)

### 参考資料
- 概要資料
  - 資料1: [Vue.js ライブラリ集](https://mebee.info/page-31427/)
  - 資料2: SEES: [Vue.jsを使ってできる12のこと｜その他のフレームワークとの比較](https://miraie-group.jp/sees/article/detail/Vue_framework_hikaku)
  - 資料3: [2022年の最新標準！ Vue 3の新しい開発体験に触れよう](https://ics.media/entry/220120/)

- 環境構築
  - 資料10: [Vue.js 3 ハンズオン](https://handson.vuejs-jp.org/) : 開発環境構築のハンズオン


## インストール～プロジェクト作成: 資料10を参照

#### 1. Node.js のインストール
- [Node公式サイト](https://nodejs.org/ja/download/)からインストーラをダウンロードし、実行後インストール結果の確認(バージョン表示)
```console
> node -v
v18.14.2
> npm -v
9.5.0
```

#### 2. VSCodeにVue拡張機能(Volar) をインストール

#### 3. Vueプロジェクトの新規作成
```console
# プロジェクトディレクトリを作成する親ディレクトリに移動
cd ~
# create-vue でプロジェクトを新規作成し、各種質問に応答する
npm init vue@3 vue3-lab  # vue3-labは、任意の作成プロジェクト名
```

#### 4. Vueプロジェクトの起動
```console
# 作成プロジェクトに移動
cd ~/vue3-lab
# 外部パッケージをインストール
npm install
# プロジェクトを起動
npm run dev

  VITE v3.1.2  ready in 500 ms
  ➜  Local:   http://127.0.0.1:5173/
  ➜  Network: use --host to expose
# ブラウザで表示されたURL:http://127.0.0.1:5173/にアクセスし、動作確認
# 動作確認後に、Cntl-Cで起動したアプリを終了する
```

## 利用方法

### npm Command: npm -h
