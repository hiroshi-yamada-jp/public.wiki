# Python Tips各種

## Web Server(http.server)

### 参考記事
- [Python の http.server を使って簡単にWebサーバーを立てる](http://blog.serverworks.co.jp/tech/2020/02/11/python-http-server/)

### Python 組み込みwebサーバの起動方法

1. Web Serverを起動
```
python -m http.server 8080 (port番号は空いていれば任意)
 or 
py -m http.server 8080
```

2. Browserでlocalhost:8080にアクセスする
```
python -m json.tool --help
 or 
echo '{"key": "value"}' | python -m json.tool
```

