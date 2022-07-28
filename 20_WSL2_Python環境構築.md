# Ubuntus Python環境の構築

## 参考文献
- [windowsでのpython開発環境構築例（wsl2, vscode, pipenv）](https://qiita.com/imasaaki/items/25694783ae50dd66303e)
- [WSL2上のUbuntuで最初にする作業まとめ](https://qiita.com/nab/items/18b5b6092ae0fc31a457)


## WSL Ubuntu20.04 LTSでの実施例

1. パッケージ更新
```bash
# 各種パッケージの更新　※　必要に応じて実施
sudo apt update && sudo apt upgrade -y
# 不要となったパッケージ削除
sudo apt autoremove -y
```

2. Python関連パッケージのインストール
```bash
# 現在のバージョンの確認
python3 -V
# 各種パッケージのインストール確認
sudo apt update
sudo apt install -y python3-pip
sudo apt install -y python3-venv
sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev tk-dev libffi-dev liblzma-dev libgdbm-dev libdb-dev
sudo apt install -y python3-dev

# pip(pip3)の動作確認
which pip3 or pip
pip -V
```

Step7. 別バージョンのPythonインストール ※　必要な場合のみ実施
- インストール作業は、下記Tips参照

Step8. pipenv インストール
- インストールと初期設定作業は [[20_pipenv]] を参照



## 補足Tips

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

## Linux:別バージョンのPythonを追加インストールする方法
### 方法1. sudo 
- 参考：英:[How to Install Python 3.7 on Ubuntu 20.04 LTS](https://www.linuxcapable.com/how-to-install-python-3-7-on-ubuntu-20-04-lts/)

```bash
# 1.  Install the prerequisite for adding custom PPAs.
sudo apt install software-properties-common -y
# 2.  Add the deadsnakes/ppa to your APT package source.
sudo add-apt-repository ppa:deadsnakes/ppa -y
# 3.  Install Python 3.x(3.7の例）
sudo apt update && sudo apt install python3.7 -y
# 4. インストール成功を確認
python3.x -V
which python3.x
```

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
$ make -j 12

# 3. ビルド完了後にインストール
$ sudo make altinstall
# 4. インストール成功を確認
$ python3.x -V
$ which python3.x
```
