## venv
- 公式：[venv: 人間のためのPython開発ワークフロー](https://docs.python.org/ja/3/library/venv.html)

### 参考資料
- 1: [pyenv で複数バージョンを管理する 【Ubuntu】](https://ai-can-fly.hateblo.jp/entry/how-to-use-pyenv)
: とても丁寧で分かりやすい


## Linux環境での環境構築　(WSL2 ubuntu 20.4での実施結果)
- 参考資料1の記載手順通りでOK

#### Step1. venvインストール

```bash
# 1. pyenv のソースコードを clone
git clone https://github.com/pyenv/pyenv.git ~/.pyenv
# 2. 環境変数を定義
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
# 3. pyenv 初期化処理を .bashrc へ追記
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bashrc
source ~/.bashrc
```

#### Step2. 指定バージョンのPythonインストール
```bash
# 1. 事前にビルドに必要なパッケージをインストール　※　初回のみ
sudo apt update ; sudo apt upgrade -y
sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev tk-dev libffi-dev liblzma-dev libgdbm-dev libdb-dev
# 2. venvでインストール可能なPythonバージョン一覧を確認
pyenv install --list
# 3. Python の指定バージョンをインストール(3.7の最新バージョンを使う場合）※anaconda等も利用可能
pyenv install 3.7.13
```

#### Step3. インストールしたpythonを利用する

```bash
# パターン#1: 現シェルで使用するPythonのバージョンを設定する場合
$ python3 -V
Python 3.8.10　 # <-- 起動直後のpython3のバージョン
$ pyenv shell 3.7.13
$ python3 -V
Python 3.7.13 　<-- 変更後のpython3のバージョン
# パターン#2: カレントディレクトリ以下で使用するPythonのバージョンを設定する場合
pyenv local  3.7.13
# パターン#3: 全てのシェルで使用するPythonのバージョンを設定する場合
pyenv global 3.7.13
```


## コマンド
- 参考資料1を参照


