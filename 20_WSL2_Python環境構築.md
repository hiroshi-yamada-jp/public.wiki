# Ubuntus Python環境の構築

## 参考文献
- [WSL2上のUbuntuで最初にする作業まとめ](https://qiita.com/nab/items/18b5b6092ae0fc31a457)

## WSL Ubuntu20.04 LTSの実施例

### Step1. パッケージ更新
```bash
# 各種パッケージの更新　※　必要に応じて実施
sudo apt update && sudo apt upgrade -y
# 不要となったパッケージ削除
sudo apt autoremove -y
```

### Step2. Python関連パッケージのインストール
```bash
# 各種パッケージのインストール確認
sudo apt update
sudo apt install -y python3-pip python3-venv python3-dev
# python-is-python3: python3をpythonとして扱う
sudo apt install -y python-is-python3
# buildに必要な環境のインストール
sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev tk-dev libffi-dev liblzma-dev libgdbm-dev libdb-dev
# 動作確認
python -V
pip -V
python3 -m venv -h
```

### Step3. 別バージョンのPythonインストール ※　必要な場合のみ実施
#### 方法1: sudo apt install xxxでインストール 
- 参考：英:[How to Install Python 3.7 on Ubuntu 20.04 LTS](https://www.linuxcapable.com/how-to-install-python-3-7-on-ubuntu-20-04-lts/)

```bash
# 1.  Install the prerequisite for adding custom PPAs.
sudo apt install software-properties-common -y
# 2.  Add the deadsnakes/ppa to your APT package source.
sudo add-apt-repository ppa:deadsnakes/ppa -y
# 3.  Install Python 3.x
sudo apt update
# 3.9の実施例(venvも一緒に入れておく)
sudo apt install -y python3.9-venv python3.9
# 4. インストール成功を確認
python3.x -V
which python3.x
```

#### 方法2.  方法1が実施できない場合、ソースからmakeする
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


### Step4. 仮想環境を作成し、必要パッケージをインストール
```bash
# venvをインストール ※　未実施の場合
sudo apt install -y python3-venv
# 仮想環境を作成
## Case1. python3(python3.8)で仮想環境を作る場合
python3 -m venv py38_env
## Case2. 追加インストールしたpython3.x(3.7)で仮想環境を作る場合
python3.7 -m venv py37_env

# 仮想環境に入る
source ./py38_env/bin/activate
# 念のため、pythonバージョンを確認
python -V
pip list
# 初期パッケージを更新
pip install -U pip setuptools
# 必要なパッケージをインストール
pip install fastapi[all]
pip install -r requirements.txt
# 全パッケージのインストール完了後にfreeze
pip freeze > requirements.txt
# 仮想環境から抜け出す
deactivate
```

# Tips

## Linux:別バージョンのPythonを追加インストールする方法
### 方法1: sudo apt install xxxでインストール 
- 参考：英:[How to Install Python 3.7 on Ubuntu 20.04 LTS](https://www.linuxcapable.com/how-to-install-python-3-7-on-ubuntu-20-04-lts/)

```bash
# 1.  Install the prerequisite for adding custom PPAs.
sudo apt install software-properties-common -y
# 2.  Add the deadsnakes/ppa to your APT package source.
sudo add-apt-repository ppa:deadsnakes/ppa -y
# 3.  Install Python 3.x
sudo apt update
# 3.9の実施例(venvも一緒に入れておく)
sudo apt install -y python3.9-venv python3.9
# 4. インストール成功を確認
python3.x -V
which python3.x
```

### 方法2.  方法1が実施できない場合、ソースからmakeする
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
