# venv
- 公式：[Doc](https://docs.python.org/ja/3/library/venv.html)

## 参考情報
- [Pythonとvenvで仮想環境の構築から環境の複製・配布の流れ](https://tatsuya-note.com/python-venv-build-and-share/)

## 使い方

### 仮想環境の作成:python3 -m venv [venv_name]
```bash
# 仮想環境を作成
## Case1. システムデフォルトのpython3(例3.8)で仮想環境を作る場合
python3 -m venv py38_env
## Case2. 追加インストールしたpython(例:3.9)で仮想環境を作る場合
python3.9 -m venv py39_env
```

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

### 仮想環境の作成と初期設定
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

## コマンド

```bash
$ python -m venv --help
usage: venv [-h] [--system-site-packages] [--symlinks | --copies] [--clear] [--upgrade] [--without-pip] [--prompt PROMPT]
            [--upgrade-deps]
            ENV_DIR [ENV_DIR ...]

Creates virtual Python environments in one or more target directories.

positional arguments:
  ENV_DIR               A directory to create the environment in.

options:
  -h, --help            show this help message and exit
  --system-site-packages
                        Give the virtual environment access to the system site-packages dir.
  --symlinks            Try to use symlinks rather than copies, when symlinks are not the default for the platform.
  --copies              Try to use copies rather than symlinks, even when symlinks are the default for the platform.
  --clear               Delete the contents of the environment directory if it already exists, before environment creation.
  --upgrade             Upgrade the environment directory to use this version of Python, assuming Python has been upgraded in-
                        place.
  --without-pip         Skips installing or upgrading pip in the virtual environment (pip is bootstrapped by default)
  --prompt PROMPT       Provides an alternative prompt prefix for this environment.
  --upgrade-deps        Upgrade core dependencies: pip setuptools to the latest version in PyPI

Once an environment has been created, you may wish to activate it, e.g. by sourcing an activate script in its bin directory.
```


