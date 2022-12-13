## 実装時の選定ライブラリ

### ロギング　結論:loguru優先
- loguru:[公式](https://loguru.readthedocs.io/en/stable/api/logger.html) 

- loguruポイント
-- 簡単かつ使いやすく、ログのファイル保存やカラー表示設定も簡単に設定可能
-- FastApiやFlaskでの使い方も簡単

### DB ORM Crud　結論：sqlalchemy優先
- sqlalchemy: 情報量が多く便利。実装の仕方にある程度の習熟が必要な面もあるがORMもDB依存性を最低限にした実装も可能。
- Flask利用時はFlask-sqlalchemyを使ったほうが簡単で扱いやすい。
- peewee: シンプルで扱いやすい。sqlalchemyより情報量が少なく、最新版への追随速度がいまいちなのが難点
下記記事が参考
- [Python の ORM](https://www.delftstack.com/ja/howto/python/python-orm/)　: 各ORM情報を掲載


### APIサーバ　結論：FastAPIが第一優先
以下の用途で使い分ける
- FastAPI: APIサーバ機能中心の場合は、これを使う
- Flask(+flask-restx+flask-wtf+flask-login等を併用): HTML表示をや要する場合や高度なWeb認証が必要な場合、利用
- Django: Full Stackの機能サポート。プロダクトで使えるレベルの本格的調査は未実施のため選定基準はペンディング

- FastAPIポイント
-- OpenAPI(Swagger UI) により、ドキュメント性が非常に高い（※　API設計ドキュメントは、ソースにDocstringをちゃんと書けばほぼ不要）
-- OpenAPI(Swagger UI)がテストクライアントとなり、動作検証が容易
-- pydanticによりAPIパラメータの厳密な型検証が可能
-- Falsk/FastAPIで作られた既存サーバの統合もある条件を満たしていれば、比較的簡単に統合可能
-- シンプルだがAPIを作る際の各種機能が豊富
-- 認証系はFlaskエコシステムのほうが現時点ではよい

### Excel操作　結論：決め手はないがopenpyxl/pandasを使う
- openpyxl: Excel操作（テンプレートへのデータ読み込み、書き込み等)
- panadas: Excelファイルのデータ集計、集計結果の書き込み

### HTTP通信　結論：現時点ではrequests
- [requests公式](https://requests.readthedocs.io/en/latest/)
| [Exception一覧](https://requests.readthedocs.io/en/master/_modules/requests/exceptions/)
| [日本語版](https://requests-docs-ja.readthedocs.io/en/latest/)

- [httpx公式](https://www.python-httpx.org/)
- [urllib3公式](https://urllib3.readthedocs.io/en/stable/)

代替候補: urllib3/httpx 下記記事参照
- [PythonでHTTPリクエストを送信する5つの方法](https://www.twilio.com/blog/5-ways-http-requests-python-jp)

### GUI　結論：未定
- HTMLベース: Pyscript ?? : 実用レベルでは当面待ったほうがよさそう
- Pure Python: streamlit/pywebio ??：サーバー

## その他の便利ライブラリ
### python-dotenv
使い方は、下記記事を参照。秘匿情報をgitに公開しないようにできる点が便利
- [.env ファイルで環境変数を設定する (python-dotenv)](https://maku77.github.io/python/env/dotenv.html)
