
## 参考資料 
TBA

## Git基本コマンド

### 初期設定
```
git config --global user.name <Name>
git config --global user.email <E-mail>
git remote add origin http://<URL>
# 設定状態を確認する
git config --global -l
```

### リポジトリ操作
- リモート・リポジトリのクローン
```
git clone -b <ブランチ名> <リモートURL>

# リモート・リポジトリのdevブランチをクローンする
$ git clone -b dev http://localhost:8008/xxxx
```

- リモートリポジトリの最新状態をローカルブランチにダウンロード
```
git fetch: リモートリポジトリの最新状態をローカルブランチにダウンロードする
```

- リモートリポジトリへpush

### 状態確認コマンド
```
# gitリポジトリのディレクトリに移動
cd <git_directory>

# ファイルの更新状況を確認する
git status

# コミット履歴を確認する
git log
```


### ブランチ関連コマンド
git branch        # ローカルブランチを確認する

git branch -r     # リモートブランチを確認する

git checkout xxx  # ブランチを変更する
