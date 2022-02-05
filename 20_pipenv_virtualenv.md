## pipenv公式
- 公式：[Pipenv: 人間のためのPython開発ワークフロー](https://pipenv-ja.readthedocs.io/ja/translate-ja/)

## 参考文献
- Qiita:[Pipenvを使ったPython開発まとめ](https://qiita.com/y-tsutsu/items/54c10e0b2c6b565c887a) : pyenv+pipenvの環境設定
- ゼロから学ぶPython [pipenv](https://rinatz.github.io/python-book/ch04-05-pipenv/)
- [最低限のpipenvの使い方](https://takake-blog.com/pipenv-how-to-use/)

## pipenv コマンド

### 新規のプロジェクトの初期化方法
```
# 仮想環境で利用するPythonバージョンを指定
# pyenvがインストール済の場合、Pythonインストールも併せて実行される
$ pipenv --python 3.8 # Python3.8で初期化する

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

# virtualenv(venv)
- [Python の実行環境を切り替えて使用する (venv) Python3.3以降](https://maku77.github.io/python/env/venv.html)
- [Python入門】virtualenvで仮想環境を作ろう](https://www.sejuku.net/blog/68398)

## venv コマンド
```
# 1. 仮想環境の作成
$ mkdir ~/myapp
$ cd ~/myapp
$ python3 -m venv [.venv]     # [.venv]が仮想環境名
$ ls -al [.venv]  # 環境作成を確認

# 2. 仮想環境の有効化
$ source [.venv]/bin/activate
この状態でpipコマンドでパッケージをインストールすると他に影響を与えない

# 3. 仮想環境の終了
$ deactivate　　　# 仮想環境に入った状態で行う

# 4. 仮想環境の削除
$ rm -rf [.venv]
```

