## 参考文献
- 公式(英）：[pip documentation ](https://pip.pypa.io/en/stable/reference/)
- [Pythonのpipコマンドの一覧と使い方](https://senablog.com/python-pip-command/)
- GAMMASOFT:[Pythonライブラリのインストール － pipの使い方](https://gammasoft.jp/python/python-library-install/)
- GAMMASOFT:[pip installでエラーになりインストールできない場合（Windows）](https://gammasoft.jp/support/pip-install-error/)

## pipコマンド

### proxy設定

1. Windows環境
```cmd
set HTTP_PROXY=http://xxxx:8080
set HTTPS_PROXY=http://xxxx:8080
 or
set HTTP_PROXY=http://user:pass@xxxx:8080
set HTTPS_PROXY=http://user:pass@xxxx:8080
```

2. Linux環境
```bash
# 以下を.profile(または.bashrc)に追加する
PROXY="http://xxxx:8080"
or
PROXY="http://user:pass@xxxx:8080"

export HTTP_PROXY=$PROXY
export HTTPS_PROXY=$PROXY
export http_proxy=$PROXY
export https_proxy=$PROXY
```

### pip install/uninstall/download package-name
```bash
0. 基本形式
 python -m pip <command> xxxxx   # pythonコマンド経由でのpip実行 ※　pipコマンドパスが使えない場合、これを使う
 pip install <command> xxxxx
1. パッケージのインストール・更新・再インストール
 pip install requests           # 最新版インストール
 pip install -U pip,setuptools  # 最新版の更新インストール(存在しない場合は最新版の新規インストール)
 pip install -I requests # 現在のインストールを無視して再インストール
1-2. パッケージのバージョンを指定して更新インストール
 pip install -U requests==2.28.2　# 指定バージョンのインストール
 pip install -U  "sqlalchemy<2" # version2未満の最新版をインストール
 pip install -U  "sqlalchemy>=1.4" # version1.4以上の最新版をインストール
 pip install -U  "sqlalchemy>=1.4, <2.0" # version1.4以上の2.0未満の最新版をインストール
 pip install requests== # 指定パッケージに対してインストール可能なバージョン一覧の表示
2. パッケージのアンインストール
 pip uninstall requests　　　# パッケージのアンインストール
3. パッケージのダウンロード
 pip download -d <download先> <パッケージ名>
9. パッケージをローカルの指定ディレクトリにインストール
 pip install <パッケージ名> -t <インストール先ディレクトリ>
 pip install requests -t . # カレントディレクトリにインストール
 pip install requests -t ./lib # ./libディレクトリにインストール
```

### pip install -r requirements.txt: パッケージ一式をインストール/アンインストール
```
pip install -r requirements.txt # パッケージ一式をインストール
pip uninstall --yes -r requirements.txt # パッケージ一式をアンインストール(全てyesで応答)
pip freeze > requirements.txt  # requirements.txtの作成
```

### pip list/pip show: パッケージ一覧/指定パッケージの表示
```
pip list　           # 一覧表示
pip list --verbose OR -v    # 一覧表示
pip list --help OR -h　　   # ヘルプ表示
pip list --uptodate OR -u　 # 最新バージョンのパッケージ一覧表示
pip list --outdated OR -o   # 最新版でないパッケージ一覧表示　※　依存関係があるので、むやみに最新版にしないこと
pip list --not-required             # 他パッケージと依存関係のないパッケージのみ表示
※　補足：上記コマンドで出力されたパッケージはアンインストールしても依存関係が崩れないので、不要パッケージをみつけるのに便利。
```

```
pip show requests [--verbose] # パッケージ情報の表示
pip show  -h  # ヘルプ表示
```

### その他pipコマンド
```
pip check  # パッケージの依存関係の確認
```

## オフライン環境におけるパッケージインストール方法

``` 
# Step1. パッケージの取得
# pip download実行例: 以下の様に必要ファイル一式(xxx.whl)が一括ダウンロードされる。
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

### Linux環境の一括インストールスクリプト例：事前にパッケージをダウンロードしておくこと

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

