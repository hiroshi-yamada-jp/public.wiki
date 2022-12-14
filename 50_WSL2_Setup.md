## 参考情報

### 公式資料
1. [WSL を使用して Windows に Linux をインストールする](https://docs.microsoft.com/ja-jp/windows/wsl/install)
2. [以前のバージョンの WSL の手動インストール手順](https://docs.microsoft.com/ja-jp/windows/wsl/install-manual#step-3---enable-virtual-machine-feature)
| ダウンロード可能な一覧をここに記載
3. [WSL 開発環境を設定する](https://docs.microsoft.com/ja-jp/windows/wsl/setup/environment)
4. [WSL の基本的なコマンド](https://docs.microsoft.com/ja-jp/windows/wsl/basic-commands)
5. [Linux 用 Windows サブシステム上のデータベースの概要](https://docs.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-database)

### 参考資料
- [WSL2上のUbuntuで最初にする作業まとめ](https://qiita.com/nab/items/18b5b6092ae0fc31a457)

## WSL Install ※公式資料1&2を参照

### Case1. 初回インストールの場合: powershellを管理者モードで`wsl --install`を 実行

### Case2. Case1でWSLヘルプテキストが表示され、インストールが実行されない場合

#### Step1. WSL2実行環境の設定
```powershell
# 1. powershellを管理者モードで起動
# 2. Linux 用 Windows サブシステムを有効化
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
# 3. 仮想マシン機能を有効化:PCを再起動するかどうか問い合わせがある場合、Yを入力し、再起動
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all
# 4. WSL2 を既定バージョンに設定
wsl --set-default-version 2
```

#### Step2. WSLにUbuntu 20.4等をインストール ※2022年9月現在、Ubuntu 22.04 LTSは表示されない

方法1: コマンドによるインストール 
```powershell
# 1. powershellを管理者モードで起動
# 2. インストール可能なディストリビューション一覧を確認
> wsl --list --online
インストールできる有効なディストリビューションの一覧を次に示します。
'wsl --install -d <Distro>' を使用してインストールします。
NAME            FRIENDLY NAME
Ubuntu          Ubuntu
....
Ubuntu-20.04    Ubuntu 20.04 LTS  <-- 今回はこれを実施
# 3. 指定ディストリビューションをインストール
wsl --install -d Ubuntu or wsl --install -d Ubuntu-20.04
# 4. 完了後、Ubuntuが自動起動されるので、初回はユーザとパスワードを設定する
```

方法2:インストーラをダウンロードしてコマンドでインストール

```powershell
# 1. powershellを管理者モードで起動
# 2. Ubuntuのダウンロード:以下のコマンドのどれかを実行
Invoke-WebRequest -Uri https://aka.ms/wslubuntu2004 -OutFile Ubuntu2004.appx -UseBasicParsing    # Ubuntu 20.04
Invoke-WebRequest -Uri https://aka.ms/wslubuntu2204 -OutFile Ubuntu2204.appx -UseBasicParsing    # Ubuntu 22.04
# 3. ダウンロードしたファイルのディレクトリに移動し、インストール実行
cd xxx
Add-AppxPackage .\Ubuntu2004.appx
```

方法3:インストーラをダウンロードしてインストール

```powershell
# 1. powershellを管理者モードで起動
# 2. Ubuntuのダウンロード：ブラウザで以下のどれかのアドレスにアクセス
https://aka.ms/wslubuntu2004　# Ubuntu 20.04
https://aka.ms/wslubuntu2204  # Ubuntu 22.04
# 3. ダウンロードしたファイルをダブルクリックして実行
```

## Ubuntu Setup ※公式資料#3を参照
1. Ubuntuを起動　※　初回の場合は、ユーザとパスワードを設定
2. windowsからWSLをアクセス可能にする: エクスプローラで`\\wsl$`を入力
3. proxy設定: [[52_WSL_Tips]]参照　※　必要に応じて実施
4. パッケージの追加・更新
```bash
sudo apt update && sudo apt upgrade -y
sudo apt autoremove -y
```

## WSL UbuntuにPyhon環境構築
- [[20_Python環境構築]]参照

## WSLに各種DBセットアップ
詳細は公式資料5を参照。　以下に実際にためした実施方法を記載

### PostgreSQL on Ubuntu20.4 
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib -y
# インストール結果の確認
psql --version
# passwordの設定
sudo passwd postgres
sudo service postgresql start
```

```bash
# 覚えておくべきコマンド
sudo service postgresql status    # データベースの状態確認
sudo service postgresql start     # データベースの実行開始
sudo service postgresql stop     # データベースの実行停止
```

## インストールTips

### WSLのProxy環境の設定

#### /etc/apt/apt.conf: 以下を記載

```console
Acquire::http::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
Acquire::https::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
```

#### ~/.bashrc: proxy設定を追加

```console
function proxy_on(){
  # 認証が必要なプロキシ
  PROXY="http://<user>:<pwd>@xxx.proxy.com:8080/"
  export http_proxy=$PROXY
  export https_proxy=$PROXY
  export ftp_proxy=$PROXY
  export no_proxy="localhost,127.0.0.1"
  # 大文字しか認識しないプログラム用設定
  export HTTP_PROXY=$PROXY
  export HTTPS_PROXY=$PROXY
  export FTP_PROXY=$PROXY
  export NO_PROXY="localhost,127.0.0.1"
}
proxy_on
```

#### ~/.curlrc: 以下を記載
```console
proxy="http://<user>:<pwd>@xxx.proxy.com:8080/"
```

#### ~/.wgetrc: 以下を記載
```console
http_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
https_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
ftp_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
```

### インストールエラーが起きる場合
[以前のバージョンの WSL の手動インストール手順](https://docs.microsoft.com/ja-jp/windows/wsl/install-manual)
の手順4を参照し、Linux カーネル更新プログラム パッケージをダウンロードして実行する

### Ubuntu20.04 LTSをUbuntu 22.04 LTSにOS更新する場合
Zenn:[【WSL2】Ubuntu 20.04.4 LTS を 22.04 LTS へアップグレードした](https://zenn.dev/ryuu/articles/upgrade-ubuntu2204-wsl)を参照

#### 要点:下記操作で実行可能だった

```bash
# 事前準備
cat /etc/os-release
sudo apt update && sudo apt upgrade
# ディストリビューションのアップグレードを確認するために必要なパッケージをインストール
sudo apt dist-upgrade && sudo apt install update-manager-core
# 以下のファイルでPrompt=ltsとなっていることを確認
sudo cat /etc/update-manager/release-upgrades
# Upgradeの実行（時間が少しかかる): 途中で実行確認メッセージがでるので、yで実行する
sudo do-release-upgrade -d
```

