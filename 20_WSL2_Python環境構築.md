## WSL Ubuntu2x.4 LTS の環境構築
- Ubuntu20.4 LTS@2022/07更新
- Ubuntu22.4 LTS@2022/06実施

### 参考文献
- [windowsでのpython開発環境構築例（wsl2, vscode, pipenv）](https://qiita.com/imasaaki/items/25694783ae50dd66303e)
- [WSL2上のUbuntuで最初にする作業まとめ](https://qiita.com/nab/items/18b5b6092ae0fc31a457)

### WSL Ubuntuインストール

Step1. WSL2の実行環境の設定(WSLと仮想マシンのイネーブルを未設定の場合、実施)
```powershell
# powershellを管理者モードで起動し、以下のコマンドでWSLを有効化
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
# 以下のコマンドで"Virtual Machine Platform"を有効化
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all
PCを再起動するかどうか問い合わせがある場合、Yを入力し、再起動する。
```
Step2. Windows StoreからUbuntu20.4 or 22.4をインストール
- powershellを使ってコマンドで行う場合は、Tips記述を参照

### WSL Ubuntus初期設定

1. Ubuntuを起動　※　初回はユーザとパスワードを設定
2. windowsからWSLをアクセス可能にするため、エクスプローラで以下の入力する
```bash
\\wsl$
```

3. proxyの設定:/etc/apt/apt.confを作成し、以下を記載(必要に応じて実施)
```
Acquire::http::proxy "http://id:pass@proxysrv:port/";
Acquire::https::proxy "https://id:pass@proxysrv:port/";
```

4. パッケージの追加・更新
```bash
# アップグレード可能な全パッケージの一括更新　少し時間がかかるかも
sudo apt update && sudo apt upgrade -y
# 各種ビルド環境で使うパッケージの事前インストール(必要に応じて実施)
sudo apt update
sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev tk-dev libffi-dev liblzma-dev libgdbm-dev libdb-dev
# 不要となったパッケージの削除
sudo apt autoremove -y
```

5. shell環境の設定(必要に応じて実施)
- .bash_aliasesを作成し、aliasを追加

### Python環境構築:PIPインストール

```bash
# 1. Python バージョン確認
python3 -V
# 2. pip3をインストール
sudo apt update
sudo apt install -y python3-pip
# 3. pip(pip3)のバージョン確認
which pip3 or pip
pip -V
# 4. pipを最新版に更新する
sudo pip install -U pip
```

### 仮想環境構築:venvのケース

```bash
# Step1. venvインストール
sudo apt install python3.8-venv  # 共通環境にインストールする場合、sudoで行うと色々と楽
# Step2. 仮想環境構築
mkdir ~/[projectdir]
cd [projectdir]
python3 -m venv [venv_name]
# Step3. 作成した仮想環境に入り、パッケージをインストール
source [venv_name]/bin/activate
# 仮想環境でパッケージインストール
pip install xxxx
# Step4. 仮想環境を終了する
deactivate　　　# 仮想環境に入った状態で行う
```

## Tips

### powershellを使ったWSL2インストール
- オフライン環境でのインストール:[WSL2のインストールと更新方法](https://codeaid.jp/blog/wsl2%e3%81%ae%e3%82%a4%e3%83%b3%e3%82%b9%e3%83%88%e3%83%bc%e3%83%ab%e3%81%a8%e6%9b%b4%e6%96%b0%e6%96%b9%e6%b3%95/)
- 参考(Windows Storeを使わない場合)：[How to install wsl2 offline](https://ripon-banik.medium.com/how-to-install-wsl2-offline-b470ab6eaf0e)

```cmd
1. powershellを起動する
2. Ubuntu 20.04をダウンロードする
Invoke-WebRequest -Uri https://aka.ms/wslubuntu2004 -OutFile Ubuntu2004.appx -UseBasicParsing
3. powershellを**管理者モード**で起動する
4. ダウンロードしたファイルがあるディレクトリに移動する
5. ダウンロードしたファイルをインストールする
Add-AppxPackage .\Ubuntu2004.appx
```

### 別バージョンのPythonをシステムに追加インストールする方法
- 参考：[Ubuntu - Python 3.9のインストール方法](https://codechacha.com/ja/ubuntu-install-python39/)

```bash
# 1. 必要パッケージのインストール
$ sudo apt update
$ sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev libsqlite3-dev wget libbz2-dev

# 2. pythonソースをgetし、make実行　※　かなり時間がかかる
$ wget https://www.python.org/ftp/python/3.x.x/Python-3.x.x.tgz
$ tar -xf Python-3.x.x.tgz
$ cd Python-3.x.x
$ ./configure --enable-optimizations
$ make

# 3. ビルド完了後にインストール
$ sudo make altinstall
# インストール成功を確認
$ python3.x -V
```
