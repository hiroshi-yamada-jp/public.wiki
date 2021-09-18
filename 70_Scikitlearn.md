# 参考リンク

- 公式（英): [scikit-learn](https://scikit-learn.org)
  | [User Guide](https://scikit-learn.org/stable/user_guide.html)
  - [Choosing the right estimator](https://scikit-learn.org/stable/tutorial/machine_learning_map/)

- Github: [scikit-learn]https://github.com/scikit-learn/scikit-learn)

- Wikipedia:[scikit-learn](https://ja.wikipedia.org/wiki/Scikit-learn)

- [codExa](https://www.codexa.net/)
  - [scikit-learn 入門：6つの機能と分類・回帰の実装方法を徹底解説](https://www.codexa.net/scikit-learn-intro/)

### アルゴリズム選択
- Qiita:[scikit-learn「アルゴリズム・チートシート」の全手法を実装・解説してみた]()

- Front: Scikit-Learn のチート・シートに沿って機械学習

# 概要

Pythonのオープンソース機械学習ライブラリ。様々な分類、回帰、クラスタリングのアルゴリズムを備えており、Python数値計算ライブラリのNumPyとSciPyとやり取りするよう設計されている。

**主要アルゴリズム**
- サポートベクターマシン(SVM)
- ランダムフォレスト(RandomForest)
- Gradient Boosting
- k近傍法
- DBSCAN等

**特徴**

- アルゴリズムが豊富かつ使いやすい
- アルゴリズムチートシートを参考に、簡単に適切な手法を選択できる
- サンプルのデータセットが用意されている
- 公式サイトの解説が丁寧で便利

**対応パターン**

- 回帰：教師あり学習。データセットを学習して、新たな入力に対する出力の数値を予測する手法
- 分類：教師あり学習。データセットを学習して、新たな入力に対する出力ラベルを予測する手法
- クラスタリング：教師なし学習。データの特徴から関連の深いデータや類似データを見つけ、クラスターに分ける（グルーピングする）手法
- 次元削減： 教師なし学習の一種。データセットの特徴量同士の関係を学習し、より簡潔かつ効率的に特徴量の情報を表現するために、新たな特徴量を計算して特徴量の数（次元数）を削減する手法

**機能**
- データの前処理:

機械学習が正しく実行されるためのデータの数値変換。　適切な前処理により、特定の特徴量が学習結果に過大な影響を与えることなどを防ぐことが可能

- モデルの評価と選択：　

様々な手法・モデルで機械学習を実装できるため、モデルを正しく評価して、どのモデルを使うのか選択する必要がある。
scikit-learnには、各種評価指標を簡単に算出したり、ハイパーパラメータをチューニングするための機能が備わっています

