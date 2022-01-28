## Mark Down記法

### GitHub Mark Down記法

- 英文:[GitHub Flavored Markdown Spec](https://github.github.com/gfm/)
- [GitHub 上での執筆とフォーマットについて](https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/about-writing-and-formatting-on-github)
  - [基本的な書き方とフォーマットの構文](https://docs.github.com/ja/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)


### GitLab Mark Down記法

- 英文:[GitHub Flavored Markdown Spec](https://github.github.com/gfm/)
- [GitHub 上での執筆とフォーマットについて](https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/about-writing-and-formatting-on-github)
  - [基本的な書き方とフォーマットの構文](https://docs.github.com/ja/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)


## 忘れがちな記述例
- Qiita:[Markdown記法サンプル集](https://qiita.com/tbpgr/items/989c6badefff69377da7) 
- [ emoji-cheat-sheet/README.md ](https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md)

#### 表

<pre>
| 項目1 :左揃え | 内容：中央揃え | 備考：右揃え |
|:---|:---:|---:|
| 項目1 | 内容1 | 備考1 |
| 項目2 | 内容2 | 備考2 |
| 項目3 | 内容3 | 備考3 |
</pre>

| 項目1 :左揃え | 内容：中央揃え | 備考：右揃え |
|:---|:---:|---:|
| 項目1 | 内容1 | 備考1 |
| 項目2 | 内容2 | 備考2 |
| 項目3 | 内容3 | 備考3 |

#### 文字修飾

<pre>
- *イタリック文字*と**ボールド文字**と***ボールドイタリック文字***と~~打ち消し文字~~です
- コード：`URL`　言語：`Python`
- 色付き文字：<span style="color: green"> 色文字 </span>は、CSSを使ってもうまく動作しない
</pre>

- *イタリック文字*と**ボールド文字**と***ボールドイタリック文字***と~~打ち消し文字~~です
- コード：`URL`　言語：`Python`
- 色付き文字：<span style="color: green"> 色文字 </span>は、CSSを使ってもうまく動作しない

#### タスクリスト(チェックボックス)

<pre>
- [x] ボタン1
- [ ] ボタン2
- [ ] ボタン3
</pre>
- [x] ボタン1
- [ ] ボタン2
- [ ] ボタン3

#### 引用

<pre>
> 引用文 
> 引用文
>> 2重引用文
>> 2重引用文
>>> 多重引用文
</pre>

> 引用文 
> 引用文
>> 2重引用文
>> 2重引用文
>>> 多重引用文

#### Pre記法（pre tag利用)
<pre>
こちらの文は整形済テキスト
　　　改行無しでも改行可能
1. XXX
2. XXXX
  2.1 XXX
</pre>

#### GFM:pre記法(バッククォート利用＆言語指定)
```python
# Python言語
def is_match(s: str, reg_ptn: str) -> bool:
    """　文字列が所定の正規表現にマッチングするかの確認
    Returns:
        bool: True: match / False: not match
    """
    reg = re.compile(reg_ptn)  # コメント
    result = reg.match(s) is not None
    return result
```

```json
{
  "Description": "json形式",
  "user_info": {
    "user_id": "ID0001",
    "name": "XXXXX"
  }
}
```

```yaml
# yaml形式
openapi: "3.0.0"
info:
  version: 1.0.0
  title: Swagger Petstore

servers:
  - url: http://petstore.swagger.io/v1
paths:
  /pets:
    get:
      summary: List all pets
      operationId: listPets
      tags:
        - pets
      parameters:
        - name: limit
          in: query
          description: How many items to return at one time (max 100)
          required: false
          schema:
            type: integer
            format: int32
```
