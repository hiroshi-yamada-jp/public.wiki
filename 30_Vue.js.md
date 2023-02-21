## 公式
- V3公式(日):[Vue.js](https://v3.ja.vuejs.org/)
| [API](https://v3.ja.vuejs.org/api/)

- 公式(英語):[Vue.js](https://vuejs.org/)
| [Examples](https://vuejs.org/examples)

- Framework: [Nuxt.js](https://nuxtjs.org/ja/)


## 参考情報

### 概要資料
- 資料1: [Vue.js ライブラリ集](https://mebee.info/page-31427/)
- 資料2: SEES: [Vue.jsを使ってできる12のこと｜その他のフレームワークとの比較](https://miraie-group.jp/sees/article/detail/Vue_framework_hikaku)
- 資料3: [2022年の最新標準！ Vue 3の新しい開発体験に触れよう](https://ics.media/entry/220120/)

### 環境構築
- 資料2-1: [Vue.js 3 ハンズオン](https://handson.vuejs-jp.org/) : 開発環境構築のハンズオン


## Vue3インストール～プロジェクト作成: 資料2-1を参照

#### 1. Node.js のインストール
- [Node公式サイト](https://nodejs.org/ja/download/)からインストーラをダウンロードし、実行
- インストール結果の確認(バージョン表示)
```console
> node -v
v16.17.0
> npm -v
8.19.2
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

### npm help
```console
> npm -h
npm <command>

Usage:
npm install        install all the dependencies in your project
npm install <foo>  add the <foo> dependency to your project
npm test           run this project's tests
npm run <foo>      run the script named <foo>
npm <command> -h   quick help on <command>
npm -l             display usage info for all commands
npm help <term>    search for help on <term> (in a browser)
npm help npm       more involved overview (in a browser)

All commands:
    access, adduser, audit, bin, bugs, cache, ci, completion,
    config, dedupe, deprecate, diff, dist-tag, docs, doctor,
    edit, exec, explain, explore, find-dupes, fund, get, help,
    hook, init, install, install-ci-test, install-test, link,
    ll, login, logout, ls, org, outdated, owner, pack, ping,
    pkg, prefix, profile, prune, publish, rebuild, repo,
    restart, root, run-script, search, set, set-script,
    shrinkwrap, star, stars, start, stop, team, test, token,
    uninstall, unpublish, unstar, update, version, view, whoami
...
```
