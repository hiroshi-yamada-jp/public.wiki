## 用語解説
- WSGI(Web Server Gateway Interface):
Pythonにおいて、WebサーバとWebアプリケーションあるいはWebアプリケーションフレームワークを接続するための、標準化されたインタフェース定義
詳細は[Wikipedia参照](https://ja.wikipedia.org/wiki/Web_Server_Gateway_Interface)

- ASGI(Web Server Gateway Interface):
PythonのAsynchronous Server Gateway Interface(ASGI) を実装するwebサーバー。ASGIはWSGIインタフェース定義の後継仕様
詳細はWikipedia参照:[ASGI](https://ja.wikipedia.org/wiki/Web_Server_Gateway_Interface)

### WSGI実装サーバー
- [[gunicorn]](https://gunicorn.org/)

### ASGI実装サーバー
- [[uvicorn]](https://www.uvicorn.org/)