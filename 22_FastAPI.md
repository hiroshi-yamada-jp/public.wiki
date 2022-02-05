# FastAPI
- 公式：[FastAPI](https://fastapi.tiangolo.com/ja/)
- gitihub:[[fastapi]](https://github.com/tiangolo/fastapi)

## 関連コンポーネント
- 公式(英)：[pydantic](https://pydantic-docs.helpmanual.io/)
<br>FastAPIの主要コンポーネント。Pythonの型ヒントを利用して動的なデータ型検証/serializationなどに利用

- 公式(英)：[Starlette](https://www.starlette.io/)
<br>FastAPIの主要コンポーネント。ASGI Framework/toolkitの役目をもつ

- 公式(英)：[Uvicorn](https://www.uvicorn.org/)
<br>PythonのWeb Server Gateway Interface（WSGI）を実装するHTTPサーバー

- 用語の参考:[FastAPI、uvicorn + gunicorn で デーモン化したWebサーバーの起動、確認、停止方法](https://qiita.com/hachicomb/items/39c83252c10b05a421f1)

## Tips
###  fastAPIの一括インストール方法
`pip install fastapi[all]`

## 参考記事

### 総合的な使い方
- Zenn:[FastAPI入門](https://zenn.dev/sh0nk/books/537bb028709ab9)
<br>入門本のWeb版。CRUDサンプルを含め一通りの記載が詳しく書いてある。
  - Zenn:[FastAPI を使い始める](https://buildersbox.corp-sansan.com/entry/2021/02/10/110000)
- Qiita:[[FastAPI] Python製のASGI Web フレームワーク FastAPIに入門する](https://qiita.com/bee2/items/75d9c0d7ba20e7a4a0e9)
<br>一通りの使い方がかいてあり、参考になる

### CRUDサンプルコード
- Qiita:[FastAPIを使ってCRUD APIを作成する](https://qiita.com/t-iguchi/items/d01b24fed05db43fd0b8)
<br>動作結果：未定。　postgersqlを使ったサンプル。それなりに詳しそう

- Qiita:[FastAPI｜DB接続してCRUDするPython製APIサーバーを構築](https://qiita.com/mtitg/items/47770e9a562dd150631d)
<br>動作結果：OK。　SQLiteを使ったシンプルなTodo CRUDサンプル。入門編としてわかりやすい。

- [fastapi + SQLAlchemy で CRUDアプリケーションを作ってみる](https://www.tech-law-pyscho.info/2020/11/15/fastapi-sqlalchemy-%E3%81%A7-crud%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%92%E4%BD%9C%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%8B/)
<br>動作結果：未定。　postgersqlを使ったサンプル。以下にコードあり
  - [github](https://github.com/KenichiTanino/yoyo-migrations-sample)

- Zenn:[[Python]Fast APIでTodoリストをつくってみた](https://zenn.dev/naoya_kuma/articles/788e83666a4034)
<br>動作結果：未定。　それなりに詳しそう。Githubにコードあり
  - Gitコード:[バックエンド](https://github.com/momonoki1990/fastapi-todo-list-api)

- Qiita:[FastAPIでMongoDBを使用する](https://qiita.com/t-iguchi/items/d01b24fed05db43fd0b8)
<br>動作結果：未定。　MongoDBと使ったCRUDサンプル。楽そう


### 利用シーン別参考記事
- Qiita: [FastAPI 色々なレスポンスまとめ](https://qiita.com/aKuad/items/d213dc1f7075ab2dd69a)
<br> 動作結果：OK。　FastAPIで各種(Json/HTMLText等)のレスポンスを返す書き方の参考

- (英)：[How to Save Uploaded Files in FastAPI](https://levelup.gitconnected.com/how-to-save-uploaded-files-in-fastapi-90786851f1d3)
<br>　動作結果：OK。　Fileアップロードの実装の参考

- 
