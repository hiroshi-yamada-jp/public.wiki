## 公式
- V3公式(日):[Vue.js](https://v3.ja.vuejs.org/)
| [API](https://v3.ja.vuejs.org/api/)

- 公式(英語):[Vue.js](https://vuejs.org/)
| [Examples](https://vuejs.org/examples)

## 参考情報
- 資料1: [Vue.js 3 ハンズオン](https://handson.vuejs-jp.org/) | [開発環境の構築](https://handson.vuejs-jp.org/setup.html)
- 資料2: [Vue.js ライブラリ集](https://mebee.info/page-31427/)
- 資料3: SEES: [Vue.jsを使ってできる12のこと｜その他のフレームワークとの比較](https://miraie-group.jp/sees/article/detail/Vue_framework_hikaku)
- 資料3: SEES: [Vue.jsを使ってできる12のこと｜その他のフレームワークとの比較](https://miraie-group.jp/sees/article/detail/Vue_framework_hikaku)


## Vue3インストール～プロジェクト作成: 資料3を参照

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

#### 3. vueプロジェクトの新規作成
```console
# プロジェクトディレクトリを作成する親ディレクトリに移動
cd ~/<xxx>
# create-vue でプロジェクトを新規作成し、各種質問に応答する
npm init vue@3 xxxx  # xxxxxは、作成プロジェクト名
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
