## 基本構文
- [[20_PythonCodingRef]]参照

## PEP8:コーディングスタイル

**要点**
- pyCharmのコードインスペクション機能で自動検査可能
- 変数・関数名・メソッド名：小文字でスネークケース表記が原則。クラス名：キャメルケースが原則
- PEP8スタイルガイド :[[日本語訳]](http://pep8-ja.readthedocs.io/ja/latest)
  | [コメント](https://pep8-ja.readthedocs.io/ja/latest/#id19)
  | [命名規約](https://pep8-ja.readthedocs.io/ja/latest/#id23)
  | [プログラミングに関する推奨事項](https://pep8-ja.readthedocs.io/ja/latest/#id41)

**参考**
- Qiita: [Python命名規則（PEP8より)](https://qiita.com/shiracamus/items/bc3bdfc206b39e0a75b2)
: 簡潔でわかりやすい

## Type Hint(Typingモジュール）：変数や戻り値の型の記述　※　バージョンにより進化しているため、注意

**要点** 👍
- 原則としてPython3.10以降では、PY310の書き方を行う。なお、Python3.7以降でも新しいtype hintを有効にする指定を行い、PY310の書き方を行う。
- Any型：制約のない型を示す特別な型。すなわちどんな型でもOK
- Optional型: 指定型 or Noneを許容 : val1: Optional[int] = None  Python3.10以後: val1: int | None = None
- Union 型: 指定型のいずれかを許容: val2: Union[int, float] = 0  Python3.10以後: val2: int | float = 0
- Tuple / List / Dict / Set / FrozenSet: ※　Python 3.10以降は、組み込み型による指定が可能となり、近い将来に削除予定

```python
from __future__ import annotations  # python3.7 - 3.9で新しいtype hintを有効にする指定。必ず先頭に記述する
from typing import List, Tuple, Dict
from typing import Union, Optional, Any

# UnionとOptionalの利用例
val1: Optional[int] = 1  # int or Noneを許容
val2: Union[int, None] = 1  # int or Noneを許容、Optional[int] と同じ意味
val3: Union[int, float, None] = 1.0  # int or float,Noneを許容、Optional[int] と同じ意味

PY310 = False
PY308 = False
if PY310:
    # Python 3.10以降の記述
    l1: list[int] = [1, 2, 3]  # int型のリスト
    l2: list[int | str] = [1, "abc", 3]  # int or str型のリスト
    t1: tuple[int, int, int] = (1, 2, 3)  # int型3つのタプル
    t2: tuple[int, ...] = (1, 2, 3)  # int型が複数あるタプル
    d1: dict[str, int] = {"alice": 1, "bob": 2, "carol": 3}  # str型がkeyでint型をvalueとする辞書
elif PY308:
    # Python 3.8の記述
    l1: List[int] = [1, 2, 3]  # int型のリスト
    l2: List[int or str] = [1, "abc", 3]  # int or str型のリスト
    t1: Tuple[int, int, int] = (1, 2, 3)  # int型3つのタプル
    t2: Tuple[int, ...] = (1, 2, 3)  # int型が複数あるタプル
    d1: Dict[str, int] = {"alice": 1, "bob": 2, "carol": 3}  # str型がkeyでint型をvalueとする辞書
else:
    # Python 3.8の記述方法(その2)※　厳密な指定を行わない
    l1: list = [1, 2, 3]  # int型のリスト
    l2: list = [1, "abc", 3]  # int or str型のリスト
    t1: tuple = (1, 2, 3)  # int型3つのタプル
    t2: tuple = (1, 2, 3)  # int型が複数あるタプル
    d1: dict = {"alice": 1, "bob": 2, "carol": 3}  # str型がkeyでint型をvalueとする辞書
```

**参考**
- Qiita:[Pythonの型を完全に理解するためのtypingモジュール全解説(3.10対応)](https://qiita.com/nicco_mirai/items/5591c1c48b1422c324c9) : 3.10以降でつかえなくなるtypingなどの記述があり、内容が詳しい


## クラス定義
**要点** 
- 動的な型検査を適用したクラス実装をしたい場合：pydanticを継承したクラスを使う
- 以前より楽にクラス実装したい場合：@dataclassesを使う
- 静的な定数パラメータの集合クラスを実装したい場合：@dataclassesでfrozen=Trueを使う
- インスタンス化不要のクラスを実装したい場合：クラス変数とクラスメソッド（またはstatickmethod)のみで実装する

### pydantic: 動的な型検査等を行うクラス定義を可能にするライブラリ
**要点** : 下記文献参照
-Qiita:[pydanticを使って実行時にも型情報が適用されるPythonコードを書く](https://qiita.com/koralle/items/93b094ddb6d3af917702)
-[FastAPIを使っていなくても、Pydanticは便利です](https://attsun1031.github.io/blog/pydantic-intro)

### @dataclasses：3.7以降で導入されたクラス定義の進化版
**要点** : 参考文献参照
- コンストラクタが省略可能
- イミュータブル(変更不可）なデータクラスを実現可能 (frozen=True)
- 初期化後の処理(__post__init__())が記述可能
- 便利なユーティリティ関数(asdict()/astuple()=クラスオブジェクトをdict/tuple変換)

**参考**
- Zenn:[[詳解] Pythonのdataclasses](https://zenn.dev/enven/articles/8b80ff38461b4ff329aa)
- Qiita:[Python3.7からは「Data Classes」がクラス定義のスタンダードになるかもしれない](https://qiita.com/tag1216/items/13b032348c893667862a)

## import文：モジュールのインポート方法。
**要点** : 下記文献参照
- [Python from・importの基本的な使い方](https://pg-chain.com/python-from-import) 
: 基本的な使い方を網羅
- Qiita:[Python 3でのファイルのimportのしかたまとめ](https://qiita.com/karadaharu/items/37403e6e82ae4417d1b3)
: 自作モジュールのインポート方法を記載
- Zenn:[Pythonの循環インポートを少し理解する](https://zenn.dev/yupix/articles/604e2b9c294cc6)
: <TYPE_CHECKING>により、循環impiortの回避方法が記載

## 変数のスコープ
**要点** : 参考文献参照
- if __name__ == '__main__'下はグローバルスコープであり、そこで定義された変数は、すべてグローバル変数になる

**参考**
- [Python: 関数のスコープは3層入れ子構造（ネスト）の具体例で理解しよう](https://snowtree-injune.com/2018/07/28/post-662/)
- [Pythonのスコープ（グローバル変数とローカル変数）のルール](https://www.headboost.jp/python-scope-global-local-variables/)

## __init__.pyの使い方

**要点** : 参考文献参照
- __init__.pyは、Pythonプロジェクトで特定フォルダをパッケージとして扱うために必要なファイル
- ファイル内で、各モジュールの関数やクラスをインポートする場合、相対インポートで記述する
```python
# my_package/__init.py
from .module_a import FunctionA, ClassA
from .module_b import FunctionB, ClassB
```

**参考記事**
- 参考：[Python__init__.py入門：基本から応用まで分かりやすく解説](https://ya6mablog.com/how-to-use-init-py/)

## PyDoc
**要点** : 参考文献参照
- Pythonモジュールから自動でドキュメント生成する(docstringを抽出）。

**参考記事**
- [pydoc公式](https://docs.python.org/ja/3.7/library/pydoc.html)
- 参考：[Pythonでdocstringにテストコードを記述するdoctestの書き方、使い方](https://note.nkmk.me/python-doctest-example/)

**書き方**
- [Example Google Style Python Docstrings](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html)
- [Example NumPy Style Python Docstrings](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html#example-numpy)

**Googleスタイルの記載例**

```Python3
 def func(arg1:int, arg2:str) -> bool:
    """Summary line.
 
    Extended description of function.
 
    Args:
        arg1 (int): Description of arg1
        arg2 (str): Description of arg2
 
    Returns:
        bool:  Description of return value. True for success, False otherwise.
    """
    val = [1,2,3]
    return val
```

# Obsoleted 項目
### シェバング（shebang）
※ Linux環境のスクリプトとして利用するケースでは今でも必要だが、それ以外のケースでは記述する必然性はない

**記述例**
```python
 #!/usr/bin/env python     # シェバング行
 # -*- coding: utf-8 -*-   # コーディングをutf-8で行う事を明示的に通知
```
