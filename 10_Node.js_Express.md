## 公式
- Node.js: [TOP](https://nodejs.org)
| [Docs](https://nodejs.org/en/docs/)

- Express: [TOP](https://expressjs.com)
| [Getting started](http://expressjs.com/en/starter/installing.html): Express初期設定からサンプルアプリ作成の解説
| [API reference](http://expressjs.com/en/4x/api.html)

### 参考資料
- 資料1: Zenn:[JavaScriptとNode.js](https://zenn.dev/wkb/books/node-tutorial/viewer/1)
| [Express.js](https://zenn.dev/wkb/books/node-tutorial/viewer/8)
- 資料2: Qiita: [Express.js完全入門](https://qiita.com/ryome/items/16659012ed8aa0aa1fac)
- 資料3: [とほほのNode.js入門](https://www.tohoho-web.com/ex/nodejs.html)


## インストール～プロジェクト作成

#### 1. Node.js インストール (Windows)
- [Node公式サイト](https://nodejs.org/ja/download/)からインストーラをダウンロードし、インストール実行
- インストール結果の確認(バージョン表示)
```console
> node -v
v18.14.2
> npm -v
9.5.0
```

#### 2. Expressプロジェクトのセットアップ(公式資料のGetting started参照)

1. プロジェクト用ディレクトリを作成し、初期化
```console
> mkdir <dir_name>
> cd <dir_name>
# プロジェクトの初期化(package.jsonを作成)
> npm init --yes
# Express.jsのインストール
> npm install express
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
npm <command> -h   quick help on <command>
npm -l             display usage info for all commands
npm help <term>    search for help on <term> (in a browser)
npm help npm       more involved overview (in a browser)

All commands:

    access, adduser, audit, bugs, cache, ci, completion,
    config, dedupe, deprecate, diff, dist-tag, docs, doctor,
    edit, exec, explain, explore, find-dupes, fund, get, help,
    hook, init, install, install-ci-test, install-test, link,
    ll, login, logout, ls, org, outdated, owner, pack, ping,
    pkg, prefix, profile, prune, publish, query, rebuild, repo,
    restart, root, run-script, search, set, shrinkwrap, star,
    stars, start, stop, team, test, token, uninstall, unpublish,
    unstar, update, version, view, whoami
...
```