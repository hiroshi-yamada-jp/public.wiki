## 参考文献
- 公式：[FastAPI](https://fastapi.tiangolo.com/ja/)
- gitihub:[[fastapi]](https://github.com/tiangolo/fastapi)

- 用語の参考:[FastAPI、uvicorn + gunicorn で デーモン化したWebサーバーの起動、確認、停止方法](https://qiita.com/hachicomb/items/39c83252c10b05a421f1)

## pydantic
- 公式(英)：[pydantic](https://pydantic-docs.helpmanual.io/)
  | [Models](https://pydantic-docs.helpmanual.io/usage/models/)
  | [Field Types](https://pydantic-docs.helpmanual.io/usage/types/) 
<br>FastAPIの主要コンポーネント。Pythonの型ヒントを利用して動的なデータ型検証/serializationなどに利用

<参考: Pydantic v2対応情報>
- Zenn:[Pydanticを調べて使ってみる](https://zenn.dev/ikepon/scraps/e0514bfde4386d) @Pydantic v2.11対応
- Qiita:[Pydantic入門: 型制約付きフィールドからFastAPI連携まで](https://qiita.com/Tadataka_Takahashi/items/1a66ebd3e98702b6ae82) @2025/1/12
-

<参考:旧>
- [FastAPIを使っていなくても、Pydanticは便利です](https://attsun1031.github.io/blog/pydantic-intro)
- Qiita:[pydanticを使って実行時にも型情報が適用されるPythonコードを書く](https://qiita.com/koralle/items/93b094ddb6d3af917702)

## Starlette
- 公式(英)：[Starlette](https://www.starlette.io/)
: FastAPIの主要コンポーネント。ASGI Framework/toolkitの役割をもつ

## Uvicorn
- 公式(英)：[Uvicorn](https://www.uvicorn.org/)
: PythonのAsynchronous Server Gateway Interface(ASGI) を実装するwebサーバー

## FastAPIポイント
- OpenAPI (Swagger UI) により、ドキュメント性が非常に高い ※ API設計文書は、ソースにDocstringをきっちり書けばほぼ不要
- OpenAPI (Swagger UI)が、そのままテストクライアントとなり、動作検証が容易
- pydantic によりAPIパラメータの厳密な型検証が可能。　このため、パラメータチェックの実装が必要最低限で済む
- 既存APIサーバ(FastAPI / Flask)もある条件を満たしていれば、比較的容易にAPI機能統合が可能
- 非同期型のAPI実装も比較的容易（但し、async/awaitの利用は安易に行わないこと)
- Webサイト構築のプラグインはFlaskエコシステムのほうが豊富

## 参考記事

- Zenn:[FastAPI入門](https://zenn.dev/sh0nk/books/537bb028709ab9): 入門本のWeb版。CRUDサンプルを含め一通りの記載が書いてある。
  - Zenn:[FastAPI を使い始める](https://buildersbox.corp-sansan.com/entry/2021/02/10/110000)
  - Zenn:[早引き FastAPI](https://zenn.dev/chanyou0311/articles/fast-api-intro): よく使うパターンがわかりやすく、参考になる

- Qiita:[[FastAPI] Python製のASGI Web フレームワーク FastAPIに入門する](https://qiita.com/bee2/items/75d9c0d7ba20e7a4a0e9)
 : 一通りの使い方がかいてあり、参考になる

- Qiita:[FastAPIでMongoDBを使用する](https://qiita.com/t-iguchi/items/d01b24fed05db43fd0b8)
<br>MongoDBと使ったCRUDサンプル。楽そう

- Qiita: [FastAPI 色々なレスポンスまとめ](https://qiita.com/aKuad/items/d213dc1f7075ab2dd69a)
<br> 動作結果：OK。　FastAPIで各種(Json/HTMLText等)のレスポンスを返す書き方の参考


## Tips

### Q. インストール方法
**Ans.** 下記参照
```console
1. 現在の公式サイト記載
pip install fastapi
pip install "uvicorn[standard]"

2. 関連パッケージ一式の一括インストール(昔は公式ガイドに記載されていたが、現在は削除)
pip install "fastapi[all]"
```

### Q. Fileアップロードの実装方法
**Ans.** 下記参照
- (英)：[How to Save Uploaded Files in FastAPI](https://levelup.gitconnected.com/how-to-save-uploaded-files-in-fastapi-90786851f1d3)

### Q. FastAPI + SQLAlchemy 2.0 Styleを使った実装方法は？
**Ans.** 下記参照。FastAPI公式文書の更新を待つのがよさそう
- FastAPI公式:[Async SQL (Relational) Databases](https://fastapi.tiangolo.com/advanced/async-sql-databases/)
- FastAPI公式:[sql-databases](https://fastapi.tiangolo.com/ja/tutorial/sql-databases/)
- 一般:[FastAPIとSQLAlchemy2.0ならもう型ヒントを諦めなくていい](https://sogo.dev/posts/2023/02/fastapi-orm-sqlalchemy)

### Q. FastAPI + Pydantic2.xの実装例は？
**Ans.** 下記参照。FastAPI公式文書の更新を待つのがよさそう
- Zenn:[FastAPIがPydantic v2対応したので、V2移行のポイントを紹介する](https://zenn.dev/tk_resilie/articles/fastapi0100_pydanticv2)

### Q. FastAPI + SQLAlchemyで構築したサーバで一定時間放置後にアクセスすると、MySQLのDBエラーが発生する現象への対処方法
**Ans.** DB接続設定に`pre_ping=True`パラメータを設定する。詳細は下記文献を参照。　
- [SQLAlchemyで'MySQL server has gone away'が発生した時の対処法2つ](https://sogo.dev/posts/2023/01/sqlalchemy-dealing-with-disconnects)

### Q. FastAPIで非同期処理を本当に使うべきか?
**Ans.** 下記参照。
- FastAPI公式:[並行処理と async / await](https://fastapi.tiangolo.com/ja/async/)
- Zenn: [FastAPIの非同期処理と並行処理の使い分け](https://zenn.dev/headwaters/articles/c992bba6d245c8)
- Qiita:[FastAPIで非同期処理を理解する -FastAPIで安直にasyncしてはいけない-](https://qiita.com/ikora128/items/35b02714eee7d44f44d6)
- [FastAPIでのasync defとdefの使い分け](https://speakerdeck.com/takashi1029/fastapidenoasync-deftodefnoshi-ifen-ke)

### Q. FastAPIのレスポンスモデルの応用的な使い方
**Ans.** 下記公式文書参照
- FastAPI公式:[モデル - より詳しく](https://fastapi.tiangolo.com/ja/tutorial/extra-models/)