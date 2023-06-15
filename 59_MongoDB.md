## 公式サイト
- [MongoDB](https://www.mongodb.com/)
| [DOCS](https://www.mongodb.com/docs/)

## 参考文献
- [PythonでMongoDBを操作する(PyMongo)](https://python-work.com/pymongo/)

## Install

### MongoDB Install on WSL Ubuntu

1. パッケージのインストール
```bash
$ sudo apt update && sudo apt -y install mongodb
$ mongod --version
```

2. サービスを起動し、動作確認
```bash
# サービスを起動しサービス起動状態を確認
$ sudo service mongodb restart     # start/stop/restart等が利用可能
$ sudo service mongodb status
```


