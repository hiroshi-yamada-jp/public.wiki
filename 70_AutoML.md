# 各種AutoML比較

-Qiita: [AutoMLのライブラリに関する私的メモ](https://qiita.com/dyamaguc/items/e89f076dcdb716c5e16b)
: 主要AutoMLの比較

## Auto-sklearn
- 公式(英語：[Auto-Sklearn](https://www.automl.org/automl/auto-sklearn/)
- Github:[auto-sklearn](https://automl.github.io/auto-sklearn/master/)

-Note: Windows環境では動作しない

### Ubuntu WSL2 Install
```
pip3 install auto-sklearn
# Ubuntuの場合
sudo apt-get install build-essential swig python3-dev
```

### お試し結果

```python3
import autosklearn.classification
import sklearn.model_selection
import sklearn.datasets
import sklearn.metrics

if __name__ == "__main__":
    X, y = sklearn.datasets.load_digits(return_X_y=True)
    X_train, X_test, y_train, y_test = sklearn.model_selection.train_test_split(X, y, random_state=1)
    automl = autosklearn.classification.AutoSklearnClassifier()
　　# 以下のコードで止まり、終了しない
    automl.fit(X_train, y_train)
    y_hat = automl.predict(X_test)
    print("Accuracy score", sklearn.metrics.accuracy_score(y_test, y_hat))
```

