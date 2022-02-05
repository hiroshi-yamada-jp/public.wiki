# Linux(Ubuntu) Command

## 参考
### Linuxコマンド一覧
- UNIX入門:[Linuxコマンド一覧](http://taku.adachi-navi.com/sankou/RedHat/command_linux/~mms/unix/linux_com/index.html)
- Qiita:[Linux コマンド一覧表](https://qiita.com/savaniased/items/d2c5c699188a0f1623ef)
- LinuxMaster.JP:[Linuxコマンド一覧](https://www.linuxmaster.jp/linux_skill/2009/12/linux-5.html) ※　広告がうざい

### Linuxコマンド備忘録
- Qiita:[ubuntu rpm,yumコマンド対応表](https://qiita.com/yasu26@github/items/d0713afe15727ac807c1)
- Qiita:[Linux圧縮/解凍コマンド](https://qiita.com/t-kubo0325/items/158e02aa6b8e62b76242)
- Qiita:[Ubuntuでユーザーの確認・追加・削除・sudoに追加](https://qiita.com/RYOSKATE/items/81b564b2ab281ec7f27d)
- [Ubuntu 18.04 LTS に Docker をインストールする](https://www.softek.co.jp/SID/support/sidfmvm/guide/install-docker-ubuntu1804.html) :未検証

------------------------------------
### 初期設定
- [WSL2上のUbuntuで最初にする作業まとめ](https://qiita.com/nab/items/18b5b6092ae0fc31a457)
- [Ubuntu 20.04LTSのWSL2上へのインストールと初期設定](https://www.aise.ics.saitama-u.ac.jp/~gotoh/HowToInstallUbuntu2004OnWSL2.html)
- [WSL2上のUbuntuで最初にする作業まとめ](https://qiita.com/nab/items/18b5b6092ae0fc31a457)

```
$ Proxyの設定
$ sudo apt update && sudo apt upgrade -y  # パッケージの更新
$ locale -a　# ロケールの確認

```

## 日本語環境

1. 日本語環境の設定
```shell
# 日本語環境の確認
$ echo $LANG
$ locale -a
# 言語環境のインストール
$ sudo apt install language-pack-ja
$ LANG=C.UTF8
$ locale -a

```

2. localeコマンド
```
locale   # 現在のロケール一覧表示
locale -a # 使用可能なロケールを一覧表示
locale language   # 言語名を表示
```

## マシン管理

### OS情報
1. uname コマンド
```
## 実行例
$ uname -a
Linux vdi-win10-3-494 4.4.0-19041-Microsoft #488-Microsoft Mon Sep 01 13:43:00 PST 2020 x86_64 x86_64 x86_64 GNU/Linux

## オプション
$ uname --help
Usage: uname [OPTION]...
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

2. /etc下の情報を確認し、指定情報の中身を確認する。
```
$ cat /etc/os-release
 or
$ cd /etc
$ ls *rel*
os-release
$ cat os-release
NAME="Ubuntu"
VERSION="18.04.5 LTS (Bionic Beaver)"
(以下略)
```
### システム管理
- 参考: Qiita:[systemctl コマンド](https://qiita.com/sinsengumi/items/24d726ec6c761fc75cc9)

```bash
# サービス起動・停止・状態表示
$ systemctl start ${Unit}
$ systemctl restart ${Unit}
$ systemctl stop ${Unit}
$ systemctl status ${Unit}

# サービス自動起動の設定・停止・状態確認
$ systemctl enable ${Unit}
$ systemctl disable ${Unit}
$ systemctl is-enabled ${Unit}

# 電源関連
$ systemctl poweroff
$ systemctl reboot

```

### ホスト管理

hostnameコマンド

```bash
$ hostname -h
Usage: hostname [-b] {hostname|-F file}         set host name (from file)
       hostname [-a|-A|-d|-f|-i|-I|-s|-y]       display formatted name
       hostname                                 display host name
       {yp,nis,}domainname {nisdomain|-F file}  set NIS domain name (from file)
       {yp,nis,}domainname                      display NIS domain name
       dnsdomainname                            display dns domain name
       hostname -V|--version|-h|--help          print info and exit

Program options:
    -a, --alias            alias names
    -A, --all-fqdns        all long host names (FQDNs)
    -b, --boot             set default hostname if none available
    -d, --domain           DNS domain name
    -f, --fqdn, --long     long host name (FQDN)
    -F, --file             read host name or NIS domain name from given file
    -i, --ip-address       addresses for the host name
    -I, --all-ip-addresses all addresses for the host
    -s, --short            short host name
    -y, --yp, --nis        NIS/YP domain name
```


### ネットワーク管理

nmapコマンド（ポートチェック）
```bash
### 必要に応じてnmapをインストール
$ sudo apt update
$ sudo apt install -y nmap
# 自ホストの利用ポート一覧の表示
$ sudo nmap -sTU localhost
```

ifconfigコマンド

時刻同期:NTP設定確認

```bash
## 状態確認
$ systemctl -l status systemd-timesyncd
　or
$ ntpq -p

## 時間同期の確認
$ timedatectl
       System clock synchronized: yes
systemd-timesyncd.service active: yes
                 RTC in local TZ: no

```

## ユーザ管理

### 参考
- [【Ubuntu】ユーザ管理の方法について、ちゃんと調べてみた](https://thoames.hatenadiary.jp/entry/2020/05/22/143845)
- Qiita:[Ubuntuでユーザーの確認・追加・削除・sudoに追加](https://qiita.com/RYOSKATE/items/81b564b2ab281ec7f27d)

1. 新規ユーザ作成

```bash
形式：adduser <user_name>

# 実行例
$ sudo adduser h-yamada
# 実行結果：ユーザとホームディレクトリが作成される
```

2. 指定ユーザをsudoに追加

```bash
形式：sudo gpasswd -a <user_name> sudo

# 実行例
$ sudo gpasswd -a h-yamada sudo
```

3. ユーザ削除

```bash
形式：deluser <user_name>

# 実行例(ホームディレクトリも併せて削除する)
$ sudo deluser --remove-home xxxxx
```

4. 現ユーザのパスワード更新

```bash
# 実行例
$ sudo passwd
Enter new UNIX password: xxxxxx
Retype new UNIX password: xxxxxx
passwd: password updated successfully
```

## SSH設定(Linux Server)
- [[Ubuntu server 18.04 SSH]](http://www.yamamo10.jp/yamamoto/comp/home_server/WEB_server3/ssh/index.php)

--------------------------
## パッケージ管理

### 参考
- [「apt-get」はもう古い？新しい「apt」コマンドを使ったUbuntuのパッケージ管理](https://linuxfan.info/package-management-ubuntu)

1. パッケージの更新確認

```bash
# 更新可能なパッケージ一覧の表示
sudo apt list --upgradable | grep  [xxx]

# 指定パッケージの更新有無確認表示
sudo apt list [xxxxx]
```

2. パッケージインストール

```bash
# 指定パッケージの更新(更新済の場合、更新されない)
sudo apt install [xxx]
   or
sudo apt-get install --only-upgrade [xxx]
```

3. パッケージの全更新

```bash
sudo apt update
sudo apt list --upgradable

# アップグレード可能な全パッケージの一括更新
sudo apt update && sudo apt upgrade -y

# パッケージの削除を伴う更新を行う場合に実行する
sudo apt full-upgrade

# 他パッケージ削除で不要となったパッケージを削除
sudo apt autoremove
```

4. パッケージの削除
```bash
# パッケージの削除 - apt remove
sudo apt remove パッケージ名
# パッケージの完全削除 - apt purge
sudo apt purge パッケージ名
```

## Editor:vim/vi
- 参考
  - Qiita:[Vim初心者に捧ぐ実践的入門](https://qiita.com/okamos/items/c97970ab34ff55ff3167)

## Edotor:VScode (WSL2の場合)
```cmd
1. VSCodeの起動
$ code

2. VSCodeで任意ファイルを編集
$ code <file>
```

---------------------
## WSL

### WSL2のインストール
- オフライン環境でのインストール:[WSL2のインストールと更新方法](https://codeaid.jp/blog/wsl2%e3%81%ae%e3%82%a4%e3%83%b3%e3%82%b9%e3%83%88%e3%83%bc%e3%83%ab%e3%81%a8%e6%9b%b4%e6%96%b0%e6%96%b9%e6%b3%95/)
- 参考(Windows Storeを使わない場合)：[How to install wsl2 offline](https://ripon-banik.medium.com/how-to-install-wsl2-offline-b470ab6eaf0e)
```cmd
1. powershellを起動する
2. Ubuntu 20.04をダウンロードする
Invoke-WebRequest -Uri https://aka.ms/wslubuntu2004 -OutFile Ubuntu.appx -UseBasicParsing
3. powershellを管理者モードで起動する
4. ダウンロードしたファイルがあるディレクトリに移動する
5. ダウンロードしたファイルをインストールする
Add-AppxPackage .\Ubuntu.appx # 一般系：Add-AppxPackage .\<app_name>.appx
```

### Python環境設定
- [windowsでのpython開発環境構築例（wsl2, vscode, pipenv）](https://qiita.com/imasaaki/items/25694783ae50dd66303e)
- [WSL2+Docker+VSCodeの開発環境構築とPythonでWebアプリを試すまで](https://zenn.dev/kcabo/articles/c4f9b7fecc503a)

### Linuxコマンドをコマンドプロンプトから利用する
```bash
1. bashを起動して、以降Linuxコマンドを利用可能にする
wsl　　# bash起動
pwd   # Linuxコマンドの実行
exit   # bash終了

2. Linuxコマンドを直接実行する
wsl <command>
```

### Windows/WSL間のファイル・アクセス

```
1. windowsからWSL: エクスプローラで下記パスを入力
\\wsl$

2. WSLからWindows:  /mnt/{ドライブ名}でアクセス
/mnt/c　　　# cドライブの例
```
