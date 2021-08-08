## PEP8:コーディングスタイル
- PEP8スタイルガイド :[[日本語訳]](http://pep8-ja.readthedocs.io/ja/latest)
  - [[コメント]](https://pep8-ja.readthedocs.io/ja/latest/#id19)
  - [[命名規約]](https://pep8-ja.readthedocs.io/ja/latest/#id23)
  - [[プログラミングに関する推奨事項]](https://pep8-ja.readthedocs.io/ja/latest/#id41)

- 参考記事
  - [[【Python】変数・関数・クラス・メソッドの命名規則（PEP-8）]](https://algorithm.joho.info/programming/python/naming-conventions-pep-8/)
  - [[Python:コーディング規約(PEP8)を学んで、Pythonらしいコードを書く]](https://www.yoheim.net/blog.php?q=20160612)


## シェバング（shebang）：コードの先頭に記載する [#u644bb59]
- 利用方法
  - 作成ファイルはシェバン行の後に、以下のようにコメント行を記載する。
  - Python3ではエンコーディング指定がなくても、デフォルトでUTF-8とみなされる

```
 #!/usr/bin/env python     <-- シェバング行
 # -*- coding: utf-8 -*-   <-- コーディングをutf-8で行う事を明示的に通知
```

- 参考記事
  - [[Pythonプログラムの先頭行の #! シバン（Shebang）について]](https://gammasoft.jp/python/python-shebang/)


## import文
- [[Python from・importの基本的な使い方]](https://pg-chain.com/python-from-import) 
- Qiita:[[Python 3でのファイルのimportのしかたまとめ]](https://qiita.com/karadaharu/items/37403e6e82ae4417d1b3)

## PyDoc
-pydocとは？
python標準で付随するドキュメンテーションツールです。
Pythonモジュールから自動的にドキュメント(docstringを抽出）を生成します。生成されたドキュメントをテキスト形式でコンソールに表示したり、 Web ブラウザにサーバとして提供したり、HTMLファイルとして保存したりできます。

- [[pydoc公式]](https://docs.python.org/ja/3.7/library/pydoc.html)
- 参考：[[Python_ドキュメント生成]](http://capm-network.com/?tag=Python_%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88%E7%94%9F%E6%88%90)
- 参考：[[Pythonでdocstringにテストコードを記述するdoctestの書き方、使い方]](https://note.nkmk.me/python-doctest-example/)

### 書き方
- [[Example Google Style Python Docstrings]](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html)
- [[GoogleスタイルのPython Docstringsの例]](http://www.sphinx-doc.org/ja/stable/ext/example_google.html)

- [[NumPy および Google スタイルの docstring をドキュメントに取り込む]](http://www.sphinx-doc.org/ja/stable/ext/napoleon.html)


- Googleスタイルの記載例

 def func(arg1, arg2):
    """Summary line.
 
    Extended description of function.
 
    Args:
        arg1 (int): Description of arg1
        arg2 (str): Description of arg2
 
    Returns:
        bool: Description of return value
 
    """
    return True



**NumPyスタイルの書き方 [#sf5ba8e5]
-英語：[[Example NumPy Style Python Docstrings>https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html#example-numpy]]



## 変数のスコープ
### 注意点
- Global変数とLocal変数に同じ名前を使う場合に注意が必要。
特にif __name__ == "__main__":　以下の変数を定義すると、グローバル変数定義となり、モジュール内ではちゃんと動作するが、モジュール外から呼ぶと変数がみつからずエラーとなる場合がある。
これを防ぐには if __name__ == "__main__":　以下には、特別な変数名(main_xx等）を使うか、または関数定義を別に行い、これをコールすればグローバル変数は汚染されずらくなる。

-参考記事
--[[Python: 関数のスコープは3層入れ子構造（ネスト）の具体例で理解しよう>https://snowtree-injune.com/2018/07/28/post-662/]]
--[[Pythonのスコープ（グローバル変数とローカル変数）のルール>https://www.headboost.jp/python-scope-global-local-variables/]]

--[[if __name__ == '__main__' の下にコードをダラダラと書く人、挙手しなさい>https://qiita.com/pashango2/items/57d8a08e53a4548fb5ad]]

---要点：　if __name__ == '__main__'下はグローバルスコープであり、そこで定義された変数は、すべてグローバル変数になる


## ロギング

- Qiita:[[Pythonでロギングをきちんと]](https://qiita.com/ryskiwt/items/3fe59abd1c92eaf5f85d)
- Qiita:[[ログ出力のための print と import logging はやめてほしい]](https://qiita.com/amedama/items/b856b2f30c2f38665701)








