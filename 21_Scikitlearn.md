## 参考

- 公式（英): [scikit-learn](https://scikit-learn.org)
  | [User Guide](https://scikit-learn.org/stable/user_guide.html)
  - [Choosing the right estimator](https://scikit-learn.org/stable/tutorial/machine_learning_map/)

- Github: [scikit-learn](https://github.com/scikit-learn/scikit-learn)

- Wikipedia: [scikit-learn](https://ja.wikipedia.org/wiki/Scikit-learn)

## 外部リンク

- codExa: [scikit-learn 入門：6つの機能と分類・回帰の実装方法を徹底解説](https://www.codexa.net/scikit-learn-intro/)
- VG: 自調自考の旅:[サイトマップ](https://own-search-and-study.xyz/%e3%82%b5%e3%82%a4%e3%83%88%e3%83%9e%e3%83%83%e3%83%97/)
：実装に役立つリンク

- 公式（英): [scikit-learn](https://scikit-learn.org)
  | [User Guide](https://scikit-learn.org/stable/user_guide.html)
  - [Choosing the right estimator](https://scikit-learn.org/stable/tutorial/machine_learning_map/)

- Github: [scikit-learn](https://github.com/scikit-learn/scikit-learn)

- Wikipedia: [scikit-learn](https://ja.wikipedia.org/wiki/Scikit-learn)

### 参考記事


- [機械学習のライブラリ！scikit-learnとは](https://techacademy.jp/magazine/17375)

### 実装に役立つリンク
- VG: 自調自考の旅:[サイトマップ](https://own-search-and-study.xyz/%e3%82%b5%e3%82%a4%e3%83%88%e3%83%9e%e3%83%83%e3%83%97/)

# 概要

**概要**

Pythonのオープンソース機械学習ライブラリ。様々な分類、回帰、クラスタリングのアルゴリズムを備えており、Python数値計算ライブラリのNumPyとSciPyとやり取りするよう設計されている。

**対応パターンと主要アルゴリズム**

- 回帰：教師あり学習。データセットを学習して、新たな入力に対する出力の数値を予測する手法
- 分類：教師あり学習。データセットを学習して、新たな入力に対する出力ラベルを予測する手法
- クラスタリング：教師なし学習。データの特徴から関連の深いデータや類似データを見つけ、クラスターに分ける（グルーピングする）手法
- 次元削減： 教師なし学習の一種。データセットの特徴量同士の関係を学習し、より簡潔かつ効率的に特徴量の情報を表現するために、新たな特徴量を計算して特徴量の数（次元数）を削減する手法。

詳細は、参考記事欄を参照

## モデル作成手順
1. データの準備
2. データの前処理
3. 予測モデルの作成と評価
4. 実データを使って予測実施

詳細は、下記記事を参照
- [scikit-learnの使い方【基礎から全て解説】](https://obgynai.com/machine-learning-scikit-learn/)

### データの準備

- sklearnモジュール：7. Dataset loading utilities
- 使い方:下記参照
  - note.nkmk.me:[scikit-learnのサンプルデータセットの一覧と使い方](https://note.nkmk.me/python-sklearn-datasets-load-fetch/)

### データの前処理:機械学習が正しく実行されるためのデータ変換処理
- sklearnモジュール：6. Dataset transformations　6.3 preprocessing他
- 使い方:下記参照
  - [scikit-learn数値系特徴量の前処理まとめ](https://qiita.com/FukuharaYohei/items/7508f2146c63ffe16b1e)
  - VG: 自調自考の旅:[Sklearnのpreprocessingの全メソッドを解説](https://own-search-and-study.xyz/2016/11/23/sklearn%E3%81%AEpreprocessing%E3%81%AE%E5%85%A8%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%82%92%E8%A7%A3%E8%AA%AC/)  


### 予測モデルの作成と評価:変換データを使って予測モデルを作成し、どのモデルが最適か評価する
- sklearnモジュール：3. Model selection and evaluation
- 使い方:下記参照
  - [特徴量選択（feature selection）方法３選](https://lunarwoffie.com/ja/3feature-selection-algo-jp/)
  - [第３回「モデル選択と評価」](https://kakedashi-engineer.appspot.com/2020/03/04/scikit-learn-3/)
  - [scikit-learn でクラス分類結果を評価する](https://pythondatascience.plavox.info/scikit-learn/%E5%88%86%E9%A1%9E%E7%B5%90%E6%9E%9C%E3%81%AE%E3%83%A2%E3%83%87%E3%83%AB%E8%A9%95%E4%BE%A1)　: クラス分類結果の評価指標の使い方

### 実データを使って予測実施