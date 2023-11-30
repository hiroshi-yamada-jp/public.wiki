## 選定ライブラリ

- github_vinta:[awesome-python](https://github.com/vinta/awesome-python)
: ライブラリ選定において参照すべき情報

#### ロギング　結論:loguru優先
- [loguru](https://pypi.org/project/loguru/)
:ログファイル保存やカラー表示も簡単で使いやすい。FastApi/Flaskとの組み合わせも標準より簡単

#### DB ORM Crud　結論：sqlalchemy優先
- 参考:[Python の ORM](https://www.delftstack.com/ja/howto/python/python-orm/)　: 各ORM情報を掲載
- [[21_sqlalchemy]]: 情報量が多く便利。実装には多少の習熟が必要だがDB依存性を最低限にしたORM実装も可能
- [[21_peewee]]: シンプルで扱いやすい。sqlalchemyより情報量が少ない
- 代替候補
  - [sqlmodel](https://sqlmodel.tiangolo.com/): 今後のライブラリ進展具合による
  - [Prisma Client Python](https://prisma-client-py.readthedocs.io/en/stable/): 今後、調査予定

#### API/Webサーバ　結論：APIサーバはFastAPI優先。Webサーバは用途で使い分ける
- [[22_FastAPI]]: APIサーバメインの場合は、これを使う。GraphQLの[[strawberry]]などとも連携が容易
- [[22_Flask]]:Flask(+flask-restx+flask-wtf+flask-login等を併用): HTML表示中心で高度な認証が必要な場合、こちらを利用したほうが良い場合がある

#### Webサーバ　結論：用途で使い分ける
- [[22_Flask]]:Flask(flask-wtf+flask-login等を併用): 小規模の場合かつ認証が必要な場合、FastAPIより少し
- Django: Full StackサポートでORM/セキュリティ機能も対応。プロダクトレベルの本格的利用は未実施のため詳細評価はペンディング

#### Excel操作　結論：決め手はないがopenpyxl/pandasを使う
- openpyxl: Excel操作（Excelテンプレートへのセル単位のデータ読み込み、書き込み他)
- [[21_Pandas]]: データ集計、集計結果のエクセルファイルへの書き込みはpandasが簡単

#### HTTP通信　結論：requests優先。今後の代替候補:はurllib3/httpx
- 参考:[PythonでHTTPリクエストを送信する5つの方法](https://www.twilio.com/blog/5-ways-http-requests-python-jp)
- [requests公式](https://requests.readthedocs.io/en/latest/)
| [Exception一覧](https://requests.readthedocs.io/en/master/_modules/requests/exceptions/)
| [日本語版](https://requests-docs-ja.readthedocs.io/en/latest/)
- [httpx公式](https://www.python-httpx.org/)
- [urllib3公式](https://urllib3.readthedocs.io/en/stable/)

#### GUI 結論：未定。以下が候補
- 候補: [[21_Streamlit]] | [[21_PyWebIO]] | [[21_PySimpleGUI]]

#### CLI 結論：未定。Typer(Clickの拡張)がよさそう
- 候補: [21_Typer](https://typer.tiangolo.com/)
| [21_Fire](https://github.com/google/python-fire)

- 参考記事
  - Qiita:[オプション解析モジュール typer を使いこなそう](https://qiita.com/iisaka51/items/18bde4dada0827fbe81e)
  - Qiita:[Pythonコマンドライン解析ライブラリの比較(argparse, click, fire)](https://qiita.com/ikura1/items/e94d82692a7a101fde53)

#### 非同期処理：

#### Queue処理:

#### マルチスレッド:

## その他便利ライブラリ

#### python-dotenv: .envに記載した秘匿情報の読み込み
.envに記載した秘匿情報の読み込み可能。github/gitlabに秘匿情報を非公開にできる点が便利。詳細は下記記事を参照
- [.env ファイルで環境変数を設定する (python-dotenv)](https://maku77.github.io/python/env/dotenv.html)

#### python-jsonschema: jsonスキーマファイルによるjsonファイルの検証が可能
- 公式:[python-jsonschema](https://python-jsonschema.readthedocs.io/en/stable/)
- 参考：[JSON Schemaのすゝめ](https://qiita.com/g0e/items/9a4f886897fd46f107a8)
- JSONスキーマ定義方法:[JSON Schema](https://azisava.sakura.ne.jp/programming/0015.html)