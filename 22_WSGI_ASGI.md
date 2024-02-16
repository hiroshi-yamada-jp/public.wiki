## 用語解説
- WSGI(Web Server Gateway Interface):
Pythonにおける、WebサーバとWebアプリケーションまたはWebアプリケーションフレームワークを接続するための標準インタフェース定義

詳細は[Wikipedia参照](https://ja.wikipedia.org/wiki/Web_Server_Gateway_Interface)

- ASGI(Asynchronous Server Gateway Interface):
Pythonにおける、非同期対応のWebサーバとWebアプリケーションまたはWebアプリケーションフレームワークを接続するための標準インタフェース定義。ASGIはWSGIインタフェース定義の後継仕様。

詳細はWikipedia参照:[ASGI](https://ja.wikipedia.org/wiki/Web_Server_Gateway_Interface)

### WSGI実装サーバー
- [[gunicorn]](https://gunicorn.org/)

### ASGI実装サーバー
- [[uvicorn]](https://www.uvicorn.org/)