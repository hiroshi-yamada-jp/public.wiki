## PostgreSQL
- 英公式：[PostgreSQL](https://www.postgresql.org/)
- [日本PostgreSQLユーザ会](https://www.postgresql.jp/)
| [ダウンロード](https://www.postgresql.jp/download)
### 参考文献
- []()

## MySQL
- 英公式：[MySQL](https://dev.mysql.com/doc/refman/8.0/en/)
### 参考文献
- [MySQLの使い方](https://www.javadrive.jp/mysql/)
: Windowsでの利用だが、SQLコマンドの使い方は参考になりそう

## MongoDB
- TBD
### 参考文献
- []()

## WSL2 Ubunt上のインストール・初期設定
- Microsoft:[Linux 用 Windows サブシステム上のデータベースの概要](https://learn.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-database)
: WSLへの各DBセットアップ方法

### PostgreSQL Ubuntu22.04

#### Install: 共通情報の手順通りで成功
- その後の手順: [Windows10のWSL(Ubuntu)にPostgreSQLをインストールしたときのメモ](https://qiita.com/syutaro/items/d08c5c7cc24cddf7694c)

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib -y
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

### MySQL Ubuntu20.04/22.04：
- [MySQL 8.0 初期設定](https://qiita.com/ucan-lab/items/c80fb8a880679fa20162)
- [Ubuntu 20.04にMySQLをインストールする方法](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04-ja)

#### Install: 共通手順でほぼ実施可能：概要は下記参照(失敗したら、Uninstall実施後に再インストールする)
```bash
# 1. パッケージをインストールし、バージョン確認
$ sudo apt update
$ sudo apt -y install mysql-server mysql-client
$ mysql --version
mysql  Ver 8.0.31-0ubuntu0.20.04.2 for Linux on x86_64 ((Ubuntu))
# 2. サービスを起動し状態確認
$ sudo /etc/init.d/mysql start     # start/stop/restartが利用可能
 * Starting MySQL database server mysqld
$ sudo service mysql status
# 3. rootパスワード設定他　
$ sudo mysql_secure_installation
# 4. mysql起動し、状態確認
$ sudo mysql -u root -p     パスワードを設定していない状態では　$ sudo mysqlで起動可能
Enter password:　xxxxxx
Welcome to the MySQL monitor.  Commands end with ; or \g.

mysql> SHOW DATABASES;　　# databaseの一覧表示
mysql> SELECT user, host, plugin FROM mysql.user;
+------------------+-----------+-----------------------+
| user             | host      | plugin                |
+------------------+-----------+-----------------------+
| debian-sys-maint | localhost | caching_sha2_password |
..中略
| root             | localhost | auth_socket           |
+------------------+-----------+-----------------------+
mysql> CREATE DATABASE xxxxxx; Databaseの作成
```

#### unInstall: 下記で成功
```
sudo rm -r /etc/mysql
sudo rm -r /var/lib/mysql
sudo apt remove --purge -y mysql-server* mysql-common mysql-client
sudo apt autoremove --purge
```

#### MongoDB
- 実行結果：未定

## Linux(Ubuntu)への各DBインストール

### PostgreSQL
- 実行結果：未定

### MySQL
- 実行結果：未定


## Windowsへのへの各DBインストール

### PostgreSQL
- 実行結果：下記参考情報の手順でOK
- 参考情報: [PostgreSQLをWindows にインストールするには](https://qiita.com/tom-sato/items/037b8f8cb4b326710f71)

### MySQL
- 実行結果：未定

### MongoDB
- 実行結果：未定