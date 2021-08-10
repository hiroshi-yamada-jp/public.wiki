# Flask-Restx
- [[Flask-RESTX(英公式）]](https://flask-restx.readthedocs.io/)
- gitihub:[[flask-restx]](https://github.com/python-restx/flask-restx)

### 参考記事
- Qiita:[[Flask-RESTPlus から Flask-RESTX に移行した]](https://qiita.com/Klein/items/5bddd0c082f008bd957a)

# FastAPI
- [[FastAPI(公式）]](https://fastapi.tiangolo.com/ja/)
- gitihub:[[fastapi]](https://github.com/tiangolo/fastapi)

### 参考記事
- Zenn:[[FastAPI入門]](https://zenn.dev/sh0nk/books/537bb028709ab9)
: 入門書本のWeb版
- Zenn:[[FastAPI を使い始める]](https://buildersbox.corp-sansan.com/entry/2021/02/10/110000)
: APIドキュメント定義が参考になる
- Qiita:[[[FastAPI] Python製のASGI Web フレームワーク FastAPIに入門する]](https://qiita.com/bee2/items/75d9c0d7ba20e7a4a0e9)

# Rest API Rule

### 参考記事

- Qiita: [翻訳: WebAPI 設計のベストプラクティス](https://qiita.com/mserizawa/items/b833e407d89abd21ee72)
: 「Best Practices for Designing a Pragmatic RESTful API」を、翻訳したもの
```
  - API 設計の勘所
  - できる限り Web の標準に従うこと
  - 開発者に親切な作りにすること。また、ブラウザのアドレスバーから叩けるようにすること
  - シンプルで一貫性を持たせ、直感的かつ心地よく使えるようにすること
  - 本体のサービスが提供する機能を十分に活用できるものにすること
  - 様々な要件とのバランスを保ちつつ、効率的に開発ができるようにすること
  - RESTful な URL にする
  - バージョンは URL に含めよう
  - 可能な限り JSON で返そう
  - フィールドの命名規則を考えよう
```

- Qiita: [RESTful APIのURI設計(エンドポイント設計)](https://qiita.com/NagaokaKenichi/items/6298eb8960570c7ad2e9)

```
 良いURI設計で重要な原則は、覚えやすく、どんな機能を持つURIかがひと目でわかるということ
  - 一般的に良いとされるURIの重要な事項
  - 短くて入力しやすい
  - 人間が読んで理解できるURI
  - 大文字小文字が混在していないURI
  - サーバ側のアーキテクチャが反映されないURI
  - ルールが統一されたURI
  - バージョン番号が含まれたURI
  - リソースにアクセスするためのURI設計の注意点
  - 複数形の名詞を利用する
  - 利用する単語に気をつける
  - スペースやエンコードを必要とする文字を使わない
  - 単語をつなげる必要がある場合、ハイフンを利用する
  - URI中のドメイン名はアンダースコアは使えないため、迷ったらドメイン名と同じルールでURI全体を統一するためハイフンが望ましい。
※　最も良いのは単語のつなぎ合わせを極力避け、users/profileのように区切る方が望ましい(URIとして見やすいので)
```

- [REST APIとは？ – API設計のポイント！](https://wp.tech-style.info/archives/683)


### 表記法
  - スパイナルケース: http://api.example.com/v1/users/00001/profile
  - スネークケース:	http://api.example.com/v1/users/00001/profile
  - キャメルケース:	http://api.example.com/v1/users/00001/profile

### JSON定義
- [RFC 8259 - The JavaScript Object Notation (JSON) Data Interchange Format 日本語訳](https://tex2e.github.io/rfc-translater/html/rfc8259.html)

