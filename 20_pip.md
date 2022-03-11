## 参考文献
- 公式(英）：[pip documentation ](https://pip.pypa.io/en/stable/reference/)
- [Pythonのpipコマンドの一覧と使い方](https://senablog.com/python-pip-command/)
- GAMMASOFT:[Pythonライブラリのインストール － pipの使い方](https://gammasoft.jp/python/python-library-install/)
- GAMMASOFT:[pip installでエラーになりインストールできない場合（Windows）](https://gammasoft.jp/support/pip-install-error/)

## pipコマンド

### proxy環境の設定

```cmd
# Windows環境の場合
set HTTP_PROXY=http://xxxx:8080
set HTTPS_PROXY=http://xxxx:8080
 or
set HTTP_PROXY=http://user:pass@xxxx:8080
set HTTPS_PROXY=http://user:pass@xxxx:8080
```

```bash
# Linux環境の場合: 以下を.profileまたは.bashrcに追加する
PROXY="http://xxxx:8080"
export HTTP_PROXY=$PROXY
export HTTPS_PROXY=$PROXY
export http_proxy=$PROXY
export https_proxy=$PROXY
```

### pip install/uninstall: パッケージインストール
```bash
1. パッケージのインストール
 pip install <パッケージ名==バージョン指定>
 # Proxyを使う場合
 pip install --proxy="http://proxy.com:8080"  pandas
 # 上記でダメな場合は、以下を設定する
 set HTTP_PROXY=http://user:pass@proxy.com:8080
 set HTTPS_PROXY=http://user:pass@proxy.com:8080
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

### requirements.txt でパッケージ一式をインストール/アンインストール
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


### pip list / pip show: パッケージの状態表示
```
1. インストールパッケージの一覧表示
 pip list
2. インストール済みパッケージの情報表示
 pip show [xxxx]
```

### pip check: パッケージの依存関係を確認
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

### オフライン環境でのパッケージインストール

``` 
# Step1. パッケージの取得
# 　pip downloadでの実行例: 以下の様に必要ファイル一式(xxx.whl)が一括ダウンロードされる。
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
### Linux環境の一括インストールのスクリプト例：事前にパッケージをダウンロードしておくこと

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

