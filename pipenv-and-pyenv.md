# pipenv

## 参考記事

- 公式：[Pipenv: 人間のためのPython開発ワークフロー](https://pipenv-ja.readthedocs.io/ja/translate-ja/)
- Qiita:[Pipenvを使ったPython開発まとめ](https://qiita.com/y-tsutsu/items/54c10e0b2c6b565c887a) : pyenv+pipenvの環境設定
- Qiita:[Ubuntu18.04にPython3.8 + Pipenv環境を構築](https://qiita.com/123h4wk/items/d5aece92d1ee47ce603c)


## pyenv & pipenv環境構築(Ubuntu)
[Ubuntu18.04にPython3.8 + Pipenv環境を構築](https://qiita.com/123h4wk/items/d5aece92d1ee47ce603c)を参照

1. pip3のインストール
```
# pip3のインストール
sudo apt install -y python3-pip
# pip3を最新版へ更新
python3 -m pip install -U pip
```

2. pyenvのインストール ※ 必要に応じて実施
```
# gitインストール
$ sudo apt install -y git

# pyenvをインストールし、pyenvのパスを環境変数に設定
$ git clone https://github.com/pyenv/pyenv.git ~/.pyenv
$ echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
$ echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
$ cat ~/.bashrc
$ source ~/.bashrc

# シェル起動時にpyenvが起動されるように設定。
$ echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bashrc
$ exec "$SHELL"

# コマンドを実行し、動作確認
$ pyenv --version

# インストール可能なpythonバージョンを確認し、インストール
$ pyenv install -l | grep 3.8
$ pyenv install 3.8.9
$ pyenv versions

# ローカル環境で利用するPythonバージョンを指定する。
$ mkdir ~/pipenv36
$ cd pipenv36/
$ pyenv local 3.8.9
$ pyenv  versions
```

3. pipenv環境構築
    ```
    $ python3 -m pip install pipenv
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


## pyenv主要コマンド

### 参考情報
- [システム Pythonとは別にPythonをインストール(pyenv を使用)](https://www.kkaneko.jp/tools/ubuntu/ubuntu_pyenv.html)
- [UbuntuにpyenvをインストールしてPythonの仮想環境を作成してみる](https://outputable.com/post/start-python/) 

```
# pyenvでインストール可能なPython3.x 環境一覧の表示
$ pyenv install -l | grep 3.8


# pyenvで指定バージョンのPythonをインストール
$ pyenv install 3.8.11

# pyenvでインストールしたPythonバージョン一覧の表示
$ pyenv versions
   * system (set by /home/azureuser/.pyenv/version)
     3.8.11

# pyenvで指定バージョンのPythonをアンインストール
$ pyenv uninstall 3.x.x

```
