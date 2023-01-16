# FastAPI
- 公式：[FastAPI](https://fastapi.tiangolo.com/ja/)
- gitihub:[[fastapi]](https://github.com/tiangolo/fastapi)

- 用語の参考:[FastAPI、uvicorn + gunicorn で デーモン化したWebサーバーの起動、確認、停止方法](https://qiita.com/hachicomb/items/39c83252c10b05a421f1)

## pydantic
- 公式(英)：[pydantic](https://pydantic-docs.helpmanual.io/)
  | [Models](https://pydantic-docs.helpmanual.io/usage/models/)
  | [Field Types](https://pydantic-docs.helpmanual.io/usage/types/) 
<br>FastAPIの主要コンポーネント。Pythonの型ヒントを利用して動的なデータ型検証/serializationなどに利用

<参考>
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
- 既存APIサーバ(FastAPI / Flask)もある条件を満たせしていれば、比較的容易にAPI機能統合が可能
- 非同期型のAPI実装も比較的容易。
- 認証系のプラグインはFlaskエコシステムのほうが豊富

## 参考記事

### 総合的な使い方
- Zenn:[FastAPI入門](https://zenn.dev/sh0nk/books/537bb028709ab9): 入門本のWeb版。CRUDサンプルを含め一通りの記載が書いてある。
  - Zenn:[FastAPI を使い始める](https://buildersbox.corp-sansan.com/entry/2021/02/10/110000)
  - Zenn:[早引き FastAPI](https://zenn.dev/chanyou0311/articles/fast-api-intro): よく使うパターンがわかりやすく、参考になる

- Qiita:[[FastAPI] Python製のASGI Web フレームワーク FastAPIに入門する](https://qiita.com/bee2/items/75d9c0d7ba20e7a4a0e9)
 : 一通りの使い方がかいてあり、参考になる

### CRUDサンプルコード

- Qiita:[FastAPI｜DB接続してCRUDするPython製APIサーバーを構築](https://qiita.com/mtitg/items/47770e9a562dd150631d)
<br>動作結果：OK。　SQLiteを使ったシンプルなTodo CRUDサンプル。入門編としてわかりやすい。

- Qiita:[FastAPIでMongoDBを使用する](https://qiita.com/t-iguchi/items/d01b24fed05db43fd0b8)
<br>動作結果：未定。　MongoDBと使ったCRUDサンプル。楽そう

### その他サンプルコード
- Qiita: [FastAPI 色々なレスポンスまとめ](https://qiita.com/aKuad/items/d213dc1f7075ab2dd69a)
<br> 動作結果：OK。　FastAPIで各種(Json/HTMLText等)のレスポンスを返す書き方の参考

- (英)：[How to Save Uploaded Files in FastAPI](https://levelup.gitconnected.com/how-to-save-uploaded-files-in-fastapi-90786851f1d3)
<br>　動作結果：OK。　Fileアップロードの実装の参考

## Tips
### fastAPIのインストール方法
1. 一括インストール: `pip install fastapi[all]`　
2. 公式サイトの記載: `pip install fastapi` ; `pip install "uvicorn[standard]"`

