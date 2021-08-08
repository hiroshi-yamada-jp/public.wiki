# PEP8:コーディングスタイル [#j30d91be]
-PEP8とは：　Pythonのコーディング規約

- PEP8スタイルガイド :[[日本語訳]](http://pep8-ja.readthedocs.io/ja/latest)
  - [[コメント]](https://pep8-ja.readthedocs.io/ja/latest/#id19)
  - [[命名規約]](https://pep8-ja.readthedocs.io/ja/latest/#id23)
  - [[プログラミングに関する推奨事項]](https://pep8-ja.readthedocs.io/ja/latest/#id41)


-PEP8解説の参考記事
--[[【Python】変数・関数・クラス・メソッドの命名規則（PEP-8）>https://algorithm.joho.info/programming/python/naming-conventions-pep-8/]]
--[[Python:コーディング規約(PEP8)を学んで、Pythonらしいコードを書く>https://www.yoheim.net/blog.php?q=20160612]]


* シェバング（shebang）：コードの先頭に記載する [#u644bb59]

-Shebang（シバンまたはシェバン）とは？
実行時にインタプリタを指定するもの


-利用方法
作成ファイルはシェバン行の後に、以下のようにコメント行を記載する。
Python3ではエンコーディング指定がなくても、デフォルトでUTF-8とみなされる。

 #!/usr/bin/env python     <-- シェバング行
 # -*- coding: utf-8 -*-   <-- コーディングをutf-8で行う事を明示的に通知
 

- 参考記事
--[[Pythonプログラムの先頭行の #! シバン（Shebang）について>https://gammasoft.jp/python/python-shebang/]]


* import文の書き方 [#d1d45b71]
-一般的なimport文の参考
--[[Python from・importの基本的な使い方>https://pg-chain.com/python-from-import]] 

-自己モジュールをimportする際の参考
--Qiita:[[Python 3でのファイルのimportのしかたまとめ>https://qiita.com/karadaharu/items/37403e6e82ae4417d1b3]] 

例1. 同じディレクトリにあるファイル名(module)のインポート
 import module         #　
 
 module.func()         # モジュールの機能呼び出し

例2. 下位ディレクトリ(=dir1)にあるファイル名(=module)のインポート
-良い例1
 form dir1 import module
 
 module.func()         # モジュールの機能(=func())呼び出し

-良い例2
 import dir.module
 
 dir.module.func()     # モジュールの機能(=func())呼び出し



* PyDoc[#g07285ae]
-pydocとは？
python標準で付随するドキュメンテーションツールです。
Pythonモジュールから自動的にドキュメント(docstringを抽出）を生成します。生成されたドキュメントをテキスト形式でコンソールに表示したり、 Web ブラウザにサーバとして提供したり、HTMLファイルとして保存したりできます。

--公式：[[pydoc>https://docs.python.org/ja/3.7/library/pydoc.html]]

--参考：[[Python_ドキュメント生成>http://capm-network.com/?tag=Python_%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88%E7%94%9F%E6%88%90]]

* docstringの書き方 [#t7c4ed18]

-docstringの書き方
--[[Pythonでdocstringにテストコードを記述するdoctestの書き方、使い方>https://note.nkmk.me/python-doctest-example/]]

**googleスタイルの書き方 [#qca329ba]
-英語：[[Example Google Style Python Docstrings>https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html]]

-[[GoogleスタイルのPython Docstringsの例>http://www.sphinx-doc.org/ja/stable/ext/example_google.html]]

-[[NumPy および Google スタイルの docstring をドキュメントに取り込む>http://www.sphinx-doc.org/ja/stable/ext/napoleon.html]]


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



* 変数のスコープ [#e5428abc]

**注意点 [#q4d0d35f]
- Global変数とLocal変数に同じ名前を使った場合に注意が必要。　特にif __name__ == "__main__":　以下の変数を定義すると、グローバル変数定義となり、モジュール内ではちゃんと動作するが、モジュール外から呼ぶと変数がみつからずエラーとなる場合がある。　これを防ぐには if __name__ == "__main__":　以下には、特別な変数名(main_xx等）を使うか、または関数定義を別に行い、これをコールすればグローバル変数は汚染されずらくなる。

-参考記事
--[[Python: 関数のスコープは3層入れ子構造（ネスト）の具体例で理解しよう>https://snowtree-injune.com/2018/07/28/post-662/]]
--[[Pythonのスコープ（グローバル変数とローカル変数）のルール>https://www.headboost.jp/python-scope-global-local-variables/]]

--[[if __name__ == '__main__' の下にコードをダラダラと書く人、挙手しなさい>https://qiita.com/pashango2/items/57d8a08e53a4548fb5ad]]

---要点：　if __name__ == '__main__'下はグローバルスコープであり、そこで定義された変数は、すべてグローバル変数になる


* ロギング [#uf42f3da]
-ポイント：　loggerオブジェクトを使って、ログをとるのが基本。

*** 参考情報 [#q5fe731f]
-公式Web:[[Logging HOWTO>http://docs.python.jp/3/howto/logging.html#configuring-logging-for-a-library]]

-Qiita
--[[Pythonでロギングをきちんと>https://qiita.com/ryskiwt/items/3fe59abd1c92eaf5f85d]]
--[[ログ出力のための print と import logging はやめてほしい>https://qiita.com/amedama/items/b856b2f30c2f38665701]]

--[[ログ表示に便利！loggingモジュールを使ってみよう>http://www.sejuku.net/blog/23149]]



*FAQ & Tips [#a246f69c]

**Q.　Pythonで一定時間スリープしたい。 [#m14e9ac8]

>''Ans''　timeライブラリを利用する
-利用方法：　sleep関数を使う。利用方法は下記参照
 from time import sleep # sleepのみインポート
 sleep(3.5)  # 3.5秒停止
 別の書き方
 import time # モジュールインポート
 time.sleep(3)  # 3秒停止




**Q.　CSVのファイル書き込み時に、余計な空行が出力されるのを防ぎたい [#vda1f783]

>''Ans''　open('sample2.csv', 'w', newline='') でnewlineを使う ※　Windowsではopen関数にnewlineパラメータが必要
-利用方法：　下記参照

 #空行を挟んでしまうパターン
 import csv
 outputdata = [[1, 2, 3, 4], [2, 3, 4, 5], [3, 4, 5, 6]]
 with open('sample1.csv', 'w') as f:
    writer = csv.writer(f)
    writer.writerows(outputdata)
 
 #空行を挟まないパターン
 import csv
 outputdata = [[1, 2, 3, 4], [2, 3, 4, 5], [3, 4, 5, 6]]
 with open('sample2.csv', 'w', newline='') as f:
    writer = csv.writer(f)
    writer.writerows(outputdata)

-参照情報
--[[pythonでcsvファイルを整形したいが、一行間隔で空行を出力してしまいハマった話>http://helloworldryo.hatenablog.com/entry/2014/05/07/031628]]
--[[CSVなどのファイルを色々な方法で編集しよう>http://www.sejuku.net/blog/23514]]


**Q.　リトライ制御を簡単に行いたい[#vda1f783]

>''Ans''　使用する関数にデコレータで利用できるretryパッケージを使う
-利用方法：　利用方法は下記参照
-注意：　未検証
-参照情報
--[[Pythonでリトライ処理を考える>http://uyamazak.hatenablog.com/entry/2017/01/17/170235]]


**Q.　TypeError: 'xxx' object is not callableが発生する。 [#f8538269]

>''Ans''　クラス内の変数名と関数名が同じになっていないかチェックする
-原因：　クラス内変数(self.xxx)と関数名(def xxx())が同じ場合、関数xxを呼び出しているつもりでも、変数がアクセスされ、上記エラーとなる場合がある。　意外とわかりずらいので注意。
-解決策：　どちらかの名前を変更する。
