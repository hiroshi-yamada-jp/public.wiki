# Flask公式サイト一覧
- [Flask公式(日)](https://a2c.bitbucket.io/flask/): Flask本体
- [Jinja2公式(英)](https://jinja.palletsprojects.com/): Flaskのテンプレートライブラリ
  - [Template Designer Documentation](https://jinja.palletsprojects.com/en/2.11.x/templates/#list-of-control-structures)
: jinja2のhtml基本構文を掲載
  - github:[jinja](https://github.com/pallets/jinja/)

- [Flask-SQLAlchemy(英)](https://flask-sqlalchemy.palletsprojects.com/)
: FlaskからSQLAlchemyをより簡単に利用するためのラッパー ※ DBアクセスをORMで簡単にでき、DBを使う場合、必須
  - [Quickstart](https://flask-sqlalchemy.palletsprojects.com/en/2.x/quickstart/)
  - github:[flask-sqlalchemy](https://github.com/pallets/flask-sqlalchemy/)
  - [SQLAlchemy(英)](https://www.sqlalchemy.org/): SQLAlchemy本体
 
- [Flask-WTF(英)](https://flask-wtf.readthedocs.io/)
: FlaskからWTFormsをより簡単に利用するためのラッパー。 ※ Formバリデーションや作成がより簡単。フォームを使う場合は必須
  - [Quickstart](https://flask-wtf.readthedocs.io/en/stable/quickstart.html)
  - github:[flask-wtf](https://github.com/lepture/flask-wtf)
  - [WTForms(英)](https://wtforms.readthedocs.io/): WTForms本体

[Flask-Bootstrap(英)](https://pythonhosted.org/Flask-Bootstrap/)
: FlaskでBootstrapをより簡単に利用可能にするライブラリ　<br>
※ Bootstrap利用が多少簡単になるかも？（必須レベルではない）
- [Basic usage](https://pythonhosted.org/Flask-Bootstrap/basic-usage.html)
- [github](https://github.com/mbr/flask-bootstrap)

[Flask-RESTful公式(英)](https://flask-restful.readthedocs.io/)
: FlaskでRestAPIをより簡単に実装可能にするライブラリ　<br>
※ クラス化以外のメリットがまだ理解できていない。対象リソースが多数あり、それぞれに対して
CRUD(GET/POST/PUT/DELETE)操作が必要な場合、効力を発揮しそうな感じ。
シンプルなRestAPIでは、あえて使うメリットはないかもしれない。
- [Quickstart](https://flask-restful.readthedocs.io/en/latest/quickstart.html)
- [github](https://github.com/flask-restful/flask-restful)

[Flask-SocketIO公式(英)](https://flask-socketio.readthedocs.io/)
: FlaskでsocketIOをより簡単に利用可能にするライブラリ<br>
- [github](https://github.com/miguelgrinberg/Flask-SocketIO)
- [python-socketio](https://python-socketio.readthedocs.io/)
: python-socketio本体

## Flask参考情報(日本語)
### Flask基本・全般
[たぬハック:「Flask」記事一覧](https://tanuhack.com/category/python/flask/)
- [【Flask】Jinja2の制御構文(if, for in)でクライアントサイドを柔軟に簡素化する](https://tanuhack.com/jinja2-if-for/)
: for文の例（loop変数など）
- [【随時更新】Flaskのjinja2テンプレートエンジンのチートシート](https://tanuhack.com/jinja2-cheetsheet/)
: 基本理解に役に立つ
- [【Flask×Jinja2】クライアントサイドで変数を処理(アサイン、フィルター、エスケープ)する](https://tanuhack.com/jinja2-block/)
: 変数フィルター処理

Qiita:
- [Flaskの基本をわかりやすくまとめる](https://qiita.com/gold-kou/items/00e265aadc2112b0f56a)
: Flaskの基本理解に役に立つ。

### Flask-SQLAlchemy
- [Flask-SQLAlchemyの基本的な使い方](https://www.tcom242242.net/entry/%e3%83%a9%e3%82%a4%e3%83%96%e3%83%a9%e3%83%aa/flask-sqlalchemy%e3%81%ae%e5%9f%ba%e6%9c%ac%e7%9a%84%e3%81%aa%e4%bd%bf%e3%81%84%e6%96%b9%e3%80%82mysql%e3%82%92%e4%bd%bf%e3%81%84%e3%81%be%e3%81%99/)
: Flask-SQLAlchemyを使ったCRUD操作をわかりやすく解説したサイト

- @IT: [VS CodeとFlask-SQLAlchemyでデータベース操作](https://www.atmarkit.co.jp/ait/articles/1808/07/news029.html)
:Flask-SQLAlchemyを使ったCRUD操作の解説

### Flask-SocketIO
- KZKY memo: [Flask-SocketIO 基本](http://kzky.hatenablog.com/entry/2015/07/05/Flask-SocketIO)
: 基本理解終了すると、意外と役に立つ。

## Flask参考情報(英語)
### The Flask Mega-Tutorial (英)
Flask全般理解にかなり使えそうな雰囲気
- [The Flask Mega-Tutorial Index](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world)
- [Easy WebSockets with Flask and Gevent](https://blog.miguelgrinberg.com/post/easy-websockets-with-flask-and-gevent)
: Flask-SocketIOのTutrial。

### [GeeksforGeeks (英)](https://www.geeksforgeeks.org/)
- [Python Programming](https://www.geeksforgeeks.org/python-programming-language/)

# Flask-SocketIOのChatサンプルプログラム

### [Building your first Chat Application using Flask in 7 minutes (英)](https://codeburst.io/building-your-first-chat-application-using-flask-in-7-minutes-f98de4adfa5d)
- Flask-SocketIOを利用した簡易チャットの簡単なTutrial。基本機能が比較的わかりすく、コードもコピペ可能なのでChatアプリ入門には最適かも

### Github:[miguelgrinberg/Flask-SocketIO-Chat](https://github.com/miguelgrinberg/Flask-SocketIO-Chat)
- 比較的シンプルなChatアプリ。作者は以下と同じ。少し古いが参考にはなる。

### Github:[miguelgrinberg/Flask-SocketIO](https://github.com/miguelgrinberg/Flask-SocketIO)
- この内容が正しく理解できれば、応用プログラムがかけそう。簡単に動作させらるがライブラリを色々使っており、奥が深い。
- Qiita:[Flask-SocketIOでWebSocketアプリケーション](https://qiita.com/nanakenashi/items/6497caf1c56c36f47be9)
  上記プロプログラムをネタにした日本語記事。コードの解釈部分が参考になるかも。

### Qiita:[Python - Flaskにおける基本的なフォームの使い方と、WebsocketIOを使ったリアルタイム通信のいちばんやさしいメモ](https://qiita.com/hitoribucho/items/9f5dd087b3d784af6b73)
- 初心者が書いたメモ。　コードはいまいちだが、最初の理解にはわかりやすいかも。

# Flask Folder構成
-[Explore Flask(英)](https://exploreflask.com/en/latest/index.html)
 - [Organizing your project](https://exploreflask.com/en/latest/organizing.html)
: 全般的に役に立ちそうな情報

-[Structure of a Flask Project](https://lepture.com/en/2018/structure-of-a-flask-project)
: Functional Based Structure / App Based Structureの2パターンを記載

# Flask利用方法の簡易メモ
## データ受信

```python
# Postデータを受信するサンプルプログラム
@app.route('/post', methods=['post'])
def post_data():
    user = request.form['user']           # POSTでuserデータを受信
    pwd = request.form.get('password')    # POSTでpasswordデータを受信
    return jsonify(user=user,pwd=pwd)     # 受信データをjson形式で返却

# 上記エンドポイントをPOSTでアクセスすると下記内容がreturnされる
    {
    "user": "admin",
    "pwd": "your_password"
    }

# FlaskでFORM等のPOSTデータ受信方法。
request.form：Body内のkey/Valueペアを格納
  HTMLのFORM POST or culr -x POST -d '{"key": "val"}')等
  具体的な利用例
  request.form.get('password') # パラメータが存在すれば、その値、存在しない時、Noneとなる
  request.form['password'] # パラメータが存在すれば、その値、存在しない時、Exceptionとなる
  # キーが複数回送信され、値リストが必要な場合使用。request.form.getは最初の値のみ返す。
  request.form.getlist('password')

# FORM入力等のGETデータ受信方法は、以下で行う。
    request.args.get("パラメータ名")　: GETパラメータの受信
```

# Flask関連ライブラリの使い方簡易メモ
## Flask-WTF
Flask-WTF は、 WTForms の Flask 用ラッパー。つまり WTForms の Flask 版。
- 入力項目を定義すると、自動で HTML の入力欄が生成され、入力値のバリデーションチェックを行う。
- さらに CSRF ( Cross-site Request Forgery ) 対策もなされている。
- htmlテンプレートに下記記述を行うだけでmodels.pyで定義したフォーム属性を自動で表示可能。ただし、見栄え等の細かな設定はできず一律な表示となる。

```python
# models.py側の指定
from wtforms import SubmitField, StringField, PasswordField, FileField, validators
from flask_wtf import FlaskForm

class RegForm(FlaskForm):
    # 名前のバリデーション (必須入力を指定）
    name = StringField('姓名', [validators.DataRequired()])
    # メールアドレスのバリデーション (必須入力と入力文字列長を指定）
    email = StringField('メールアドレス', [validators.DataRequired(), validators.Length(min=6, max=35)])
    # パスワードのバリデーション (同じパスワードであることを確認している）
    password = PasswordField('パスワード', [
        validators.EqualTo('confirm', message='パスワードが一致しません')
    ])
    confirm = PasswordField('パスワード（繰り返し）')
    # 発行ボタン
    submit = SubmitField('発行')
```

```html
{% extends "bootstrap/base.html" %}
{% import "bootstrap/wtf.html" as wtf %}
{% block content %}
<div class="container">
  <h3>アカウントの登録</h3>
    {{ wtf.quick_form(form) }}
</div>
{% endblock %}
```

- もちろん、htmlに個々の属性を定義して見栄えの制御も可能。
```html
{% extends "bootstrap/base.html" %}
{% import "bootstrap/wtf.html" as wtf %}
{% block content %}
<div class="container">
  <h3>アカウントの登録</h3>
  <hr>
  <form action="" method="post" class="form" role="form">
    {{ form.csrf_token() }}

    <div class="row">
      <div class="form-group">
        {{ wtf.form_field(form.name, class='form-control', placeholder='姓名を入力') }}
        {{ wtf.form_field(form.email, type='email', class='form-control', placeholder='メールアドレス') }}
        {{ wtf.form_field(form.password, type='password', class='form-control', placeholder='Password') }}
        {{ wtf.form_field(form.confirm, type='password', class='form-control', placeholder='Confirm Password') }}
      </div>
    </div>

    <button type="submit" class="btn btn-primary" autofocus>発行</button>
    <button type="reset" class="btn btn-secondary" autofocus>リセット</button>
  </form>
{% endblock %}
```

# Jinja2の使い方

## 参考記事
- [jinja2基本構文（値の取得、分岐構文「if,elif,else」、ループ構文「for」)](https://lightgauge.net/language/python/8792/)
- Qiita: [pythonのためのテンプレートエンジン「Jinja2」便利な機能](https://qiita.com/kotamatsuoka/items/a95faf6655c0e775ee22)
- [pythonの変数をjavascriptで受け取るには？
](https://ja.stackoverflow.com/questions/42357/python%E3%81%AE%E5%A4%89%E6%95%B0%E3%82%92javascript%E3%81%A7%E5%8F%97%E3%81%91%E5%8F%96%E3%82%8B%E3%81%AB%E3%81%AF)

## パターン#1-1. サーバからの変数データの引き渡し
```python
# データがstr構造の場合：  name=("Jhon")
  Hello, {{name}}! # "Hello, John!"
  {{ "Hello, {}!".format(name) }}　# 同様。ただし、formatパラメータ指定可能
```

```python
# データがdict構造の場合： dict_a={"key1":"val1","key2":"val2"}
  "key1 ={{dict_a.key1}}" # key1 = val1
  "key2 ={{dict_a.key2}}" # key2 = val2
```

```python
# データがlist構造の場合： list_a=[1,2,3,4]
  {% for i in list_a %}
    "val={{i}}" # 各値がfor loop回数表示
  {% endfor %}
```

## パターン#1-2. サーバからの変数データをjava scriptに引き渡し

```python
# データをjava scriptに渡す場合。
# データがdict構造の例 person{"name":"Bill","age":"20"}
  var name= {{person.name|tojson}};  # jsの変数に左記例のようにして設定する
  var age= {{person.age|tojson}};  # jsの変数に左記例のようにして設定する
  var person = new Person(name,age); # その後、jsを実行する
```

## パターン#2. サーバからの変数データに対するFilter機能
```python
# escape: html特殊文字をエスケープするxss対策に便利なフィルタ
{{ item | escape}}

# replace: 文字列の置き換え
{{ "Hello World"|replace("Hello", "Goodbye") }}　# "Goodbye World"

# trim: Strip leading/trailing characters, by default whitespace.
{{ "  Hello World  "|trim }}

# default:valueが未定義の場合のデフォルト設定
{{ my_var|default('N/A') }}
```

- その他のFilter機能
[公式ページ参照](https://jinja.palletsprojects.com/en/2.9.x/templates/#list-of-builtin-filters)

## パターン#3. if文 & 値のセット・表示例

```python
# python      ------------->      Jinja2 (HTML)
  if val == "1":              {% if val == "1" %}
    val2 = 10                   {% set val2 = 10 %}
  efif val == "2":            {% if val == "2" %}
    val2 = 20                   {% set val2 = 20 %}
  else:                       {% else %}
    print(F"val2={val2}")        val2={{val2}}  # 値の表示は{{xx}}
                              {% endif %}
```

## パターン#3. for文 & 値のセット・表示例
```python
# python    ------------->                   Jinja2 (HTML)
  for i in range(5):                    {% for i in range(5) %}
    print(F"list1[{i}]={list1[i]}")       list1:[{{i}}]={{list1[i]}}
                                        {% endfor %}

  for i in len(list1):                  {% for i in range( list1 | length ) %}
    print(F"list1[{i}]={list1[i]}")       list1:[{{i}}]={{list1[ i ]}}
                                        {% endfor %}

                              {% for user in users %}
                                <li><a href="{{user.url}}"{{user.name}}</a></li>
                              {% endfor %}

  for key in dict1:                     {% for key in dict1 %}
    print(F"dict1[key]={dict1[key]}")     dict1:[{{key}}]={{dict_data[key] }}
                                        {% endfor %}
```
