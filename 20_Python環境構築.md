## 参考文献
- [WSL2上のUbuntuで最初にする作業まとめ](https://qiita.com/nab/items/18b5b6092ae0fc31a457)

## WSL2 Ubuntu 20.04/22.04/24.04 環境構築例

### Step1. Ubuntu環境の初期設定

```bash
# OSバージョン確認
$ cat /etc/os-release   or  cat /etc/lsb-release
# 各種パッケージ更新 ※　Proxy設定は、必要に応じて事前実施
sudo apt update && sudo apt upgrade -y
sudo apt autoremove -y

# ロケールの確認・更新(WSL環境では通常設定不要。デフォルト設定ではlocalectlは利用できない、または正しく設定済の場合が多い)
$ localectl
$ localectl list-locales
# 日本語ロケールを追加し、更新(日本語環境を使いたい場合のみ実施)
$ sudo apt install -y language-pack-ja
$ sudo localectl set-locale LANG=ja_JP.UTF-8
$ localectl

# 4. タイムゾーンの確認・更新(WSL環境では通常設定不要。デフォルト設定ではtimedatectlは利用できない、または正しく設定済の場合が多い)
$ date
$ timedatectl
# タイムゾーンを日本時間(JST)に変更し、再確認
$ sudo timedatectl set-timezone Asia/Tokyo
```

### Step2. Python環境の構築

```bash
# 各種パッケージのインストール確認
sudo apt update
# 必要なpython環境(pip/venv/python-is-python3: python3をpythonとして扱う等)をインストール
sudo apt install -y python3-pip python3-venv python3-dev  python-is-python3
# 以下は通常の場合、インストール不要。Buildが必要な場合のみ適用
sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev tk-dev libffi-dev liblzma-dev libgdbm-dev libdb-dev
# 動作確認
python -V　| python3 -V
pip -V | pip3 -V
python -m venv -h
```

### Step3. 仮想環境の作成と初期設定
```bash
# 仮想環境を作成
## Case1. システムデフォルトのpython3(例3.8)で仮想環境を作る場合
python3 -m venv py310_venv
# デフォルトで使う環境にリンクを張ると便利
ln -s ~/py310_venv venv
## Case2. 追加インストールしたpython(例:3.9)で仮想環境を作る場合
python3.9 -m venv py39_venv

# 仮想環境に入る: 以下のどちらかを実施
source ./venv/bin/activate
source ./py39_venv/bin/activate
# 仮想環境のpythonバージョンを確認
python -V
pip list
# 初期パッケージを更新
pip install -U pip setuptools
# 必要パッケージをインストール
pip install fastapi
pip install -r requirements.txt
# 全パッケージのインストール完了後にfreeze
pip freeze > requirements.txt
# 仮想環境から抜け出す
deactivate
```

## Tips

### Q. WSL環境のPython開発環境を使って開発する場合は？
Ans1: Pycharm Professional版を利用:[[20_PyCharm]]参照

Ans2: VSCodeを利用: Microsoft:[[WindowsでWeb開発にPythonを使用する]](https://learn.microsoft.com/ja-jp/windows/python/web-frameworks)参照

### Q. 別バージョンのPythonインストールしたい場合は？
Ans: 以下のどちらかの方法でインストールする

#### 方法1: sudo apt install xxxでインストール 
- 参考：英:[How To Install Python 3.10 on Ubuntu 22.04|20.04|18.04](https://computingforgeeks.com/how-to-install-python-on-ubuntu-linux-system/)

```bash
sudo apt update && sudo apt upgrade -y
# 1.  Install the prerequisite for adding custom PPAs.
sudo apt install software-properties-common -y
# 2.  Add the deadsnakes/ppa to your APT package source.
sudo add-apt-repository ppa:deadsnakes/ppa -y
# 3.  Install Python 3.x
sudo apt update
# 3.10の実施例(python3.10-venv/python3.10-devも一緒に入れる)
sudo apt install -y python3.10 python3.10-venv python3.10-dev
# 4. インストール成功を確認
python3.10 -V　 / python3.10 -m venv -h
# Install場所の確認
type python3.10 / which python3.10
```

#### 方法2.  方法1が実施できない場合、ソースからmakeする
- 参考：[Ubuntu - Python 3.9のインストール方法](https://codechacha.com/ja/ubuntu-install-python39/)

```bash
# 1. 必要パッケージの事前インストール
$ sudo apt update
$ sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev libsqlite3-dev wget libbz2-dev

# 2. pythonソース(3.10.11の例)をgetし、make実行　※　かなり時間がかかる
$ wget https://www.python.org/ftp/python/3.10.11/Python-3.10.11.tgz
$ tar -xf Python-3.x.x.tgz
$ cd Python-3.x.x
$ ./configure --enable-optimizations
$ make -j 12

# 3. ビルド完了後にインストール
$ sudo make altinstall
# 4. インストール成功を確認
python3.10 -V　 / python3.10 -m venv -h
# Install場所の確認
type python3.10 / which python3.10
```



