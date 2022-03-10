## 参考資料

### Git
- [GitHub公式](https://docs.github.com/ja)
  - [Git を使用する](https://docs.github.com/ja/get-started/using-git)
  - [Git Cheet Sheet](https://training.github.com/downloads/ja/github-git-cheat-sheet/)

- [サル先生のGit入門](https://backlog.com/ja/git-tutorial/)
- @IT:[【 git push 】コマンド（基礎編）](https://atmarkit.itmedia.co.jp/ait/articles/2005/21/news023.html)
: サブコマンドの一覧表がわかりやすい
- [Gitコマンドの使い方を体系的に覚える【一覧あり】](https://kitsune.blog/git-command)
- 東京大学:[WSL2-Ubuntu での Git の基本](https://estuarine.jp/2020/10/git/)
- Qiita:
    - [Gitでよく使うコマンド一覧](https://qiita.com/uhooi/items/c26c7c1beb5b36e7418e)
    - [Gitコマンド一覧](https://qiita.com/fukumone/items/73e1a9a62c5e4454263b)

### TortoiseGit
- [TortoiseGit の基礎勉強 〜TortoiseGit によるバージョン管理を使う〜](https://tracpath.com/bootcamp/learning_tortoisegit.html)

## Git基本コマンド

**初期設定**
```
# ディレクトリを作成し、gitを初期化する。
mkdir git_top
cd git_top
git init

# 初期設定を行う
git config --global user.name <Name>
git config --global user.email <E-mail>
# proxy設定が必要な場合、以下を実行する
git config --global http.proxy http://proxy.com:8080
git config --global https.proxy http://proxy.com:8080
# SSL認証が不要な場合、以下を設定する
git config --global http.sslVerify false
# 設定状態を確認する
git config --global -l

```

**状態確認**
```
# gitリポジトリのディレクトリに移動
cd <git_directory>

# ファイルの更新状況を確認する
git status

# コミット履歴を確認する
git log

# 設定状態を確認する
git config --global -l
```

**リポジトリ操作**
```
# リモート・リポジトリのクローン
形式：　git clone -b <ブランチ名> <リモートURL>
# 例：リモート・リポジトリのdevブランチをクローン
$ git clone -b dev https://url/xxx/xxx.git

# リモートリポジトリのフェッチ：最新状態をローカルブランチにダウンロード
git fetch

# リモートリポジトリへpush：ローカルブランチ「local」を、リモートリポジトリ「origin」以下の同名ブランチに反映する
git push origin local
```

**ブランチ関連**
```
# gitリポジトリのディレクトリに移動
cd <git_directory>

# ブランチを作成する
git branch [ブランチ名]

# ブランチを削除する
git branch -d [ブランチ名]

# ローカルブランチ一覧を確認
git branch

# リモートブランチ一覧を確認
git branch -r

# ブランチを変更する
git checkout [ブランチ名]

# ブランチのマージ（ブランチの変更をマスターブランチに反映する）
git merge [マスターブランチ名]

```