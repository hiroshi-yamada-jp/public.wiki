# Linux(Ubuntu) Command

## 参考
### Linuxコマンド一覧
- UNIX入門:[Linuxコマンド一覧](http://taku.adachi-navi.com/sankou/RedHat/command_linux/~mms/unix/linux_com/index.html)
- Qiita:[Linux コマンド一覧表](https://qiita.com/savaniased/items/d2c5c699188a0f1623ef)
- LinuxMaster.JP:[Linuxコマンド一覧](https://www.linuxmaster.jp/linux_skill/2009/12/linux-5.html) ※　広告がうざい

### Linuxコマンド備忘録
- Qiita:[ubuntu rpm,yumコマンド対応表](https://qiita.com/yasu26@github/items/d0713afe15727ac807c1)
- Qiita:[Linux圧縮/解凍コマンド](https://qiita.com/t-kubo0325/items/158e02aa6b8e62b76242)
- [Ubuntu 18.04 LTS に Docker をインストールする](https://www.softek.co.jp/SID/support/sidfmvm/guide/install-docker-ubuntu1804.html) :未検証

------------------------------------
### 初期設定
- [Ubuntu 20.04LTSのWSL2上へのインストールと初期設定](https://www.aise.ics.saitama-u.ac.jp/~gotoh/HowToInstallUbuntu2004OnWSL2.html)

```bash
# 1. Proxyの設定
# 2. パッケージの更新
$ sudo apt update && sudo apt upgrade -y

# 3. 日本語ロケールの確認・更新
# 3-1: 現ロケールの確認
$ locale
LANG=C.UTF-8
# 3-2. WSLウインドウの利用フォントをMSゴシックに変更する
# 3-3. 日本語環境を追加し、ロケール変更後に、再起動する
$ sudo apt install -y language-pack-ja
$ sudo update-locale LANG=ja_JP.UTF8
# 3-9. 失敗した場合は、以下に戻す
$ sudo update-locale LANG=C.UTF-8
# 補足：以下の方法は、WSL2環境では実行不可
$ localectl
$ sudo apt install -y language-pack-ja
$ sudo localectl set-locale LANG=ja_JP.UTF-8

# 4. タイムゾーンの確認・更新
# 4-1. 以下のコマンドで「アジア」→「東京」を選択
$ sudo dpkg-reconfigure tzdata
# 補足：以下の方法は、WSL2環境では実行不可であった。
$ timedatectl
$ sudo timedatectl set-timezone Asia/Tokyo
```

## コマンド全般
```bash
# コマンドの使い方の確認: XXXコマンドについて以下のどれかを入力する
help [xxx]
man [xxx]
xxxx  --help or  -h
```

### sudoコマンドのオプション
-[【 sudo 】コマンド――スーパーユーザー（rootユーザー）の権限でコマンドを実行する](https://atmarkit.itmedia.co.jp/ait/articles/1611/28/news036.html)
- sudo -E: 現在の環境変数を保持してコマンドを実行: sudo-E pip install xxx

### passwd: passwordを変更する

### ディレクトリ操作
1. 指定ディレクトリの強制削除: $ rm -rf xxx

--------------------------
## パッケージ管理
- 便利:[「apt-get」はもう古い？新しい「apt」コマンドを使ったUbuntuのパッケージ管理](https://linuxfan.info/package-management-ubuntu)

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

4. ユーザのパスワード更新

```bash
# 実行例:自ユーザの更新
$ passwd
Enter new UNIX password: xxxxxx
Retype new UNIX password: xxxxxx
passwd: password updated successfully

# 実行例:指定ユーザの更新
$ sudo passwd <user-name>
Enter new UNIX password: xxxxxx
Retype new UNIX password: xxxxxx
passwd: password updated successfully
```

## プロセス管理（ps/jobs/kill)
```
# プロセスの確認
$ ps -e or ps -A　# 全プロセスの確認
$ ps -aux or ps aux　# 全プロセスの確認　こちらのほうが見やすい
$ ps aux | grep python　# 特定ジョブの確認
$ jobs # 実行したターミナルで実行中のプロセスだけを表示

# 指定プロセスの終了
$ kill -9 [pid] # 指定プロセスの強制終了(-9)
$ pkill python　# 同じプロセス名をまとめてkill
```

## コマンド実行

### nohup: ターミナルを閉じてもバックグラウンド処理を実行し続ける
- 参考:[[Linux] Terminalを閉じてもバックグラウンドの処理を実行し続ける](https://blog.katsubemakito.net/linux/nohup)
```
$ nohup python app.py & # app.pyをバックグラウンドで実行。実行ログはデフォルトの`nohup.log`に出力
$ nohup python app.py > server.log & # app.pyをバックグラウンドで実行。実行ログは`server.log`に出力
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

2. /etc下の情報(os-release/lsb-release)を確認する。
```
$ cat /etc/os-release
NAME="Ubuntu"
VERSION="18.04.5 LTS (Bionic Beaver)"
(以下略)

$ cat /etc/lsb-release
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=22.04
DISTRIB_CODENAME=jammy
DISTRIB_DESCRIPTION="Ubuntu 22.04 LTS"
```

### メモリサイズ・CPU情報・ディスク容量
- 参照：[https://www.utakata.work/entry/20180309/1520557200](https://www.utakata.work/entry/20180309/1520557200)

```bash
# メモリ容量
$ free -h
              total        used        free      shared  buff/cache   available
Mem:          7.8Gi       2.2Gi       2.2Gi       1.0Mi       3.3Gi       5.3Gi
Swap:         4.0Gi       157Mi       3.8Gi

# CPUコア数
$ cat /proc/cpuinfo

# ディスク容量
$ df -h
```

### システム管理: systemctl
- 参考: Qiita:[systemctl コマンド](https://qiita.com/sinsengumi/items/24d726ec6c761fc75cc9)

```bash
# サービス起動・再起動
$ systemctl start xxxxx
$ systemctl restart xxxxx
# サービス停止
$ systemctl stop xxxxx
# サービス状態表示
$ systemctl status xxxxx

# サービス自動起動の設定・停止
$ systemctl enable xxxxx
$ systemctl disable xxxxx
# サービス自動起動の状態確認
$ systemctl is-enabled xxxxx

# 電源関連
$ systemctl poweroff
$ systemctl reboot
```

### ホスト管理: hostname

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

## SSH設定(Linux Server)
- [[Ubuntu server 18.04 SSH]](http://www.yamamo10.jp/yamamoto/comp/home_server/WEB_server3/ssh/index.php)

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

