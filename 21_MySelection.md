## 選定ライブラリ

### ロギング
結論：特に制約がない場合は、**loguru**を利用する
- loguru:[公式](https://loguru.readthedocs.io/en/stable/api/logger.html) 

- loguruポイント
-- 簡単かつ使いやすく、ログのファイル保存やカラー表示も装備
-- FastApiやFlaskでの使い方も簡単

### DB Crud for SQLite MySQL PostgreSQL
結論：決め手にはかけるがsqlalchemyが第一優先。次点がpeewee

- sqlalchemy: 現時点では情報量が多く、便利。Flask-sqlalchemyも利用可能。
- peewee: sqlalchemyより扱いやすそうだが情報量が少し足りない。自動で作成日・更新日のデータ作成が組み込みではないらしい

### APIサーバ
- API CRUDサーバ機能のみであれば、FastAPIが第一優先。
- HTML連携やFORM連携も併用する場合は、Flask(+flask-restx+flask-wtf等を併用)

- ポイント
-- SwageerUIにより、ドキュメント性が非常に高い（※　API設計ドキュメントは、ソースにDocstringをちゃんと書けばほぼ不要）
-- SwageerUIにより、テストクライアントが作成不要で簡単に動作確認が可能
-- pydanticによりパラメータの型検査が適用可能なため、エラー処理が楽

### Excel操作
決め手はないがとりあえず以下を使う
- openpyxl: Excel操作
- panadas: Excelファイルのデータ集計、集計結果の書き込み

### GUI
TBD
- HTMLベース: Pyscript / Brython: 実用にはもう少し待ったほうがよさそう
- Pure Python: streamlit/pywebio ??


