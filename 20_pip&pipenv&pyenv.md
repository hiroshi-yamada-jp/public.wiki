# pip&pipenvの環境構築
- 対象OS: Ubuntu20.4の例

```bash
# Step1. Python & PIP環境構築
# バージョン確認。3.8が標準インストールされているので、通常は更新不要
which python3
python3 -V

#　pip3をインストール
sudo apt update
sudo apt install -y python3-pip
whick pip3
pip3 -V

# pipenvを共通環境にインストール
sudo pip3 install pipenv
pipenv -h
which pipenv

# pipenv環境を構築
mkdir [xxxxx]
cd [xxxxx]

# 仮想環境の作成（3.8の環境を作成する場合）
pipenv --python 3.8

# pipenvで作られた仮想環境シェルを有効化
pipenv shell

# 必要ライブラリを仮想環境にインストール
pipenv install <package>
 or
pipenv install -r requirements.txt
```


$ python --version
```

# pip

## Reference:
- 公式(英）：[pip documentation ](https://pip.pypa.io/en/stable/reference/)
- [Pythonのpipコマンドの一覧と使い方](https://senablog.com/python-pip-command/)
- GAMMASOFT:[Pythonライブラリのインストール － pipの使い方](https://gammasoft.jp/python/python-library-install/)
- GAMMASOFT:[pip installでエラーになりインストールできない場合（Windows）](https://gammasoft.jp/support/pip-install-error/)

## Proxy環境の変数設定(Win環境)
```cmd
set HTTP_PROXY=http://proxy.xxx.com:8080
set HTTPS_PROXY=https://proxy.xxx.com:8080
```

## パッケージのインストール/アンインストール
```bash
1. パッケージのインストール
 pip install <パッケージ名==バージョン指定>
 # Proxyを使う場合
 pip install --proxy="http://proxy.com:8080"  pandas
 # バージョン指定の場合
 pip install pandas==0.16.2

2. パッケージの再インストール
 pip install -I [xxxxx]

3. パッケージの更新
 pip install -U [xxxxx]

4. パッケージのアンインストール
 pip uninstall -y [xxxxx]

5. パッケージのダウンロード
  pip download -d <download先> <パッケージ名>
  pip --proxy=<proxy.url> download -d <download先>　<パッケージ名>

1-2. パッケージをローカルディレクトリにインストール
 pip install <パッケージ名> -t <インストール先ディレクトリ>
 pip install pandas -t . # カレントディレクトリにインストール
 pip install pandas -t ./lib # ./libディレクトリにインストール
```

## requirements.txtでパッケージ一式をインストール/アンインストール
```
1. パッケージ一式をインストール
 pip install -r "requirements.txt"
 pip install -r -y "requirements.txt"      # インタラクティブモードをオフする。
 pip install -r "requirements.txt" --proxy="http://proxy.com:8080"

2. パッケージ一式をアンインストール
 pip uninstall -y -r "requirements.txt"      # インタラクティブモードをオフする。

3.　requirements.txtの作成
 pip freeze > requirements.txt
```

## パッケージの状態表示
```
1. インストールパッケージの一覧表示
 pip list
2. インストール済みパッケージの情報表示
 pip show [xxxx]
```

## パッケージの依存関係を確認
```
1.他パッケージから依存されていないパッケージのみ表示する。
  出力内容はアンインストールしても依存関係が崩れないので、複数パッケージがインストールされた環境で不要パッケージをみつけるのに便利。
  pip list --not-required

2.パッケージの依存関係情報等を表示する
  pip show <パッケージ名>
  pip show --verbose <パッケージ名>

3.パッケージの依存関係等をチェックする
  pip check
```

## オフライン環境のインストール

``` 
# 実行例: 以下の様に必要ファイル一式(xxx.whl)が一括ダウンロードされる。
$ pip download requests
Collecting requests
  Using cached requests-2.24.0-py2.py3-none-any.whl (61 kB)
  Saved d:\programdata\py_dl\requests-2.24.0-py2.py3-none-any.whl
　(中略）
Collecting urllib3!=1.25.0,!=1.25.1,<1.26,>=1.21.1
  Using cached urllib3-1.25.10-py2.py3-none-any.whl (127 kB)
  Saved d:\programdata\py_dl\urllib3-1.25.10-py2.py3-none-any.whl
$ pip install --no-deps requests-2.24.0-py2.py3-none-any.whl
$ pip install --no-deps urllib3-1.25.10-py2.py3-none-any.whl
```

### Linux環境のスクリプト例：事前にパッケージをダウンロードしておくこと

```bash
#!/bin/sh
# +--------------------------------------------------------------------+
# | DESCRIPTION: | Offline installer by pip command on linux/Unix
# +--------------+-----------------------------------------------------+ 

python3 -V
pip3 list

sleep 1s
echo "=== Install package for requests"
pip3 install --no-deps requests-2.24.0-py2.py3-none-any.whl
pip3 install --no-deps urllib3-1.25.10-py2.py3-none-any.whl
pip3 install --no-deps certifi-2020.6.20-py2.py3-none-any.whl
pip3 install --no-deps idna-2.10-py2.py3-none-any.whl
pip3 install --no-deps chardet-3.0.4-py2.py3-none-any.whl
sleep 1s
pip3 list
echo "=== Check results of pip check (No broken requirements found.)"
pip3 check
```

### Windows環境のバッチ・スクリプト例：事前にパッケージをダウンロードしておくこと

```
@ECHO OFF
REM +--------------------------------------------------------------------+
REM | DESCRIPTION: | Offline installer by pip command on windows x64(x86)
REM +--------------+-----------------------------------------------------+ 
 
cd /d %~dp0
pushd %~dp0

py -V
timeout /t 1 && echo "Start to install library by pip"
pip list

timeout /t 3 && echo "=== Install package for requests"
pip install --no-deps requests-2.24.0-py2.py3-none-any.whl
pip install --no-deps urllib3-1.25.10-py2.py3-none-any.whl
pip install --no-deps certifi-2020.6.20-py2.py3-none-any.whl
pip install --no-deps idna-2.10-py2.py3-none-any.whl
pip install --no-deps chardet-3.0.4-py2.py3-none-any.whl
timeout /t 1 && echo "Finish to install library"
pip list
echo "Check results of pip check (No broken requirements found.)"
pip check
```

# pipenv

- 公式：[Pipenv: 人間のためのPython開発ワークフロー](https://pipenv-ja.readthedocs.io/ja/translate-ja/)
- Qiita:[Pipenvを使ったPython開発まとめ](https://qiita.com/y-tsutsu/items/54c10e0b2c6b565c887a) : pyenv+pipenvの環境設定

## pipenv主要コマンド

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




