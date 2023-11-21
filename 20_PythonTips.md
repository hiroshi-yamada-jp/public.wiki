## 共通/Windows

### Web Server(http.server)の簡単な起動
- [Python の http.server を使って簡単にWebサーバーを立てる](http://blog.serverworks.co.jp/tech/2020/02/11/python-http-server/)

1. Web Serverを起動
```
python -m http.server 8080 (port番号は空いていれば任意)
 or 
py -m http.server 8080
```

2. Browserでlocalhost:8080にアクセスする
```
echo '{"key": "value"}' | python -m json.tool
```
### ユーザ定義モジュールのパッケージ化
- TBD

### pythonを使ってcurlコマンドを整形する
```
curl localhost:8000/api/run | python -m json.tool
 or 
echo '{"key": "value"}' | python -m json.tool
```

### PythonでWindows実行ファイルを作成する方法 
- [[pythonスクリプトをexeに変換する（つまづきポイントまとめ）]](https://qiita.com/pocket_kyoto/items/80a1ac0e46819d90737f)

1. Pyinstallerパッケージをインストール
2. exeファイルへ変換する
```
 pyinstaller file-name.py  --onefile
 --onefile: exeを一つのファイルにまとめるオプション
```
