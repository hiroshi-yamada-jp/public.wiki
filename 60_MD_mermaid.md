## mermaid記法
公式サイト（英)：[About Mermaid](https://mermaid-js.github.io/mermaid/)

### mermaid表記(Gitlabの場合、以下をコピペすれば直接表示可能)

#### Flowchart

```mermaid
graph TD;
    A(開始)-->B(処理B);
    A-->C[[サブルーチン]];
    B-->Z(終了);
    C-->D[(データベース)];
    C-->Z;
```

#### Gantt diagram

```mermaid
gantt
dateFormat  YYYY-MM-DD
title タイトル表示

section タスクA
完了タスク      :done,    des1, 2022-01-06,2022-01-08
実施中タスク    :active,  des2, 2022-01-09, 3d
未了タスク      :         des3, after des2, 5d
```

#### Sequence diagram

```mermaid
sequenceDiagram
    participant Alice
    participant Bob
    Alice->>John: Hello John, how are you?
    loop Healthcheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts <br/>prevail!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
```

---------------------

```mermaid
sequenceDiagram;

participant A as ユーザー
participant B as Webアプリ
participant C as AD

A->>B:リクエスト
  alt トークンを持っている
    alt 有効期限内（7日=168時間）
      B -->> B:リクエスト継続
    else 期限切れ
      B -->> A:ログインフォーム遷移
    end
  else トークンを持っていない
    B -->> A:ログインフォーム遷移
  end
```

## plantuml記法：直接表示不可

```plantuml
@startuml

Bob -> Alice : hello
Alice -> Bob : hi

@enduml
```