## 公式サイト

### Redis
- [Redis](https://redis.io/)

### MongoDB
- [MongoDB](https://www.mongodb.com/)


## Install

### Redis Install on WSL Ubuntu
- 参考: Zenn:[WSL上でRedisを使うメモ](https://zenn.dev/kz_avant_prtmps/articles/85c4401642bbe9)

1. パッケージをインストールし、動作確認
```bash
$ sudo apt update && sudo apt -y install redis-server
$ redis-server --version

# サービスを起動し状態確認
$ sudo service redis-server restart     # start/stop/restartが利用可能
$ sudo service redis-server status

# redis-cliw起動し、動作確認
$ redis-cli
127.0.0.1:6379> ping
PONG
```


