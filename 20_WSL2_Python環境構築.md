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

3. proxy設定(必要に応じて実施)
- /etc/apt/apt.confを作成し、以下を記載
```
Acquire::http::proxy "http://id:pass@proxysrv:port/";
Acquire::https::proxy "https://id:pass@proxysrv:port/";
```

- .bashrc/.curlrcにProxy設定追加

4. shell環境の設定(必要に応じて実施)
- .bash_aliasesを作成し、aliasを追加

5. パッケージの追加・更新
```bash
# 各種ビルド環境で使うパッケージの事前インストール(必要に応じて実施)
sudo apt update
sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev tk-dev libffi-dev liblzma-dev libgdbm-dev libdb-dev
# 不要となったパッケージの削除
sudo apt autoremove -y
```



### Python環境構築:PIPインストール

```bash
# 1. Python バージョン確認
python3 -V
# 2. pip3をインストール
sudo apt update && sudo apt install -y python3-pip
# 3. pip(pip3)のバージョン確認
which pip3 or pip
pip -V
```

### 仮想環境構築
- 参考情報：[[20_pipenv_venv]]

- Step1. 参考情報を参照し、venvをインストールする
- Step2. 参考情報を参照し、追加するPythonバージョンをvenvを使ってインストールする。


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

## Linux:別バージョンのPythonを追加インストールする方法
### 方法1. sudo 
- 参考：英:[How to Install Python 3.7 on Ubuntu 20.04 LTS](https://www.linuxcapable.com/how-to-install-python-3-7-on-ubuntu-20-04-lts/)


### 方法2. ソースからmakeして追加する方法
- 参考：[Ubuntu - Python 3.9のインストール方法](https://codechacha.com/ja/ubuntu-install-python39/)

```bash
# 1. 必要パッケージの事前インストール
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
