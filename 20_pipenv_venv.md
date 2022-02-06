## venv
- 公式：[venv:仮想環境の作成](https://docs.python.org/ja/3/library/venv.html)
- Qiita:[venv: Python 仮想環境管理](https://qiita.com/fiftystorm36/items/b2fd47cf32c7694adc2e)

### 使い方(簡単）

```bash
# Step1. 仮想環境の作成
$ mkdir ~/[projectdir]
$ cd [projectdir]
$ python3 -m venv [new_vnv_name]
$ ls -al   # 環境作成を確認

# Step2. 作成した仮想環境を有効ににしてpipでパッケージをインストールする
$ $ cd ~/myapp
$ $ source [new_vnv_name]/bin/activate
この状態でpipコマンドでパッケージをインストールすると他に影響を与えない

# Step3. 仮想環境を終了
$ deactivate　　　# 仮想環境に入った状態で行う

# 4. 仮想環境の削除
$ rm -rf [.venv]
```

## pipenv公式
- 公式：[Pipenv: 人間のためのPython開発ワークフロー](https://pipenv-ja.readthedocs.io/ja/translate-ja/)

- ゼロから学ぶPython [pipenv](https://rinatz.github.io/python-book/ch04-05-pipenv/)
：初心者向けで分かりやすい
- [最低限のpipenvの使い方](https://takake-blog.com/pipenv-how-to-use/)
- Qiita:[Pipenvを使ったPython開発まとめ](https://qiita.com/y-tsutsu/items/54c10e0b2c6b565c887a) 
: pyenv+pipenvの環境設定

### pipenv 使い方

### pipenvで仮想環境構築
1. pipenvをインストール
```bash
# pipenvをインストール
sudo pip install pipenv  # 共通環境にインストールする場合、sudoで行うと色々と楽
# pipenvコマンドの実行確認
pipenv -h
pipenv --version
```

2. pipenvの可能環境構築　（ディレクトリを変えれば複数作成可能）
```bash
mkdir python38    # pipenv環境用のディレクトリを作成し、移動
cd python38    # pipenv環境用のディレクトリに移動
# 仮想環境の作成（3.8の環境を作成する場合）
pipenv --python 3.8
```

3. 作成した仮想環境に入る
```bash
cd python38　　# pipenv環境用のディレクトリに移動
pipenv shell   # pipenv環境にはいる
```

4. pipenv環境でパッケージインストール
```bash
# パターン1. pipenv を使ってPythonパッケージを個別インストール
$ pipenv install [pkg-name]
$ pipenv install -r ./requirements.txt　# requirements.txtからの一括インストール

# パターン2. Pipfile/Pipfile.lockファイルから動作環境を構築
$ pipenv install　# Pipfileファイルから動作環境を再現
$ pipenv sync # Pipfile.lockファイルから動作環境を再現する場合

# パターン3. 仮想環境を有効にして通常のpipコマンドでインストールする
$ pipenv shell　# 仮想環境を有効にする
$ pip install fastapi[all] # fastapiパッケージ一式を仮想環境にインストール
$ exit      # 仮想環境から抜け出す
$ pipenv install fastapi[all]   # pipenv環境でfastapiパッケージ一式をインストールする例
```
pipenvの詳細は、[[20_pipenv_virtualenv]]を参照

## オフライン環境でのWSL2インストール
- オフライン環境でのインストール:[WSL2のインストールと更新方法](https://codeaid.jp/blog/wsl2%e3%81%ae%e3%82%a4%e3%83%b3%e3%82%b9%e3%83%88%e3%83%bc%e3%83%ab%e3%81%a8%e6%9b%b4%e6%96%b0%e6%96%b9%e6%b3%95/)
- 参考(Windows Storeを使わない場合)：[How to install wsl2 offline](https://ripon-banik.medium.com/how-to-install-wsl2-offline-b470ab6eaf0e)

```cmd
1. powershellを起動する
2. Ubuntu 20.04をダウンロードする
Invoke-WebRequest -Uri https://aka.ms/wslubuntu2004 -OutFile Ubuntu.appx -UseBasicParsing
3. powershellを管理者モードで起動する
4. ダウンロードしたファイルがあるディレクトリに移動する
5. ダウンロードしたファイルをインストールする
Add-AppxPackage .\Ubuntu.appx # 一般系：Add-AppxPackage .\<app_name>.appx
```

### Step1. 環境構築
```bash
# pipenvのインストール
$ (sudo) pip3 install pipenv

# 仮想環境の作成: # 環境構築用のディレクトリを作成し、そこで仮想環境で利用するPythonバージョンを指定
mkdir [xxxx]
cd [xxx]
# 例1. Python3系で初期化する
$ pipenv --python 3
# 例2. Python3.8で初期化する。pyenvがインストール済の場合、Pythonインストールも併せて実行される
$ pipenv --python 3.8
```

### Step2. 仮想環境で必要パッケージのインストール

```bash
# 仮想環境にはいり次のことを行う
cd [xxx]
pipenv shell
# パターン1. pipenv を使ってPythonパッケージを個別インストール
# pipenv を使ってパッケージをインストールするとPipfileにパッケージが追加される
$ pipenv install [pkg-name]
$ pipenv install -r ./requirements.txt　# requirements.txtからの一括インストール

# パターン2. Pipfile/Pipfile.lockファイルから動作環境を構築
$ pipenv install　# Pipfileファイルから動作環境を再現
$ pipenv sync # Pipfile.lockファイルから動作環境を再現する場合

# パターン3. 仮想環境を有効にして通常のpipコマンドでインストールする
$ pipenv shell　# 仮想環境を有効にする
$ pip install fastapi[all] # fastapiパッケージ一式を仮想環境にインストール
$ exit      # 仮想環境から抜け出す
```

### Step3. 仮想環境で実行

```bash
# 作成したディレクトリに移動し、仮想環境にはいる
cd [xxx]
pipenv shell
pip listで実行環境を確認する
```

### よく使うpipenvコマンド
```bash
# 仮想環境のパス名の確認
$ pipenv --venv
/home/..../py38_pipenv-R1DvS6hf

# 仮想環境にはいる
$ pipenv shell
(py38_pipenv) $

# ヘルプコマンド
$ pipenv -h
Usage Examples:
   Create a new project using Python 3.7, specifically:
   $ pipenv --python 3.7

   Remove project virtualenv (inferred from current directory):
   $ pipenv --rm

   Install all dependencies for a project (including dev):
   $ pipenv install --dev

   Create a lockfile containing pre-releases:
   $ pipenv lock --pre

   Show a graph of your installed dependencies:
   $ pipenv graph

   Check your installed dependencies for security vulnerabilities:
   $ pipenv check

   Install a local setup.py into your virtual environment/Pipfile:
   $ pipenv install -e .

   Use a lower-level pip command:
   $ pipenv run pip freeze
```



