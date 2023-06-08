## 公式サイト
- [Redis](https://redis.io/)
| [DOCS](https://redis.io/docs/)
| [COMMAND](https://redis.io/commands/)

## 参考文献
- [redisドキュメント日本語訳](http://redis.shibu.jp/index.html)
| [コマンドリファレンス](http://redis.shibu.jp/commandreference)

## Install

### Redis Install on WSL Ubuntu
- 参考: Zenn:[WSL上でRedisを使うメモ](https://zenn.dev/kz_avant_prtmps/articles/85c4401642bbe9)

1. パッケージのインストール
```bash
$ sudo apt update && sudo apt -y install redis-server
$ redis-server --version
```

2. サービスを起動し、動作確認
```bash
# サービスを起動しサービス起動状態を確認
$ sudo service redis-server restart     # start/stop/restartが利用可能
$ sudo service redis-server status
 * redis-server is running
# redis-cliを起動し、動作確認
$ redis-cli
127.0.0.1:6379> ping
PONG
```

## redis-cli

### 参考文献
-  [コマンドリファレンス](http://redis.shibu.jp/commandreference/)
- Qiita:[redis-cli コマンド操作まとめ](https://qiita.com/rubytomato@github/items/d66d932959d596876ab5)

