## 実装時に利用すべきライブラリ

### ロギング　結論:loguru利用が優先
- loguru:[公式](https://loguru.readthedocs.io/en/stable/api/logger.html) 

- loguruポイント
-- 簡単かつ使いやすく、ログのファイル保存やカラー表示も装備
-- FastApiやFlaskでの使い方も簡単

### DB ORM Crud　結論：sqlalchemy優先で次点がpeewee。
以下の記事を参考に使い分ける
- [Python の ORM](https://www.delftstack.com/ja/howto/python/python-orm/): 各ORM情報を掲載

- sqlalchemy: 現時点では情報量が多く便利。Flask利用時はFlask-sqlalchemyで扱いやすくなっている。
- peewee: sqlalchemyよりシンプルで扱いやすい。自動で作成日・更新日のデータ作成がないため、これも選定ポイントとなる。

### APIサーバ　結論：FastAPIが第一優先
以下の用途で使い分ける
- FastAPI: APIサーバ機能中心の場合は、これを使う
- Flask(+flask-restx+flask-wtf+flask-login等を併用): HTML表示をや要する場合や高度なWeb認証が必要な場合、利用
- Django: Full Stackの機能サポート。本格的なプロダクトでの利用は未実施のため選定基準はペンディング

- FastAPIポイント
-- OpenAPI(Swagger UI) により、ドキュメント性が非常に高い（※　API設計ドキュメントは、ソースにDocstringをちゃんと書けばほぼ不要）
-- OpenAPI(Swagger UI)がテストクライアントとなり、動作検証が容易
-- pydanticによりAPIパラメータの厳密な型検証が可能

### Excel操作　結論：決め手はないがopenpyxl/pandasを使う
- openpyxl: Excel操作（テンプレートへのデータ読み込み、書き込み等)
- panadas: Excelファイルのデータ集計、集計結果の書き込み

### GUI　結論未定
- HTMLベース: Pyscript ?? : 実用には少し待ったほうがよさそう
- Pure Python: streamlit/pywebio ??
