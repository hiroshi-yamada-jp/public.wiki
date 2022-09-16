## 参考情報

### 公式資料
1. [WSL を使用して Windows に Linux をインストールする](https://docs.microsoft.com/ja-jp/windows/wsl/install)
2. [以前のバージョンの WSL の手動インストール手順](https://docs.microsoft.com/ja-jp/windows/wsl/install-manual#step-3---enable-virtual-machine-feature)
3. [WSL 開発環境を設定する](https://docs.microsoft.com/ja-jp/windows/wsl/setup/environment)
4. [WSL の基本的なコマンド](https://docs.microsoft.com/ja-jp/windows/wsl/basic-commands)

### 参考資料
- [WSL2上のUbuntuで最初にする作業まとめ](https://qiita.com/nab/items/18b5b6092ae0fc31a457)

## WSL Install ※公式資料1&2を参照

### Case1. 初めてのインストール: powershellｗｐ管理者モードで起動後、`wsl --install`実行

### Case2. 過去にインストール済(Case1でWSLヘルプテキストが表示される場合)　

#### Step1. WSL2実行環境の設定　※　未設定の場合のみ実施
```powershell
# 1. powershellを管理者モードで起動
# 2. Linux 用 Windows サブシステムを有効化
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
# 3. 仮想マシン機能を有効化
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all
PCを再起動するかどうか問い合わせがある場合、Yを入力し、再起動
# 4. WSL2 を既定バージョンに設定
wsl --set-default-version 2
```

#### Step2. WSL2のインストール

方法1:コマンドによるインストール
```powershell
# 1. powershellを管理者モードで起動
# 2. インストール可能なディストリビューションの一覧を確認
wsl --list --online
インストールできる有効なディストリビューションの一覧を次に示します。
'wsl --install -d <Distro>' を使用してインストールします。
NAME            FRIENDLY NAME
Ubuntu          Ubuntu
....
Ubuntu-18.04    Ubuntu 18.04 LTS
Ubuntu-20.04    Ubuntu 20.04 LTS
# 3. 指定ディストリビューションをインストールする
wsl --install -d Ubuntu or wsl --install -d Ubuntu-20.04
# 4. 完了後、Ubuntuが自動起動されるので、初回はユーザとパスワードを設定する
```

方法2:インストーラをダウンロードしてインストール

```powershell
# 1. powershellを管理者モードで起動
# 2. Ubuntuのダウンロードする　または、公式資料サイトのダウンロード一覧からダウンロードする
Invoke-WebRequest -Uri https://aka.ms/wslubuntu2004 -OutFile Ubuntu2004.appx -UseBasicParsing
# 3. ダウンロードしたファイルがあるディレクトリに移動し、インストール実行
cd xxx
Add-AppxPackage .\Ubuntu2004.appx
```

## WSL Ubuntu Setup ※公式資料#3を参照
1. Ubuntuを起動　※　初回の場合は、ユーザとパスワードを設定
2. windowsからWSLをアクセス可能にする: エクスプローラで`\\wsl$`を入力
3. proxy設定: [[52_WSL_Tips]]参照　※　必要に応じて実施
4. パッケージの追加・更新
```bash
sudo apt update && sudo apt upgrade -y
sudo apt autoremove -y
```

## WSL Command: 公式資料4を参照

## 付録
- インストールでエラーが起きる場合：下記資料の手順4を参照し、Linux カーネル更新プログラム パッケージをダウンロードして実行する
[以前のバージョンの WSL の手動インストール手順](https://docs.microsoft.com/ja-jp/windows/wsl/install-manual)

