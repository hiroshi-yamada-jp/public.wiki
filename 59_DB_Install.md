## Linux(WSL) 環境でのInstall
以下に各DBの実施例を記載する

### Install MySQL@Ubuntu20.04/22.04

1. パッケージをインストールし、動作確認
```bash
$ sudo apt update && sudo apt -y install mysql-server
$ mysql --version
mysql  Ver 8.0.33-0ubuntu0.22.04.2 for Linux on x86_64 ((Ubuntu))
# mysqlサービスを起動し状態確認
$ sudo service mysql restart      # WSL環境ではsudo /etc/init.d/mysql restart
$ sudo service mysql status       # WSL環境ではsudo /etc/init.d/mysql status
# mysqlを起動（初回でパスワード未設定の場合)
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

### Uninstall MySQL @Ubuntu20.04/22.04

```
sudo rm -rf /etc/mysql
sudo rm -rf /var/lib/mysql
sudo apt remove --purge -y mysql-server* mysql-common* mysql-client*
sudo apt autoremove
sudo dpkg --configure -a
```

