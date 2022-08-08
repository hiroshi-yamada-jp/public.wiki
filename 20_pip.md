## 参考文献
- 公式(英）：[pip documentation ](https://pip.pypa.io/en/stable/reference/)
- [Pythonのpipコマンドの一覧と使い方](https://senablog.com/python-pip-command/)
- GAMMASOFT:[Pythonライブラリのインストール － pipの使い方](https://gammasoft.jp/python/python-library-install/)
- GAMMASOFT:[pip installでエラーになりインストールできない場合（Windows）](https://gammasoft.jp/support/pip-install-error/)

## pipコマンド

### proxy設定:Windows環境

```cmd
set HTTP_PROXY=http://xxxx:8080
set HTTPS_PROXY=http://xxxx:8080
 or
set HTTP_PROXY=http://user:pass@xxxx:8080
set HTTPS_PROXY=http://user:pass@xxxx:8080
```

### proxy設定:Linux環境
```bash
# 以下を.profileまたは.bashrcに追加する
PROXY="http://xxxx:8080"
or
PROXY="http://user:pass@xxxx:8080"

export HTTP_PROXY=$PROXY
export HTTPS_PROXY=$PROXY
export http_proxy=$PROXY
export https_proxy=$PROXY
```

### pip install/uninstall/download
```bash
1. パッケージのインストール・更新・再インストール
 pip install requests　# パッケージのインストール
 pip install pandas==0.16.2　# バージョンを指定してインストール
 pip install -I requests # パッケージの再インストール
 pip install -U pip,setuptool  # パッケージの更新
 pip install -r requirements.txt # パッケージ一式をインストール
1-9. パッケージをローカルディレクトリにインストール
 pip install <パッケージ名> -t <インストール先ディレクトリ>
 pip install pandas -t . # カレントディレクトリにインストール
 pip install pandas -t ./lib # ./libディレクトリにインストール
2. パッケージのアンインストール
 pip uninstall -y pandas　　　# パッケージのアンインストール
 pip uninstall -r requirements.txt　# パッケージ一式をアンインストール
3. パッケージのダウンロード
  pip download -d <download先> <パッケージ名>
  pip --proxy=<proxy.url> download -d <download先>　<パッケージ名>
```

### pip install -r requirements.txt: パッケージ一式をインストール/アンインストール
```
pip install -r requirements.txt # パッケージ一式をインストール
pip uninstall -r requirements.txt # パッケージ一式をアンインストール
pip freeze > requirements.txt  # requirements.txtの作成
```

### pip list / pip show/pip check: パッケージの状態表示・依存関係の確認
```
1. パッケージ一覧の表示: pip list
  pip list　# 一覧表示
  pip list --not-required　　# 他パッケージと依存関係のないパッケージのみ表示
  ※　補足：上記出力内容はアンインストールしても依存関係が崩れないので、不要パッケージをみつけるのに便利。
2.  指定パッケージの表示：pip show
  pip show requests [--verbose] # パッケージ情報の表示
3 . パッケージの依存関係をチェック：pip check
  pip check  # パッケージの依存関係をチェックする
```

### pip list: パッケージ一覧の表示
```
pip list　# 一覧表示
pip list --not-required　　# 他パッケージと依存関係のないパッケージのみ表示
※　補足：上記出力内容はアンインストールしても依存関係が崩れないので、不要パッケージをみつけるのに便利。
```

### pip sho: 指定パッケージの表示
```
pip show requests [--verbose] # パッケージ情報の表示
```

### pip check: パッケージの依存関係をチェック
```
pip check  # パッケージの依存関係をチェックする
```

## 補足：オフライン環境におけるパッケージインストール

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

