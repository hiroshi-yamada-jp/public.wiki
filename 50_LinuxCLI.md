## 参考文献
### コマンド一覧
- UNIX入門:[Linuxコマンド一覧](http://taku.adachi-navi.com/sankou/RedHat/command_linux/~mms/unix/linux_com/index.html)
- Qiita:[Linux コマンド一覧表](https://qiita.com/savaniased/items/d2c5c699188a0f1623ef)
- LinuxMaster.JP:[Linuxコマンド一覧](https://www.linuxmaster.jp/linux_skill/2009/12/linux-5.html) ※　広告がうざい
- [Linux入門](https://webkaru.net/linux/) | [コマンドリファレンス](https://webkaru.net/linux/command-reference/)

### コマンド備忘録
- Qiita:[ubuntu rpm,yumコマンド対応表](https://qiita.com/yasu26@github/items/d0713afe15727ac807c1)
- Qiita:[Linux圧縮/解凍コマンド](https://qiita.com/t-kubo0325/items/158e02aa6b8e62b76242)

------------------------------------
### 初期設定
- [Ubuntu 20.04LTSのWSL2上へのインストールと初期設定](https://www.aise.ics.saitama-u.ac.jp/~gotoh/HowToInstallUbuntu2004OnWSL2.html)

```bash
# 1. Proxy設定 ※必要な場合に実施

# 2. パッケージ更新
$ sudo apt update && sudo apt upgrade -y

# 3. ロケール確認・更新
$ locale
LANG=C.UTF-8
# WSL環境の場合、WSLコマンドウインドウの利用フォントをMSゴシックに変更する
# 日本語環境を追加し、ロケール変更後に、再起動する
$ sudo apt install -y language-pack-ja
$ sudo update-locale LANG=ja_JP.UTF8
# 失敗した場合は、以下に戻す
$ sudo update-locale LANG=C.UTF-8
# 補足：localectlコマンドが使える場合、以下の設定も可能(WSL2環境では利用不可)
$ localectl
$ sudo apt install -y language-pack-ja
$ sudo localectl set-locale LANG=ja_JP.UTF-8


# 4. タイムゾーンの確認・更新
# 以下のコマンドで「アジア」→「東京」を選択
$ sudo dpkg-reconfigure tzdata
# 補足：timedatectlコマンドが使える場合、以下の設定も可能(WSL2環境では利用不可)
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

### sudoコマンド
- 参考: [【 sudo 】コマンド――スーパーユーザー（rootユーザー）の権限でコマンドを実行する](https://atmarkit.itmedia.co.jp/ait/articles/1611/28/news036.html)
```bash
# sudo -E xxxx: 現在の環境変数を保持してコマンドを実行
$ sudo-E pip install xxx
```

### passwd: passwordを変更する

### ディレクトリ操作
1. 指定ディレクトリの強制削除: `rm -rf xxx`
1. 指定ディレクトリ以下の全てのファイルのオーナーを一括変更: `sudo chown -R new-owner dir-name`

--------------------------
### パッケージ管理: apt xxx
- 参考:Qiita:[「apt-get」はもう古い？新しい「apt」コマンドを使ったUbuntuのパッケージ管理](https://linuxfan.info/package-management-ubuntu)
- 参考:Qiita:[aptコマンドチートシート](https://qiita.com/SUZUKI_Masaya/items/1fd9489e631c78e5b007)

```bash
1. パッケージ更新確認
# 更新可能なパッケージ一覧の表示
sudo apt list --upgradable | grep  [xxx]

# 指定パッケージの更新有無確認表示
sudo apt list [xxxxx]

2. パッケージインストール
sudo apt install [xxx]

3. アップグレード可能な全パッケージの一括更新
sudo apt update && sudo apt upgrade -y
# 更新後の後処理:パッケージ更新や削除で不要となったパッケージの削除
sudo apt autoremove   # パッケージの更新に伴い必要なくなったパッケージを削除
sudo apt autoclean    # キャッシュされているが、インストールされていないdebファイル削除

4. パッケージの削除
sudo apt remove パッケージ名
sudo apt purge パッケージ名   # パッケージの完全削除

5. パッケージ表示
dpkg -l　　　　　　　　　     # インストール済みのパッケージ一覧表示
dpkg -L パッケージ名          # パッケージのインストール先を表示
apt search パッケージ名       # パッケージを検索(部分一致)

6. システムのアップグレード
sudo apt update && sudo apt upgrade -y
sudo apt full-upgrade　# システムのアップグレード
# 更新後の後処理:パッケージ更新や削除で不要となったパッケージの削除
sudo apt autoremove   # パッケージの更新に伴い必要なくなったパッケージを削除
sudo apt autoclean    # キャッシュされているが、インストールされていないdebファイル削除

```

### ユーザ管理
- 参考:Qiita:[Ubuntuでユーザーの確認・追加・削除・sudoに追加](https://qiita.com/RYOSKATE/items/81b564b2ab281ec7f27d)

```bash
1. 新規ユーザ作成
$ sudo adduser <user_name>            # 実行結果：ユーザとホームディレクトリが作成される

2. 指定ユーザをsudoに追加
$ sudo gpasswd -a <user_name> sudo

3. ユーザ削除
$ sudo deluser --remove-home <user_name>       # 実行結果：ユーザとホームディレクトリが削除される

4. ユーザのパスワード更新
# 自ユーザのパスワード更新
$ passwd
Enter new UNIX password: xxxxxx
Retype new UNIX password: xxxxxx
passwd: password updated successfully

# 指定ユーザのパスワード更新
$ sudo passwd <user-name>
Enter new UNIX password: xxxxxx
Retype new UNIX password: xxxxxx
passwd: password updated successfully
```

### プロセス管理（ps/jobs/kill)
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

### nohup: ターミナルを閉じてもバックグラウンド処理を実行し続ける
- 参考:[[Linux] Terminalを閉じてもバックグラウンドの処理を実行し続ける](https://blog.katsubemakito.net/linux/nohup)

```bash
$ nohup python app.py & # app.pyをバックグラウンドで実行。実行ログはデフォルトの`nohup.log`に出力
$ nohup python app.py > server.log & # app.pyをバックグラウンドで実行。実行ログは`server.log`に出力
```

### Platform情報

- OS情報:uname
```
$ uname -a
Linux vdi-win10-3-494 4.4.0-19041-Microsoft #488-Microsoft Mon Sep 01 13:43:00 PST 2020 x86_64 x86_64 x86_64 GNU/Linux
```

- OS情報: `cat /etc/os-release` or `cat /etc/lsb-release`
- CPU情報(コア数): `cat /proc/cpuinfo`


- メモリ状況: free -h
```bash
$ free -h
              total        used        free      shared  buff/cache   available
Mem:           24Gi        94Mi        24Gi       0.0Ki       109Mi        24Gi
Swap:         7.0Gi          0B       7.0Gi
```

- ディスク利用状況 `df -h`
```bash
$ df -h /    # ルート以下のディスク状況の利用例
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb        251G  3.6G  235G   2% /
```

### システム管理・サービス状態確認: systemctl
- 参考: Qiita:[systemctl コマンド](https://qiita.com/sinsengumi/items/24d726ec6c761fc75cc9)
- 参考: [systemdとsystemctlコマンド：サービスの自動起動、停止、再起動](https://office54.net/iot/linux/linux-systemd-systemctl)

```bash
# サービス起動・再起動
$ systemctl start xxxxx
$ systemctl restart xxxxx
# サービスの再読み込み
$ systemctl reload xxxxx
# サービス停止
$ systemctl stop xxxxx
# サービス状態表示
$ systemctl status xxxxx

# 現在起動しているサービスの状態確認
$ systemctl list-units -t service | grep xxx
# 全サービスの自動起動可否を確認
$ systemctl list-unit-files -t service | grep xxx

# サービス自動起動の設定・停止
$ systemctl enable xxxxx
$ systemctl disable xxxxx
# サービス自動起動の状態確認
$ systemctl is-enabled xxxxx

# 電源関連
$ systemctl poweroff
$ systemctl reboot
```

### ホスト管理:hostname/host
```bash
$ hostname　　　　　# 自ホスト名
$ hostname -I  # 自ホストのIP Address
$ host localhost  # 自ホストのIP Address
$ hostname -h
Usage: hostname [-b] {hostname|-F file}         set host name (from file)
       hostname [-a|-A|-d|-f|-i|-I|-s|-y]       display formatted name
       hostname                                 display host name
       {yp,nis,}domainname {nisdomain|-F file}  set NIS domain name (from file)
       {yp,nis,}domainname                      display NIS domain name
       dnsdomainname                            display dns domain name
       hostname -V|--version|-h|--help          print info and exit
$ host
Usage: host [-aCdilrTvVw] [-c class] [-N ndots] [-t type] [-W time]
            [-R number] [-m flag] hostname [server]
```

### ネットワーク管理

#### nmapコマンド
```bash
# 自ホストの利用ポート一覧の表示
$ sudo nmap -sTU localhost
```

#### ping(ping/nping:ポート指定のping/traceroute:対象サーバまでのネットワーク経路表示)
```bash
$ nping -p 80,443 <target-host>　　　# ポート番号を指定してping(nping)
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

## Editor:vim
- 参考: Qiita:[Vim初心者に捧ぐ実践的入門](https://qiita.com/okamos/items/c97970ab34ff55ff3167)

## Editor:nano
- 参考:[Vimより簡単なエディタ「nano」を使ってみよう](https://news.mynavi.jp/techplus/article/liunx_win-23/)


## Editor:VSCode (WSL2の場合)
```cmd
1. VSCodeの起動
$ code

2. VSCodeで任意ファイルを編集
$ code <file>
```

## FAQ

#### `gpg: no valid OpenPGP data found`でパッケージがインストールできない場合の対応
Ans. 以下を試す
```
# エラーが発生するケース
$ wget -O - https://debian.neo4j.com/neotechnology.gpg.key | sudo apt-key add -
# 対応策: wget に--no-check-certificate を追加する
$ wget --no-check-certificate -O  - https://debian.neo4j.com/neotechnology.gpg.key | sudo apt-key add -
```

