## 選定ライブラリ

### ロギング関連

制約がない場合は、**loguru**の一択
- loguru:[公式](https://loguru.readthedocs.io/en/stable/api/logger.html) 

- ポイント
-- 簡単かつ使いやすく、ログのファイル保存やカラー表示も装備
-- FastApiやFlaskでの使い方も簡単

### DB Crud for SQLite MySQL PostgreSQL

決め手はないが以下を使う

- sqlalchemy: 現時点では情報量が多く、色々と便利
- peewee: sqlalchemyより扱いやすそうだが情報量が少し足りない。自動で作成日・更新日のデータ作成が組み込みではないらしい

### APIサーバ
制約がない場合は、FastAPIが現時点では一番便利、次点がFlask.Djangoはまだ試していない。

- ポイント
-- SwageerUIにより、ドキュメント性も非常に高い（※　API設計ドキュメントは、ソースにDocstringをちゃんと書けばほぼ不要）
-- SwageerUIにより、テストクライアントが作成不要で簡単に動作確認が可能
-- Flaskに比較的近いが、簡単かつ便利

### Excel操作
決め手はないがとりあえず以下を使う
- openpyxl: Excel操作
- panadas: Excelファイルのデータ集計、集計結果の書き込み

### GUI
TBD
- HTMLベース: Pyscript / Brython: 実用にはもう少し待ったほうがよさそう
- Pure Python: 


