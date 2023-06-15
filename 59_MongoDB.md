## 公式サイト
- [MongoDB](https://www.mongodb.com/)
| [DOCS](https://www.mongodb.com/docs/)

## 参考文献
- [[Python][WSL] Python から MongoDB を操作する](https://garivinegar.com/python-wsl-mongodb/)

## Install

### Redis Install on WSL Ubuntu
- 参考: Zenn:[WSL上でRedisを使うメモ](https://zenn.dev/kz_avant_prtmps/articles/85c4401642bbe9)

1. パッケージのインストール
```bash
$ sudo apt update && sudo apt -y install mongodb
$ mongod --version
```

2. サービスを起動し、動作確認
```bash
# サービスを起動しサービス起動状態を確認
$ sudo service mongodb restart     # start/stop/restartが利用可能
$ sudo service mongodb status
```


