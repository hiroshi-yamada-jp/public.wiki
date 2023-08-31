## 公式
- 英：[SQLAlchemy](https://www.sqlalchemy.org/) 

Note: 一般サイトの参考例では1.4の旧式スタイルの解説が多いが、今後は2.0 Styleの書き方に情報集約する

### 一般サイト
- [pythonのORM：SQLAlchemy の基本的な使い方](https://takuya-1st.hatenablog.jp/entry/2017/03/29/002701)
: 基本から応用的な使い方までよくまとまっている
- Zenn:[SQLAlchemyでテーブル設計とORMの操作](https://zenn.dev/shimakaze_soft/articles/6e5e47851459f5)
: 基本的な使い方がよくまとまっている
- [Python の O/Rマッパー SQLAlchemy を使ったリレーショナルマッピング基本 4 パターン](https://momijiame.tumblr.com/post/27327972441/)
: テーブル間のRelationを使う場合に参考になる


### SQ+Alchemy 2.0 Styleの書き方が記載された参考文献（※ まともな日本語文献は現在少ない）
- [PythonでデータベースにSQLAlchemy（2.0）を利用して接続する方法（MySQL）](https://it-wonderland.com/sqlalchemy-basic/)
: エンジン定義、モデル定義の書き方は参考になる
- [FastAPIとSQLAlchemy2.0ならもう型ヒントを諦めなくていい](https://sogo.dev/posts/2023/02/fastapi-orm-sqlalchemy)
: FAstAPI + SqlAlchemy2.0 Styleの参考文献。コードはファイル分割されておらず、読み解く必要があるがかなり実用的

## FAQ

### Q. FastAPIでSQLAlchemy 2.0(非同期処理)はどのように対応すべきか？
**Ans.** 未定。参考文献は以下の通り。FastAPI公式文書が更新されるの待つのがよさそう
- FastAPI公式:[Async SQL (Relational) Databases](https://fastapi.tiangolo.com/advanced/async-sql-databases/)
- [FastAPI+SQLAlchemyで非同期WebAPI](https://www.rhoboro.com/2021/06/12/async-fastapi-sqlalchemy.html)

### Q. SQLAlchemy+FastAPIサーバでしばらく放置後にDBエラーが発生する現象の対処
**Ans.** DB接続設定に`pre_ping=True`パラメータを設定する。詳細は下記文献を参照。　
- [SQLAlchemyで'MySQL server has gone away'が発生した時の対処法2つ](https://sogo.dev/posts/2023/01/sqlalchemy-dealing-with-disconnects)



### Q. データベースのセッション管理はどのように実装すべきか？
**Ans.** 一部未定
1. FastAPIと連携する場合：[公式サイト参照](https://fastapi.tiangolo.com/ja/tutorial/sql-databases/)
2. Flaskと連携する場合：[Flask_sqlalchemy公式サイト参照](https://flask-sqlalchemy.palletsprojects.com/en/latest/)
3. その他:下記参考資料を参考に用途に応じて決定

- [【SQLAlchemy】sessionの作成はどの方法がいいのか？考えてみた](https://lonely-solitary.hateblo.jp/entry/2020/01/22/214434)](https://lonely-solitary.hateblo.jp/entry/2020/01/22/214434)
- [SQLAlchemyのSession生成方法](https://qiita.com/tosizo/items/86d3c60a4bb70eb1656e)

### Q. CRUDをクラス化する場合の設計ポイントは？
- **Ans1.** 可能な場合、CRUDクラスのメソッドはクラス/スタティックメソッドで実装し、オブジェクト化しなくても使えるようにすると楽
- **Ans2.** CRUDモデルが複数ある場合、継承を使いモデル非依存処理（全項目取得、指定項目削除、指定項目取得など）は、ベースクラスで定義も可能

