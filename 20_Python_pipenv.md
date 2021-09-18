# 参考記事

- 公式：[Pipenv: 人間のためのPython開発ワークフロー](https://pipenv-ja.readthedocs.io/ja/translate-ja/)
- Qiita:[Pipenvを使ったPython開発まとめ](https://qiita.com/y-tsutsu/items/54c10e0b2c6b565c887a) : pyenv+pipenvの環境設定


## 環境構築
対象OS: Ubuntu20.4


2. pip3のインストール
```
# pip3のインストール
sudo apt install -y python3-pip
# pip3を最新版へ更新
python3 -m pip install -U pip
```

3. pipenv環境構築
```
# 以下で共通環境にインストールする
$ sudo pip3 install pipenv
```

4. python実行環境を設定
```
$ mkdir [xxxxxx]
$ cd [xxxxxx]
# pipenv環境の設定
$ pipenv shell

# python環境の設定 ※ 指定のpythonバージョンがない場合、インストール
$ pipenv --python 3.8
```


## pipenv主要コマンド一覧
```
# 仮想環境で利用するPythonバージョンを指定する
$ pipenv --three            # python3系を利用するアバウトな指定

# 使用バージョンを厳密に指定する。
# pyenvがインストール済の場合、Pythonインストールも併せて実行可能
$ pipenv --python 3.7     # 

# 指定パッケージをインストールする
$ pipenv install [pkg-name]
# Pipfile.lockから環境再現
$ pipenv sync


# 仮想環境を有効/無効にする
$ pipenv shell
$ exit      # 仮想環境に入った状態で実施

```
- 仮想環境のパスが知りたい場合:	pipenv --venv
- Pipfileファイルから環境再現：　$ pipenv install

