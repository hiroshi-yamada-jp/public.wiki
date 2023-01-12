## PostgreSQL
- 英公式：[PostgreSQL](https://www.postgresql.org/)
- [日本PostgreSQLユーザ会](https://www.postgresql.jp/)
| [ダウンロード](https://www.postgresql.jp/download)

## MySQL
- 英公式：[MySQL](https://dev.mysql.com/doc/refman/8.0/en/)
  - [データ型](https://dev.mysql.com/doc/refman/8.0/ja/data-types.html)
    - [データ型のストレージ要件](https://dev.mysql.com/doc/refman/8.0/ja/storage-requirements.htmlhttps://dev.mysql.com/doc/refman/8.0/ja/storage-requirements.html)

## MongoDB
- TBD

# 各DBのOS別Setup

## WSL2 Ubuntu
- Microsoft:[Linux 用 Windows サブシステム上のデータベースの概要](https://learn.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-database)
: WSLへの各DBセットアップ方法
- [Windows10のWSL(Ubuntu)にPostgreSQLをインストールしたときのメモ](https://qiita.com/syutaro/items/d08c5c7cc24cddf7694c)
- [MySQL 8.0 初期設定](https://qiita.com/ucan-lab/items/c80fb8a880679fa20162)
- [Ubuntu 20.04にMySQLをインストールする方法](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04-ja)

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

### MySQL Ubuntu20.04/22.04 Install: 共通手順で実施可能：概要は下記参照

1. パッケージをインストールし、動作確認
```bash
$ sudo apt update && sudo apt -y install mysql-server
$ mysql --version
mysql  Ver 8.0.31-0ubuntu0.20.04.2 for Linux on x86_64 ((Ubuntu))
# サービスを起動し状態確認
$ sudo /etc/init.d/mysql start     # start/stop/restartが利用可能
 * Starting MySQL database server mysqld
$ sudo service mysql status
# my sqlを起動（パスワードを未設定の場合)
$ sudo mysql
```

2.　mysql起動し、新規ユーザを作成し、権限を付与
```bash
$ sudo mysql 
# localhostのusernameを新規作成 パスワードは8文字以上のある程度複雑な文字列
mysql> create user 'username'@'localhost' identified by 'password'; 
mysql> grant all on db_name.* to 'username'@'localhost';  # 指定ユーザに権限付与
mysql> SHOW GRANTS FOR 'username'@'localhost';　　　# ユーザ権限の確認
```

3.　新規ユーザでログインし、データベースを作成
```bash
$ sudo mysql -u newuser -p
mysql> CREATE DATABASE my_db;
mysql> SHOW DATABASES;　　# databaseの一覧表示
```

### MySQL Ubuntu20.04/22.04 uninstall: 下記で成功
```
sudo rm -rf /etc/mysql
sudo rm -rf /var/lib/mysql
sudo apt remove --purge -y mysql-server* mysql-common* mysql-client*
sudo apt autoremove
sudo dpkg --configure -a
```

## よく使うコマンド
- [MySQLの使い方](https://www.javadrive.jp/mysql/)　: Windows利用だが、SQLコマンドの使い方は参考になる

### DB作成からユーザ登録、権限不要、状態確認
```bash
# 新規ユーザを指定パスワードで登録(%はワイルドカード) パスワードは8文字以上のある程度複雑な文字列
mysql> create user 'username'@'localhost' identified by 'password'; # localhostのusername
mysql> create user 'username'@'%' identified by 'password'; 　　　　# localhost以外のusername

# 新規データベースの作成
mysql> create database db_name
mysql> create database if not exists db_name character set utf8;

# 登録ユーザに指定データベースへの権限設定
mysql> grant all on db_name.* to 'username'@'localhost';  # localhostのusername
mysql> grant all on db_name.* to 'username'@'%';           # localhost以外のusername
mysql> show grants for 'username'@'localhost';　　　        # ユーザ権限の確認
# 全ての権限をリロードし、設定を反映する
mysql> flush privileges;

# データベースの削除
drop database if exists db_name;

# データベースの表示
mysql> show databases;

# データベースの状態確認
mysql> status;
```

### Login/exit
```bash
# login
$ sudo mysql -u root -p # rootの場合
$sudo mysql -u username -p # その他のユーザの場青
Enter password:xxxxxx
mysql>

# 終了
mysql> quit / exit
```

### timezoneの設定
```
# linux
$ /usr/bin/mysql_tzinfo_to_sql /usr/share/zoneinfo > ~/timezone.sql
$ mysql -u root -p -Dmysql < ~/timezone.sql
```

### データ制限値の確認: DBにデータを入れる場合のパケット最大容量の確認
```
mysql> SHOW VARIABLES LIKE 'max_allowed_packet';
```

## Windowsへのへの各DBインストール

### PostgreSQL
- 実行結果：下記参考情報の手順でOK
- 参考情報: [PostgreSQLをWindows にインストールするには](https://qiita.com/tom-sato/items/037b8f8cb4b326710f71)

### MySQL
- 実行結果：未定
