# pipenv
- 公式：[Pipenv: 人間のためのPython開発ワークフロー](https://pipenv-ja.readthedocs.io/ja/translate-ja/)

## 参考情報
- ゼロから学ぶPython [pipenv](https://rinatz.github.io/python-book/ch04-05-pipenv/)
：初心者向けで分かりやすい
- [最低限のpipenvの使い方](https://takake-blog.com/pipenv-how-to-use/)
- Qiita:[Pipenvを使ったPython開発まとめ](https://qiita.com/y-tsutsu/items/54c10e0b2c6b565c887a) 
: pyenv+pipenvの環境設定

## 仮想環境の構築

### Linux環境　(Ubuntu18 or 20)

#### Step1. インストール
```bash
# 1. 以下のどちらかでInstall ※　sudoで行ってインストールするとpath設定が不要で、色々楽
sudo pip install pipenv
sudo apt install pipenv
# 2. pipenvコマンドの実行確認
pipenv --version
pipenv -h
```

#### Step2. 仮想環境構築　※　ディレクトリを変えれば複数作成可能
```bash
# 1. pipenv環境用のディレクトリを作成し、移動
mkdir python37 
cd python37
# 2. 仮想環境の作成 ※　利用可能バージョンはインストール済バージョン。異なるバージョンを使う場合、必要バージョンを事前インストールしておく
pipenv --python 3 # python3.x(システム標準)環境を作成する場合
pipenv --python 3.7 # version 3.7環境を作成する場合
# 仮想環境にはいり、バージョンを確認
$ pipenv shell
(python37-xxx) xxx@xxxx:~/python37$ python -V
Python 3.7.13
# 仮想環境から抜ける
(python37-xxx) xxx@xxxx:~/python37$ exit
```

#### Step3. 仮想環境に必要パッケージをインストール

```bash
# 仮想環境にはいり、パッケージをインストールする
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

## コマンド

### 仮想環境関連

```bash
# 仮想環境のパス名の確認
$ pipenv --venv
/home/..../py38_pipenv-R1DvS6hf

# 仮想環境にはいる
$ pipenv shell
(py38_pipenv) $

# 仮想環境から抜ける
$ exit
```

### コマンド一覧

```bash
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

