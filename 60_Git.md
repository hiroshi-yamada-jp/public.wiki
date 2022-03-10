## 参考資料

### Git
- [GitHub公式](https://docs.github.com/ja)
  - [Git を使用する](https://docs.github.com/ja/get-started/using-git)
  - [Git Cheet Sheet](https://training.github.com/downloads/ja/github-git-cheat-sheet/)

- [サル先生のGit入門](https://backlog.com/ja/git-tutorial/)
- [Gitコマンドの使い方を体系的に覚える【一覧あり】](https://kitsune.blog/git-command) : わかりやすい

- 東京大学:[WSL2-Ubuntu での Git の基本](https://estuarine.jp/2020/10/git/): わかりやすい

- Qiita:[Gitでよく使うコマンド一覧](https://qiita.com/uhooi/items/c26c7c1beb5b36e7418e)

### TortoiseGit
- [TortoiseGit の基礎勉強 〜TortoiseGit によるバージョン管理を使う〜](https://tracpath.com/bootcamp/learning_tortoisegit.html)

## Git基本コマンド

**初期設定**

```
# ディレクトリを作成し、gitを初期化する。
$ mkdir git_top
$ cd git_top
$ git init

# 初期設定
$ git config --global user.name <Name>
$ git config --global user.email <E-mail>
# proxy設定が必要な場合、以下を実行する
$ git config --global http.proxy http://proxy.com:8080
$ git config --global https.proxy http://proxy.com:8080
# SSL認証が不要な場合、以下を設定する
$ git config --global http.sslVerify false
```

**状態確認**

```
$ git status        # ファイルの更新状況を確認する
$ git log           # コミット履歴を確認する

# 設定状態を確認する
$ git config --global --list
$ git config --list

# 設定が不要な場合、以下を実行する
$ git config --global --unset <設定解除項目名>
$ git config --unset <設定解除項目名>
```

**差分確認**
```
$ git diff             # 作業ツリーとステージングエリアの差分確認
$ git diff --cached    # ステージングエリアと直前のコミット（リポジトリ）の差分
```

**リポジトリ操作**

```
# git clone ：　リモートリポジトリの内容をローカルリポジトリにclone(コピー)する
## 形式：git clone -b <ブランチ名> <リモートURL>
$ git clone https://url/xxx.git　　　# リモートから現ディレクトリにclone
$ git clone -b dev https://url/xxx.git　　　# リモートのdevブランチから現ディレクトリにclone

# git fetch：リモートリポジトリの更新情報をローカルリポジトリ反映
## ※　更新情報の取得なので、ワーキングディレクトリのファイル内容は何も変わらない

# git merge: 特定ブランチやリビジョンを、現在のブランチに取り込む
$ git merge origin/master  # 現ブランチにリモートブランチ「origin/master」の内容を取り込む

# git pull: 「git fetch」と「git merge」をまとめて実行するコマンド
$ git pull  # ブランチ名を省略　現ブランチにリモートブランチ「origin/master」の内容を取り込む
$ git pull  # 現ブランチにリモートブランチ「origin/master」の内容を取り込む

# git push：ローカルブランチ「local」を、リモートリポジトリ「origin」以下の同名ブランチに反映する
$ git push origin local
```

**ブランチ関連**

```
# git branch [ブランチ名]  指定ブランチを作成

# git branch -d [ブランチ名]   指定ブランチを削除する

# git branch     ローカルブランチ一覧表示
# git branch -r  リモートブランチ一覧表示
# git branch -a  リモート&ローカルブランチ一覧表示

# git checkout [ブランチ名]     指定ブランチにチェックアウトする
```