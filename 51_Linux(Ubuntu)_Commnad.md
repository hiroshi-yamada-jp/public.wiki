# Linux(Ubuntu)管理コマンド

## OS情報確認
```
uname --help
Usage: uname [OPTION]...
Print certain system information.  With no OPTION, same as -s.

  -a, --all                print all information, in the following order,
                             except omit -p and -i if unknown:
  -s, --kernel-name        print the kernel name
  -n, --nodename           print the network node hostname
  -r, --kernel-release     print the kernel release
  -v, --kernel-version     print the kernel version
  -m, --machine            print the machine hardware name
  -p, --processor          print the processor type (non-portable)
  -i, --hardware-platform  print the hardware platform (non-portable)
  -o, --operating-system   print the operating system
      --help     display this help and exit
      --version  output version information and exit
```

## ユーザ管理

### 参考
- [【Ubuntu】ユーザ管理の方法について、ちゃんと調べてみた](https://thoames.hatenadiary.jp/entry/2020/05/22/143845)
- Qiita:[Ubuntuでユーザーの確認・追加・削除・sudoに追加](https://qiita.com/RYOSKATE/items/81b564b2ab281ec7f27d)

1. 新規ユーザ作成

```
形式：adduser <user_name>

# 実行例
$ sudo adduser h-yamada
# 実行結果：ユーザとホームディレクトリが作成される
```

2. 指定ユーザをsudoに追加
```
形式：sudo gpasswd -a <user_name> sudo

# 実行例
$ sudo gpasswd -a h-yamada sudo
```

3. ユーザ削除
```
形式：deluser <user_name>

# 実行例(ホームディレクトリも併せて削除する)
$ sudo deluser --remove-home xxxxx
```

4. 現ユーザのパスワード更新
```
# 実行例
$ sudo passwd
Enter new UNIX password: xxxxxx
Retype new UNIX password: xxxxxx
passwd: password updated successfully
```

--------------------------
## パッケージ管理

### 参考
- [「apt-get」はもう古い？新しい「apt」コマンドを使ったUbuntuのパッケージ管理](https://linuxfan.info/package-management-ubuntu)

1. パッケージの更新確認
```
# 更新可能なパッケージ一覧の表示
sudo apt list --upgradable | grep  [xxx]
 or
# 指定パッケージの更新有無確認表示
sudo apt list [xxxxx]
```

2. パッケージインストール
```
# 指定パッケージの更新(更新済の場合、更新されない)
sudo apt install [xxx]
   or
sudo apt-get install --only-upgrade [xxx]
```

3. パッケージの全更新
```
sudo update
sudo apt list --upgradable
# アップグレード可能な全パッケージの更新
sudo apt upgrade
 or 
# パッケージの削除を伴う更新を行う場合に実行する
sudo apt full-upgrade

# 他パッケージ削除で不要となったパッケージを削除
sudo apt autoremove
```

--------------------------
## Network管理

### nmapコマンド（ポートチェック）
```
$ sudo apt update
# nmapパッケージのインストール
$ sudo apt install -y nmap
# 自ホストの利用ポート一覧の表示
$ sudo nmap -sTU localhost
```

---------------------
## WSL編

### windowsからWSLファイルシステムへのアクセス
エクスプローラを開き、パスに\\wsl$を入力する

### WSLからWindowsファイルシステムへのアクセス
/mnt/{ドライブ名}からアクセス
例：　cドライブの場合は、/mnt/c


