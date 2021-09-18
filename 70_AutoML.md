# 各種AutoML比較

-Qiita: [AutoMLのライブラリに関する私的メモ](https://qiita.com/dyamaguc/items/e89f076dcdb716c5e16b)
: 主要AutoMLの比較

## PyCaret
- 公式(英語：[PyCaret](https://pycaret.org/)
- Github:[pycaret](https://github.com/pycaret/pycaret)
- Note: Windows環境では動作しない

### Ubuntu WSL2 Install
```bash
pip3 install pycaret
```

### 実行結果
```python3
# External library
from sklearn import datasets
from sklearn import model_selection
from sklearn import metrics
import autosklearn.classification

# データ取得
X, y = datasets.load_digits(return_X_y=True)
# データを分割
X_train, X_test, y_train, y_test = model_selection.train_test_split(X, y, random_state=1)
print(F"X_train:{type(X_train)}\n{X_train}")
print(F"X_test:{type(X_test)}\n{X_test}")
# モデル構築

automl = autosklearn.classification.AutoSklearnClassifier()
print(F"automl:{type(automl)}\n{automl}")
"""実行結果
automl:<class 'autosklearn.estimators.AutoSklearnClassifier'>
AutoSklearnClassifier()
"""

# **以下のコードで止まり、終了しない**
automl.fit(X_train, y_train)

# 予測実施
y_hat = automl.predict(X_test)

# 予測結果の評価
score = metrics.accuracy_score(y_test, y_hat)
print(F"Accuracy score:{score}\t{type(score)}")

```

## Auto-sklearn
- 公式(英語：[Auto-Sklearn](https://www.automl.org/automl/auto-sklearn/)
- Github:[auto-sklearn](https://automl.github.io/auto-sklearn/master/)
- Note: Windows環境では動作しない

### Ubuntu WSL2 Install
```bash
pip3 install auto-sklearn
# Ubuntuの場合
sudo apt-get install build-essential swig python3-dev
```

### 実行結果: NG
```python3
# External library
from sklearn import datasets
from sklearn import model_selection
from sklearn import metrics
import autosklearn.classification

# データ取得
X, y = datasets.load_digits(return_X_y=True)
# データを分割
X_train, X_test, y_train, y_test = model_selection.train_test_split(X, y, random_state=1)
print(F"X_train:{type(X_train)}\n{X_train}")
print(F"X_test:{type(X_test)}\n{X_test}")
# モデル構築

automl = autosklearn.classification.AutoSklearnClassifier()
print(F"automl:{type(automl)}\n{automl}")
"""実行結果
automl:<class 'autosklearn.estimators.AutoSklearnClassifier'>
AutoSklearnClassifier()
"""

# **以下のコードで止まり、終了しない**
automl.fit(X_train, y_train)

# 予測実施
y_hat = automl.predict(X_test)

# 予測結果の評価
score = metrics.accuracy_score(y_test, y_hat)
print(F"Accuracy score:{score}\t{type(score)}")
```

