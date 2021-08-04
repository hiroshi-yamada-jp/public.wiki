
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

### 状態確認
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

### リポジトリ操作

```
# リモート・リポジトリのクローン
形式：　git clone -b <ブランチ名> <リモートURL>
# 例：リモート・リポジトリのdevブランチをクローン
$ git clone -b dev http://localhost:8008/xxxx

# リモートリポジトリの最新状態をローカルブランチにダウンロード
git fetch

# リモートリポジトリへpush

```


### ブランチ関連
```
# gitリポジトリのディレクトリに移動
cd <git_directory>

# ローカルブランチを確認
git branch

# リモートブランチを確認
git branch -r

# ブランチを変更する
git checkout xxx 
```