# poetry
- 公式：[Doc](https://python-poetry.org/docs/)

- ゼロから学ぶPython [pipenv](https://rinatz.github.io/python-book/ch04-05-pipenv/)
：初心者向けで分かりやすい
- [最低限のpipenvの使い方](https://takake-blog.com/pipenv-how-to-use/)
- Qiita:[Pipenvを使ったPython開発まとめ](https://qiita.com/y-tsutsu/items/54c10e0b2c6b565c887a) 
: pyenv+pipenvの環境設定

## 仮想環境の構築

### Linux環境 (Ubuntu22.04)

#### Step1. インストール

```bash
# 以下のコマンドでインストール実行
$ curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python3
# インストール確認
$ poetry -V or poetry --version
Poetry version 1.1.14
# Bash の補完を有効にする
$ poetry completions bash | sudo tee /etc/bash_completion.d/poetry.bash-completion
```

#### Step2. 仮想環境構築

```bash
# パターン1. 仮想環境の新規作成
poetry new <project>
# パターン2. 既存環境にpoetry適用
cd <project>
poetry init
```

#### Step3. 仮想環境に入り必要パッケージのインストール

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
# ヘルプコマンド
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

hyamada@nict-dev:~/python10$
```