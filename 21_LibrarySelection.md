## 優良ライブラリ

- github_vinta:[awesome-python](https://github.com/vinta/awesome-python)
: ライブラリ選定において参照すべき情報

#### ロギング　結論:loguru優先
- [loguru公式](https://pypi.org/project/loguru/):ログファイル保存やカラー表示も簡単で使いやすい。FastAPI/Flaskとの組み合わせも簡単

#### DB ORM Crud　結論：sqlalchemy優先
- [[21_sqlalchemy]]: 情報量が多く機能も豊富。トラブル対応事例も豊富。実装には多少の習熟が必要だがDB依存を最低限にしたORM実装も可能

##### 参考・代替候補
- [Python の ORM](https://www.delftstack.com/ja/howto/python/python-orm/)　: 各種ORMライブラリ情報を掲載

- peewee(英)：[Top](http://docs.peewee-orm.com/) 
| [API_Doc](http://docs.peewee-orm.com/en/latest/peewee/api.html)
| [Fields](http://docs.peewee-orm.com/en/latest/peewee/api.html#fields-api)
| [Field types table](http://docs.peewee-orm.com/en/latest/peewee/models.html#field-types-table)
: シンプルで扱いやすいが、sqlalchemyより参考文献が少ない

#### Web APIサーバ　結論：FastAPI優先
- [[22_FastAPI]]
:　ASGI対応の高速Web FW。OpenAPI、非同期処理や入力情報のバリデーション、GraphQL連携([[22_Strawberry]]等)も対応しており、使い勝手が良い。現時点でVer 1.0がリリースされておらず、今後も破壊的Ver Upがありそうなのが若干の懸念。

##### 参考・代替候補
- [[22_Flask]]
:　WSGI対応のWeb FW。Flask固有ライブラリ(flask-wtf+flask-login等）が必須の場合やHTML中心のページを作る場合、FastAPIの代替候補
- [[Django]](https://docs.djangoproject.com/ja)
:　All-in-one FWでFORM/セキュリティ等も充実、本格利用は未経験のため詳細評価ペンディング

#### Excel操作　結論：決め手はないが、openpyxl/pandas優先
- [openpyxl公式](https://openpyxl.readthedocs.io/en/stable/)
: Excelテンプレートへのセル単位のデータ読み込み、書き込み他に便利
- [[21_Pandas]]
: Excelデータの統計処理や集計、集計結果のエクセルファイル/CSVファイルへの一括書き込みが簡単

#### HTTP通信　結論：HTTP1.xの同期通信はrequests優先。非同期通信を使う場合はhttpxが候補
- [[requests]](https://requests.readthedocs.io/en/latest/)
| [Exception一覧](https://requests.readthedocs.io/en/master/_modules/requests/exceptions/)
| [日本語版](https://requests-docs-ja.readthedocs.io/en/latest/)
: 参考文献が多く事例も豊富。HTTP 1.1の同期通信の場合、優先利用

- [[httpx]](https://www.python-httpx.org/): HTTP2.0/非同期&同期通信をサポート。非同期通信を扱う場合、利用候補

##### 参考・代替候補
- [PythonでHTTPリクエストを送信する5つの方法](https://www.twilio.com/ja-jp/blog/5-ways-http-requests-python-jp)
- 英:[HTTPX vs Requests vs AIOHTTP](https://oxylabs.io/blog/httpx-vs-requests-vs-aiohttp)
- Qiita:[PythonのHTTPクライアントライブラリ調査](https://qiita.com/fukasawah/items/af8b574e727242fd00b4)

#### ネットワークグラフ: 結論:現時点では下記がよさそう
- [[networkx]](https://networkx.org/) 
- [[pyvis]](https://pyvis.readthedocs.io/) |

#### データ分析・集計: 結論: Pnadas or Polars ※ 今後はPolars優先でよいかも
- [[21_Pandas]] 
- [[Polars]](https://docs.pola.rs/)
: RUST製の高速ライブラリ。少し試した感じではPanadasより複雑なデータ選択・抽出や項目間の演算が統一的ルールで書きやすい印象

##### 参考・代替候補
- Qiita:[超高速…だけじゃない！Pandasに代えてPolarsを使いたい理由](https://qiita.com/_jinta/items/fac13f09e8e8a5769b79)
- Zenn:[Pandas → Polars 早見表](https://zenn.dev/bee2/articles/e8623a603752ff)

#### データサイエンス：[[21_DataScience]] 参照

#### グラブ: 結論未定:　[[21_Graph]] 参照

#### 機械学習/DeepLean：2022年時点では以下のどれか
- [[21_Scikitlearn]]
- [[pytorch]](https://pytorch.org/) 
- [[keras]](https://keras.io/) |  [[tensorflow]](https://www.tensorflow.org/)

#### AutoML：[[21_AutoML]]参照

#### Desktop GUI: 未定: 色々あるがどれも決め手にかける。
- [[PySimpleGUI]](https://www.pysimplegui.org/en/latest/)
: Webサーバを使わないデスクトップGUIを作る場合、簡単で扱いやすい

#### Web UI: 結論:当面はGradio or Streamlit優先。左記で要件を満たせない場合は、JSを使ったほうが良いかも
- [[21_Gradio]]
：デザイン性を求めないプロトモデルや簡易GUIを素早く実装する場合、使いやすい。FastAPIなどのバックエンドサーバ選択（統合)も可能。gr.Interface利用に特化すれば簡単アプリを爆速で作れる。
  - 学習のしやすさ：公式文書がわかりやすく、In/out/functionの関係を理解すれば直感的に使える。In/outが明確なので、多少複雑なUIもわかりやすく作成可能
  - UI見栄え: 見栄えはいまいち。gr.Interfaceの場合、レイアウト自由度は低い。レイアウトのカスタマイズする書き方も可能だが、きめ細かなカスタマイズ性は低い
  - deploy：FastAPIなどのバックエンドサーバと統合可能で、公開サーバ(nginx等)へのデプロイ可能

- [[21_Streamlit]]
: シンプルなGUIやプロトモデル、およびインタラクティブなGUIを作る場合、使いやすい。バックエンドサーバ選択変更は未調査
  - 学習のしやすさ：　公式文書がわかりやすく、基本的使い方は簡単なため、簡単UIは直感的に作れる
  - UI見栄え: 標準でそれなりの見栄え。細かなUIカスタマイズは面倒だが、テーマ変更などの簡易カスタマイズは基本機能で利用可能
  - 動作制御: メニュー変更時に裏で自動で処理が走るため、インタラクティブなUIは作りやすい一方、複雑なUIの場合、内部動作の深い理解が必要かも??
  - デバッグ: python -m streamlit run xxx.py形式での起動方法のため、pycharmでのデバッグ起動を行うには、トリッキーな方法が必要
  - deploy：プライベートサーバにもデプロイ可能と思われるが、試した経験がないので詳細不明
  - 機能：個人的には必要十分な機能。特にJSON/Panadas DFをそのまま扱え、見栄えよく表示できるのはうれしい。Add Onパッケージも色々ありそう。
  - 特筆ポイント：JSON/Panadas DFをそのままの形で扱え、表示可能。サイドバーを簡単に作れる。

##### その他候補
- [[NiceGUI公式]](https://nicegui.io/documentation)
: 公式文書の実装例は充実し、機能も豊富。個人的には直感的実装がしずらく、応用的利用を実装したい場合、都度調査が必要
  - 学習のしやすさ：公式文書の実装例は豊富。利用方法は、上記ライブラリに比べると直感的実装がしずらい（特に実行結果の表示制御)
  - UI見栄え: 標準の見栄えはそれなりだが好みではない。レイアウト自由度は高いが、レイアウト調整のための使い方を調べるのが面倒
  - 機能：必要十分な機能。但し、部品ごとのパラメータ統一感がいまいち

- [[21_PyWebIO]]
: 公式文書がわかりやすく、直感的に使える。githubのstar数が他と比べて少ないのが懸念

##### 参考・代替候補
- Zen:[PythonでWebアプリ作れるやつのまとめ(11選)](https://zenn.dev/neka_nat/articles/f2f5b6ebeb049a)
- [PythonでAI系のデモアプリ開発に便利なライブラリ4選](https://techblog.a-tm.co.jp/entry/2023/09/12/130516)
- [[FastUI公式]](https://github.com/pydantic/FastUI) : FastAPIの拡張実装でUIが作れる。公式文書の利用情報不足。当面様子見。
- [[ReactUI公式]](https://github.com/reactive-python/reactpy) : ReactをPython風で表現した感じ。Reactを理解しないと実装が面倒。当面様子見。

#### CLI: 結論: Typer(Clickの拡張)がよさそう
- 公式:[[Typer]](https://typer.tiangolo.com/)
- 公式:[[Fire]](https://github.com/google/python-fire)

##### 参考・代替候補
- Qiita:[オプション解析モジュール typer を使いこなそう](https://qiita.com/iisaka51/items/18bde4dada0827fbe81e)
- Qiita:[Pythonコマンドライン解析ライブラリの比較(argparse, click, fire)](https://qiita.com/ikura1/items/e94d82692a7a101fde53)

### その他便利ライブラリ

#### python-dotenv: .envに記載した秘匿情報の読み込み
- 公式:[[python-dotenv]](https://python-jsonschema.readthedocs.io/en/)
: .envに記載した秘匿情報の読み込み可能。github/gitlabに秘匿情報を非公開にできる点が便利
- 参考：[.env ファイルで環境変数を設定する (python-dotenv)](https://maku77.github.io/python/env/dotenv.html)

#### python-jsonschema: jsonスキーマファイルによるjsonファイルの検証
- 公式:[[python-jsonschema]](https://python-jsonschema.readthedocs.io/en/)
- 参考
  - [JSON Schemaのすゝめ](https://qiita.com/g0e/items/9a4f886897fd46f107a8)
  - [JSON Schema](https://azisava.sakura.ne.jp/programming/0015.html):JSONスキーマ定義方法