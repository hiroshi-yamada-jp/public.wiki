- 公式：[Doc](https://docs.python.org/ja/3/library/venv.html)


## 初期設定

### Linux環境(Ubuntu 22.04実施例)
Step1. poetryインストール

```bash
$ curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python -
$ poetry -V or poetry --version
# poetryコマンドのBash補完を有効にする
$ poetry completions bash | sudo tee /etc/bash_completion.d/poetry.bash-completion
```

Step2. 仮想環境構築
```bash
# パターン1. 仮想環境の新規作成
poetry new <project>
# パターン2. 既存環境にpoetry適用
cd <project>
poetry init
```

Step3. 仮想環境に入り必要パッケージのインストール
```bash
cd <project>
poetry shell # 仮想環境に入る
# パターン1. Pythonパッケージの個別インストール
$ poetry add fastapi[all] # fastapi一式の新規追加
$ poetry add flask # flaskの新規追加
$ poetry update pip # pipの更新
```



## コマンド

```bash
$ poetry --help

```


### Step4. 仮想環境の作成と初期設定
```bash
# 仮想環境を作成
## Case1. システムデフォルトのpython3(例3.8)で仮想環境を作る場合
python3 -m venv py38_env
## Case2. 追加インストールしたpython(例:3.9)で仮想環境を作る場合
python3.9 -m venv py39_env

# 仮想環境に入る: 以下のどちらを実施
source ./py38_env/bin/activate
source ./py39_env/bin/activate
# 仮想環境のpythonバージョンを確認
python -V
pip list
# 初期パッケージを更新
pip install -U pip setuptools
# 必要パッケージをインストール
pip install fastapi[all]
pip install -r requirements.txt
# 全パッケージのインストール完了後にfreeze
pip freeze > requirements.txt
# 仮想環境から抜け出す
deactivate
```