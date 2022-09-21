## 選定ライブラリ

### ロギング
結論：特に制約がない場合は、**loguru**を利用する
- loguru:[公式](https://loguru.readthedocs.io/en/stable/api/logger.html) 

- loguruポイント
-- 簡単かつ使いやすく、ログのファイル保存やカラー表示も装備
-- FastApiやFlaskでの使い方も簡単

### DB Crud for SQLite MySQL PostgreSQL
結論：決め手にかけるがsqlalchemy優先。次点がpeewee。以下の記事を参考に使い分けるべき。
- [Python の ORM](https://www.delftstack.com/ja/howto/python/python-orm/): 各ORM情報を掲載

- sqlalchemy: 現時点では情報量が多く便利。Flask利用時はFlask-sqlalchemyで扱いやすくなっている。
- peewee: sqlalchemyよりシンプルで扱いやすい。自動で作成日・更新日のデータ作成がないため、これも選定ポイントとなる。

### APIサーバ
- FastAPI: Rest APIサーバであれば、FastAPIが第一優先。
- Flask(+flask-restx+flask-wtf+flask-login等を併用): APIに加え、HTML連携やWebフォーム・Web認証等が必要な場合に利用
- Django: 本格的には未調査

- ポイント
-- OpenAPI(Swagger UI) により、ドキュメント性が非常に高い（※　API設計ドキュメントは、ソースにDocstringをちゃんと書けばほぼ不要）
-- OpenAPI(Swagger UI)がテストクライアントとなり、動作検証が容易
-- pydanticによりAPIパラメータの厳密な型検証が可能

### Excel操作
決め手はないが以下を使う
- openpyxl: Excel操作
- panadas: Excelファイルのデータ集計、集計結果の書き込み

### GUI
TBD
- HTMLベース: Pyscript ?? : 実用には少し待ったほうがよさそう
- Pure Python: streamlit/pywebio ??
