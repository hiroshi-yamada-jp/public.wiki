# Git基本コマンド

## 参考資料 
TBA

## 初期設定
git config --global user.name <Name>
git config --global user.email <E-mail>
git remote add origin http://<URL>
git config --global -l

#　リポジトリ関連のコマンド
# git clone -b <ブランチ名> <リモートURL>

# git clone: リポジトリのdevブランチをクローンする
C:\source>cd c:\source
C:\source>git clone -b dev http://<URL>		# リポジトリのdevブランチをクローンする


# git fetch: リモートリポジトリの最新状態をローカルブランチにダウンロードする
C:\source>cd c:\source
C:\source>git fetch	

# git pull: ローカルブランチを最新化する
C:\source>cd c:\source
C:\source>git checkout dev
C:\source>git pull

# リモートリポジトリへpushする。

# 状態確認コマンド
C:\source>git status	# ファイルの更新状況を確認する
On branch dev
Changes to be committed:

C:\source>git log	# コミット履歴を確認する


# ブランチ関連コマンド
C:\source>git branch // ローカルブランチを確認する
* dev
  master

C:\source>git branch -r// リモートブランチを確認する
  origin/dev
  origin/master

C:\source>git checkout dev // ブランチを変更する
