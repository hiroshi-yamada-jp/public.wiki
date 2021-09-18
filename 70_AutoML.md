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

### 実行結果:OK
```python3
# External library
from pycaret.datasets import get_data
from pycaret.regression import *
#　library
import pprint

# bostonのデータ取得
data = get_data('boston')
print(F"data:{type(data)}\n{data}")

# 前処理
expression = setup(data, target='medv', silent=True)
print(F"expression:{type(expression)}")
pprint.pprint(expression)

#  モデルの比較
best_model = compare_models()
print(F"best_model:{type(best_model)}\n{best_model}")

# ベストモデルのハイパーパラメーターをチューニング
model = create_model(best_model)
tuned_model = tune_model(model)
print(F"tuned_model:{type(tuned_model)}\n{tuned_model}")

# 結果をグラフ表示: これは、動作できない
# plot_model(tuned_model, plot = 'auc')
# plot_model(tuned_model, plot='pr')
#interpret_model(tuned_model)

# 推論する
test_pred = predict_model(tuned_model)
print(F"test_pred:{type(test_pred)}\n{test_pred}")

test_pred['type'] = 'single'
print(test_pred[['type', 'medv', 'Label']].head(10))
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

