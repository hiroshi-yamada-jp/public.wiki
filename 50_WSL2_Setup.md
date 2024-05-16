## 参考情報

### 公式資料
1. [WSL を使用して Windows に Linux をインストールする](https://docs.microsoft.com/ja-jp/windows/wsl/install)
2. [以前のバージョンの WSL の手動インストール手順](https://docs.microsoft.com/ja-jp/windows/wsl/install-manual#step-3---enable-virtual-machine-feature)
| ダウンロード可能な一覧をここに記載
3. [WSL 開発環境を設定する](https://docs.microsoft.com/ja-jp/windows/wsl/setup/environment)
4. [WSL の基本的なコマンド](https://docs.microsoft.com/ja-jp/windows/wsl/basic-commands)
5. [Linux 用 Windows サブシステム上のデータベースの概要](https://docs.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-database)

## WSL Install ※公式資料1&2を参照

### Case1. 初回インストールの場合: powershellを管理者モードで起動し、`wsl --install`を 実行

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

#### Step2. WSLにUbuntuをインストール

方法1: コマンドによるインストール 
```powershell
# 1. powershellを管理者モードで起動
# 2. インストール可能なディストリビューション一覧を確認
> wsl --list --online
NAME            FRIENDLY NAME
Ubuntu          Ubuntu
....
Ubuntu-20.04    Ubuntu 20.04 LTS
Ubuntu-22.04    Ubuntu 22.04 LTS
Ubuntu-24.04    Ubuntu 24.04 LTS

# 3. 指定ディストリビューションをインストール
wsl --install -d Ubuntu-20.04  |  buntu-22.04

# 4. 完了後、Ubuntuが自動起動されるので、初回はユーザとパスワードを設定する
```

方法2:インストーラをダウンロードしてインストール

```powershell
# 1. powershellを管理者モードで起動
# 2. Ubuntuのダウンロード:以下のコマンドのどれかを実行
Invoke-WebRequest -Uri https://aka.ms/wslubuntu2004 -OutFile Ubuntu2004.appx -UseBasicParsing    # Ubuntu 20.04
Invoke-WebRequest -Uri https://aka.ms/wslubuntu2204 -OutFile Ubuntu2204.appx -UseBasicParsing    # Ubuntu 22.04
# 3. ダウンロードしたファイルのディレクトリに移動し、インストール実行
cd xxx
Add-AppxPackage .\Ubuntu2004.appx
```

## Ubuntu Setup ※公式資料#3を参照
1. Ubuntuを起動　※　初回の場合は、ユーザとパスワードを設定
2. windowsからWSLをアクセス可能にする: エクスプローラで`\\wsl$`を入力
3. 以後の手順は[[]]参照


## Tips

### Q. コンソールでの文字化けの解消
- Ans: ターミナルのフォントに日本語フォントを設定する(MSゴシックなど)

### Q. 上記手順でインストールエラーが起きた場合
-Ans: [以前のバージョンのWSLの手動インストール手順](https://docs.microsoft.com/ja-jp/windows/wsl/install-manual)の手順4を参照。
Linuxカーネル更新プログラムパッケージをダウンロードして実行する

### Q. Ubuntu20.04 LTSをUbuntu 22.04 LTSにOS更新する場合
-Ans:[【WSL2】Ubuntu 20.04.4 LTSを22.04 LTS へアップグレードした](https://zenn.dev/ryuu/articles/upgrade-ubuntu2204-wsl)参照

#### 要点:下記操作の実行で成功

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

