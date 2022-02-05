## pipenv

- 公式：[Pipenv: 人間のためのPython開発ワークフロー](https://pipenv-ja.readthedocs.io/ja/translate-ja/)
- Qiita:[Pipenvを使ったPython開発まとめ](https://qiita.com/y-tsutsu/items/54c10e0b2c6b565c887a) : pyenv+pipenvの環境設定

## pipenvコマンド

- ゼロから学ぶPython [pipenv](https://rinatz.github.io/python-book/ch04-05-pipenv/)
- [最低限のpipenvの使い方](https://takake-blog.com/pipenv-how-to-use/)

```
# 仮想環境で利用するPythonバージョンを指定
# pyenvがインストール済の場合、Pythonインストールも併せて実行される模様
$ pipenv --python 3.8 

# 指定パッケージをインストール
$ pipenv install [pkg-name]

# Pipfile.lockから環境再現
$ pipenv sync

# Pipfileファイルから環境再現
$ pipenv install

# 仮想環境を有効/無効にする
$ pipenv shell
$ exit      # 仮想環境に入った状態で実施

# 仮想環境のパスが知りたい場合
$ pipenv --venv

```




