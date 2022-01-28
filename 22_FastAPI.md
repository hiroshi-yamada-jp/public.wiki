# FastAPI
- 公式：[FastAPI](https://fastapi.tiangolo.com/ja/)
- gitihub:[[fastapi]](https://github.com/tiangolo/fastapi)

## 関連コンポーネント
- 公式：[pydantic](https://pydantic-docs.helpmanual.io/)
 : 英文。FastAPIの主要コンポーネント。Pythonの型ヒントを利用して動的なデータ型検証/serializationなどに利用

- 公式：[Starlette](https://www.starlette.io/)
 : 英文。FastAPIの主要コンポーネント。ASGI Framework/toolkitの役目をもつ

- 公式：[Uvicorn](https://www.uvicorn.org/)
 : 英文。PythonのWeb Server Gateway Interface（WSGI）を実装するHTTPサーバー
  - 用語の参考:[FastAPI、uvicorn + gunicorn で デーモン化したWebサーバーの起動、確認、停止方法](https://qiita.com/hachicomb/items/39c83252c10b05a421f1)

## 参考記事

### 総合的な使い方
- Zenn:[FastAPI入門](https://zenn.dev/sh0nk/books/537bb028709ab9)
 : 入門本のWeb版。CRUDサンプルを含め一通りの記載が詳しく書いてある。
  - Zenn:[FastAPI を使い始める](https://buildersbox.corp-sansan.com/entry/2021/02/10/110000)
- Qiita:[[FastAPI] Python製のASGI Web フレームワーク FastAPIに入門する](https://qiita.com/bee2/items/75d9c0d7ba20e7a4a0e9)
 : 一通りの使い方がかいてあり、参考になる

#### CRUDサンプルコード
- Qiita:[FastAPI｜DB接続してCRUDするPython製APIサーバーを構築](https://qiita.com/mtitg/items/47770e9a562dd150631d)
: 動作確認結果：未定。　シンプルなVRUDサンプル。　

- Qiita:[FastAPIを使ってCRUD APIを作成する](https://qiita.com/t-iguchi/items/d01b24fed05db43fd0b8)
: 動作確認結果：未定。　それなりに詳しそう

- Zenn:[[Python]Fast APIでTodoリストをつくってみた](https://zenn.dev/naoya_kuma/articles/788e83666a4034)
  - Git:[バックエンド](https://github.com/momonoki1990/fastapi-todo-list-api)

- [FastAPIチュートリアル: toDoアプリを作ってみる](https://rightcode.co.jp/blog/information-technology/fastapi-tutorial-todo-apps-environment)
: Jinja2のテンプレートエンジンを使った実装を記載

#### 応用編
- Qiita: [FastAPI 色々なレスポンスまとめ](https://qiita.com/aKuad/items/d213dc1f7075ab2dd69a)
 : FastAPIで各種(Json/HTMLText等)のレスポンスを返す時に参考なる文書

- [How to Save Uploaded Files in FastAPI](https://levelup.gitconnected.com/how-to-save-uploaded-files-in-fastapi-90786851f1d3)
: Fileアップロードのサンプル部分が参考になる


