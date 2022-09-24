
## 実装時の参考資料（よく忘れるもの）

### Python基本構文:
- [とほほのPython入門 - 演算子](https://www.tohoho-web.com/python/operators.html)
- [Pythonの三項演算子（条件演算子）でif文を一行で書く](https://note.nkmk.me/python-if-conditional-expressions/)

#### 1行if文を使ったreturn文の書き方
```python
def func(x: bool, v: int) -> int | None:
    """1行if文を使ったreturn例"""
    return None if x is True else v
```

### Python辞書操作
- [Pythonの辞書(dict)の基本的操作の全て](https://www.headboost.jp/python-everything-to-know-about-dict/)
