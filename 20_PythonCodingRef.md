## Python実装時の参考資料（よく忘れるもの）

### 基本:
- [とほほのPython入門 - 演算子](https://www.tohoho-web.com/python/operators.html)


### 三項演算子
- 参考：[Pythonの三項演算子（条件演算子）でif文を一行で書く](https://note.nkmk.me/python-if-conditional-expressions/)

#### 1行if文を使ったreturn文の書き方
```python
#  基本型: (変数) = (条件がTrue時の値) if (条件) else (条件がFalse時の値)
val = True if i % 2 == 0 else False
#  基本型:return (条件がTrue時の値) if (条件) else (条件がFalse時の値)
def sub1(i: int) -> bool:
    return True if i % 2 == 0 else False
```

### Python辞書操作
- [Pythonの辞書(dict)の基本的操作の全て](https://www.headboost.jp/python-everything-to-know-about-dict/)
