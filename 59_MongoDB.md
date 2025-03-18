## 公式サイト
- [MongoDB](https://www.mongodb.com/)
| [DOCS](https://www.mongodb.com/docs/)

## 参考文献
- [PythonでMongoDBを操作する(PyMongo)](https://python-work.com/pymongo/)
- Qiita:[mongoDBチートシート「基本操作」](https://qiita.com/sho_U/items/83c88bf7d7b8d4607b05)
- わくわくBank:[MongoDBデータ操作(DB, Collection, Document)](https://www.wakuwakubank.com/posts/784-server-mongodb-introduction/)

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


