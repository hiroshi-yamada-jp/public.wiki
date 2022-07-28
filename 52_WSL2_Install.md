## 参考情報

### 公式資料
1. [WSL を使用して Windows に Linux をインストールする](https://docs.microsoft.com/ja-jp/windows/wsl/install)
2. [以前のバージョンの WSL の手動インストール手順](https://docs.microsoft.com/ja-jp/windows/wsl/install-manual#step-3---enable-virtual-machine-feature)
3. [WSL 開発環境を設定する](https://docs.microsoft.com/ja-jp/windows/wsl/setup/environment)

### Step1. WSL2 Ubuntuインストール
#### Case1. 初めてインストールする場合　※公式資料#1を参照
```powershell
# powershellを管理者モードで起動し、以下のコマンドを実行する
wsl --install
```

#### Case2. 過去にインストール済の場合(Case1でWSLヘルプテキストが表示される場合)　※公式資料#2を参照
```powershell
# 1. powershellを管理者モードで起動する
# 2. Linux 用 Windows サブシステムを有効にする
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
# 3. 仮想マシンの機能を有効にする
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
# 4. PCを再起動して WSL のインストールを完了し、WSL 2 に更新
# 5. Linux カーネル更新プログラム パッケージをダウンロードし、実行

```

Step1. WSL2の実行環境の設定(WSLと仮想マシンのイネーブルを未設定の場合、実施)
```powershell
# powershellを管理者モードで起動し、以下のコマンドでWSLを有効化
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
# 以下のコマンドで"Virtual Machine Platform"を有効化
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all
PCを再起動するかどうか問い合わせがある場合、Yを入力し、再起動する。
```


### WSL2 Ubuntuインストール(旧記述)

Step1. WSL2の実行環境の設定(WSLと仮想マシンのイネーブルを未設定の場合、実施)
```powershell
# powershellを管理者モードで起動し、以下のコマンドでWSLを有効化
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
# 以下のコマンドで"Virtual Machine Platform"を有効化
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all
PCを再起動するかどうか問い合わせがある場合、Yを入力し、再起動する。
```
Step2. Windows StoreからUbuntu20.4 or 22.4をインストール
- powershellを使ってコマンドで行う場合は、下記Tips参照

### powershellを使ったWSL2インストール
```cmd
1. powershellを起動する
2. Ubuntu 20.04をダウンロードする
Invoke-WebRequest -Uri https://aka.ms/wslubuntu2004 -OutFile Ubuntu2004.appx -UseBasicParsing
3. powershellを**管理者モード**で起動する
4. ダウンロードしたファイルがあるディレクトリに移動する
5. ダウンロードしたファイルをインストールする
Add-AppxPackage .\Ubuntu2004.appx
```

### WSL Ubuntus初期設定
Step1. Ubuntuを起動　※　初回はユーザとパスワードを設定
Step2. windowsからWSLをアクセス可能にする: エクスプローラで`\\wsl$`を入力し、アクセス可能にする
Step3. proxy設定　※　必要な場合のみ実施
- /etc/apt/apt.confを作成し、以下を記載
```bash
Acquire::http::proxy "http://id:pass@proxysrv:port/";
Acquire::https::proxy "https://id:pass@proxysrv:port/";
```

- .bashrc/.curlrc/.wgetrcにProxy設定追加

Step4. shell環境の設定(必要に応じて実施)
- .bash_aliasesを作成し、aliasを追加

Step5. パッケージの追加・更新
```bash
# 各種ビルド環境で使うパッケージの事前インストール(必要に応じて実施)
sudo apt update && sudo apt upgrade -y
sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev tk-dev libffi-dev liblzma-dev libgdbm-dev libdb-dev
# 不要となったパッケージ削除
sudo apt autoremove -y
```




