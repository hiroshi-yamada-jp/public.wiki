# poetry
- 公式：[Doc](https://python-poetry.org/docs/)
- 公式:日本語訳:[documentation](https://cocoatomo.github.io/poetry-ja/)
| [基本的な使い方](https://cocoatomo.github.io/poetry-ja/basic-usage/)
| [コマンド](https://cocoatomo.github.io/poetry-ja/cli/)

## 参考文献
- LIFE WITH PYTHON:[ライブラリ: Poetry](https://www.lifewithpython.com/2018/12/poetry.html)
: 初心者にもわかりやすい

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

### Windows環境(Pycharm併用)
Step1. poetryインストール:[Poetry 環境を構成する](https://pleiades.io/help/pycharm/poetry.html)

```bash
# powershellを起動し、以下を実行
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
$ poetry -V or poetry --version
# パスの設定
$Env:Path += ";C:\Users\xxxxx\AppData\Roaming\Python\Scripts"; setx PATH "$Env:Path"
```

Step2. 仮想環境構築
pycharmで実施可能

Step3. 仮想環境に入り必要パッケージのインストール
```bash
# Pythonパッケージの個別インストール
$ poetry add flask # flaskの新規追加
$ poetry add fastapi[standard]@latest # fastapi最新版の新規追加または最新版への更新
# 下記コマンドでupdateできるのはpyproject.tomlに記載されているバージョン指定の範囲内までとなるので、最新版に更新する場合は、上記を使う
$ poetry update flask # flask更新(pyproject.tomlに記載されているバージョン指定の範囲内)
$ poetry remove flask # flaskパッケージの削除
$ poetry show # installパッケージの情報一覧
```


## コマンド

```bash
$ poetry --help
Poetry version 1.1.14

USAGE
  poetry [-h] [-q] [-v [<...>]] [-V] [--ansi] [--no-ansi] [-n] <command> [<arg1>] ... [<argN>]

ARGUMENTS
  <command>              The command to execute
  <arg>                  The arguments of the command

GLOBAL OPTIONS
  -h (--help)            Display this help message
  -q (--quiet)           Do not output any message
  -v (--verbose)         Increase the verbosity of messages: "-v" for normal output, "-vv" for more verbose output and "-vvv"
                         for debug
  -V (--version)         Display this application version
  --ansi                 Force ANSI output
  --no-ansi              Disable ANSI output
  -n (--no-interaction)  Do not ask any interactive question

AVAILABLE COMMANDS
  about                  Shows information about Poetry.
  add                    Adds a new dependency to pyproject.toml.
  build                  Builds a package, as a tarball and a wheel by default.
  cache                  Interact with Poetry's cache
  check                  Checks the validity of the pyproject.toml file.
  config                 Manages configuration settings.
  debug                  Debug various elements of Poetry.
  env                    Interact with Poetry's project environments.
  export                 Exports the lock file to alternative formats.
  help                   Display the manual of a command
  init                   Creates a basic pyproject.toml file in the current directory.
  install                Installs the project dependencies.
  lock                   Locks the project dependencies.
  new                    Creates a new Python project at <path>.
  publish                Publishes a package to a remote repository.
  remove                 Removes a package from the project dependencies.
  run                    Runs a command in the appropriate environment.
  search                 Searches for packages on remote repositories.
  self                   Interact with Poetry directly.
  shell                  Spawns a shell within the virtual environment.
  show                   Shows information about packages.
  update                 Update the dependencies as according to the pyproject.toml file.
  version                Shows the version of the project or bumps it when a valid bump rule is provided.

```