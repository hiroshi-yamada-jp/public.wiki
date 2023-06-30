## 公式
- Node.js: [TOP](https://nodejs.org)
| [Docs](https://nodejs.org/en/docs/)

- Express: [TOP](https://expressjs.com)
| [API](https://expressjs.com/en/4x/api.html)

### 参考資料
- 資料1: Zenn:[JavaScriptとNode.js](https://zenn.dev/wkb/books/node-tutorial/viewer/1)
| [Express.js](https://zenn.dev/wkb/books/node-tutorial/viewer/8)
- 資料2: SEES: [Vue.jsを使ってできる12のこと｜その他のフレームワークとの比較](https://miraie-group.jp/sees/article/detail/Vue_framework_hikaku)


## インストール～プロジェクト作成

#### 1. Node.js のインストール
- [Node公式サイト](https://nodejs.org/ja/download/)からインストーラをダウンロードし、実行
- インストール結果の確認(バージョン表示)
```console
> node -v
v16.17.0
> npm -v
8.19.2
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