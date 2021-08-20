## RestAPI設計の参考記事
- Qiita: [翻訳: WebAPI 設計のベストプラクティス](https://qiita.com/mserizawa/items/b833e407d89abd21ee72): 下記要約参照
- Qiita: [RESTful APIのURI設計(エンドポイント設計)](https://qiita.com/NagaokaKenichi/items/6298eb8960570c7ad2e9): 下記要約参照
- Qiita: [Rest APIで使われるHTTPメソッドとURL設計](https://qiita.com/sfp_waterwalker/items/765abc2b53cc11d5e367)：メソッド定義が参考になる

### 命名法の参考
  - キャメルケース:単語の先頭を大文字にする命名規則　　　 表記例：`camelCaseExpression`
  - スネークケース:単語の間をアンダーバーでつなぐ命名規則 表記例：`snake_case_expression`
  - ケバブケース:単語の間をハイフンでつなぐ命名規則　　　 表記例：`kebab-case-expression`





### JSON定義
- [RFC 8259 - The JavaScript Object Notation (JSON) Data Interchange Format 日本語訳](https://tex2e.github.io/rfc-translater/html/rfc8259.html)


## API設計ガイド

- 「翻訳: WebAPI 設計のベストプラクティス」記事の要約
```
 「Best Practices for Designing a Pragmatic RESTful API」の要約版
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

- 「RESTful APIのURI設計(エンドポイント設計)」記事の要約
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

