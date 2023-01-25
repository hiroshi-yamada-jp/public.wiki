## 参考
- 英公式：[PostgreSQL](https://www.postgresql.org/)
- [日本PostgreSQLユーザ会](https://www.postgresql.jp/)
| [ダウンロード](https://www.postgresql.jp/download)

## Setup参考
- Microsoft:[Linux 用 Windows サブシステム上のデータベースの概要](https://learn.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-database)
: WSLへの各DBセットアップ方法
- [Windows10のWSL(Ubuntu)にPostgreSQLをインストールしたときのメモ](https://qiita.com/syutaro/items/d08c5c7cc24cddf7694c)

### PostgreSQL Ubuntu22.04 Install: 共通情報の手順通りで成功 

```bash
sudo apt update && sudo apt install postgresql postgresql-contrib -y
# インストール結果の確認
psql --version
# passwordの設定
sudo passwd postgres
sudo service postgresql start
```

- 関連コマンド
```bash
sudo service postgresql status    # データベースの状態確認
sudo service postgresql start     # データベースの実行開始
sudo service postgresql stop     # データベースの実行停止
```

### PostgreSQL on Windows
- 実行結果：下記参考情報の手順でOK
- 参考情報: [PostgreSQLをWindows にインストールするには](https://qiita.com/tom-sato/items/037b8f8cb4b326710f71)
