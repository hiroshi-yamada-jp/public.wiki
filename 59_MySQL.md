## 参考文献

- 英公式：[MySQL](https://dev.mysql.com/doc/refman/8.0/en/)
  - [データ型](https://dev.mysql.com/doc/refman/8.0/ja/data-types.html)
    - [データ型のストレージ要件](https://dev.mysql.com/doc/refman/8.0/ja/storage-requirements.htmlhttps://dev.mysql.com/doc/refman/8.0/ja/storage-requirements.html)

### Setup
- Microsoft:[Linux 用 Windows サブシステム上のデータベースの概要](https://learn.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-database)
: WSLへの各DBセットアップ方法
- [MySQL 8.0 初期設定](https://qiita.com/ucan-lab/items/c80fb8a880679fa20162)
- [Ubuntu 20.04にMySQLをインストールする方法](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04-ja)

### その他
- [MySQLの使い方](https://www.javadrive.jp/mysql/)　: Windows利用だが、SQLコマンドの使い方は参考になる

### Install MySQL @Ubuntu20.04/22.04: Microsoftサイトの手順通りで可能：概要は下記参照

1. パッケージをインストールし、動作確認
```bash
$ sudo apt update && sudo apt -y install mysql-server
$ mysql --version
mysql  Ver 8.0.31-0ubuntu0.20.04.2 for Linux on x86_64 ((Ubuntu))
# mysqlを起動し状態確認:serviceコマンドが使える場合
$ sudo service mysql restart      # start/stop/restart/status等が利用可能
$ sudo service mysql status
# mysqlを起動し状態確認:WSL環境でserviceコマンドが使えない場合
$ sudo /etc/init.d/mysql restart  # start/stop/restart/status等が利用可能
$ sudo /etc/init.d/mysql status
# mysqlを起動（パスワードを未設定の場合)
$ sudo mysql
```

2.　DB起動後に新規ユーザを作成し、権限を付与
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

### Uninstall MySQL @Ubuntu20.04/22.04: 下記で成功
```
sudo rm -rf /etc/mysql
sudo rm -rf /var/lib/mysql
sudo apt remove --purge -y mysql-server* mysql-common* mysql-client*
sudo apt autoremove
sudo dpkg --configure -a
```

## よく使うコマンド

### サービスの起動・再起動・停止・状態確認

```bash
$ sudo service mysql restart  or start    　　# サービスの起動・再起動
$ sudo service mysql status　　　　　　　　　　# サービスの状態確認
$ sudo service mysql stop　　　　　　　　  　　# サービスの停止
# WSL環境でserviceコマンドが使えない場合
$ sudo /etc/init.d/mysql restart  or start    # サービスの起動・再起動
$ sudo /etc/init.d/mysql status               # サービスの状態確認
$ sudo /etc/init.d/mysql stop                 # サービスの停止
```

### 初期設定:DB作成～ユーザ登録、権限付与、状態確認まで

```sql
# 新規ユーザを指定パスワードで登録(%はワイルドカード) パスワードは8文字以上のある程度複雑な文字列
mysql> create user 'username'@'localhost' identified by 'password'; # localhostのみ利用可能なユーザ
mysql> create user 'username'@'%' identified by 'password'; 　　　　# localhost以外でも利用可能なユーザ
mysql> create database if not exists db_name character set utf8;    # 新規データベースの作成
# 登録ユーザに指定データベースへの権限設定
mysql> grant all on db_name.* to 'username'@'localhost';  # localhostのみ利用可能なユーザ
mysql> grant all on db_name.* to 'username'@'%';           # localhost以外でも利用可能なユーザ
mysql> show grants for 'username'@'localhost';　　　        # ユーザ権限の確認
mysql> flush privileges;        # 全ての権限をリロードし、設定を反映する
mysql> show databases;      # データベースの表示
mysql> status;   # データベースの状態確認
```

### データベース操作

```sql
# データベース一覧表示
mysql> show databases;
# データベースの新規作成
mysql> create database db_name;
mysql> create database if not exists db_name character set utf8;
# データベースの削除
mysql> drop database db_name;
mysql> drop database if exists db_name;
# 利用するデータベースの選択
mysql> use db_xxxx;
```

### テーブル操作
```bash
mysql> use db_xxxx;
# テーブル一覧表示
mysql> show tables;
# テーブル構造の表示
mysql> desc table_xx;
# テーブルの中身表示
mysql> select * from table_xx;
# テーブルの削除
mysql> drop table table_xx,table_xx2;
```

### Login/exit
```bash
# login
$ sudo mysql -u root -p # rootの場合
$ sudo mysql -u username -p # その他のユーザの場青
Enter password:xxxxxx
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