## 用語解説
- 参考文献:[[サクッとWSGI・ASGIに触れてみる](https://okiyasi.hatenablog.com/entry/2020/08/10/211804)](https://okiyasi.hatenablog.com/entry/2020/08/10/211804)

- WSGI(Web Server Gateway Interface)
Pythonにおける、WebサーバとWebアプリケーション/Webアプリケーションフレームワークを接続するための標準インタフェース定義

- ASGI(Asynchronous Server Gateway Interface):
Pythonにおける、非同期対応のWebサーバとWebアプリケーション/Webアプリケーションフレームワークを接続するための標準インタフェース定義。ASGIはWSGIインタフェース定義の後継仕様。

### WSGI実装サーバー
- [[gunicorn]](https://gunicorn.org/)

### ASGI実装サーバー
- [[uvicorn]](https://www.uvicorn.org/)