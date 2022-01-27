## 参考情報
- [curlコマンドの使い方(HTTPリクエスト)](https://www.wakuwakubank.com/posts/800-linux-network-curl/)
: 評価：★★★ HTTPリクエスト系のcurl利用方法を網羅
- [逆引きcurlコマンドのオプション一覧](https://www.setouchino.cloud/blogs/99)
: 評価：★★★ 用途に応じたオプション説明。わかりやすい
- [curlコマンド](http://unix.oskp.net/linux_command/curl.html)

## Curl利用方法

```
$ curl localhost:8080 -I -v
$ curl localhost:5000
$ curl -X GET localhost:5000/<endpoint>
$ curl -X POST localhost:5000/<endpoint>
$ curl -X POST -H 'Content-Type:application/json' -I -v localhost:5000/<endpoint>

-よく使うオプション
> -d, --data <data>   HTTP POST data
> -I, --head          Show document info only
> -H, --header <header/@file> Pass custom header(s) to server
> -l, --list-only     List only mode
> -o, --output <file> Write to file instead of stdout
> -v, --verbose       Make the operation more talkative
> -V, --version       Show version number and quit
> -X, --request <command=GET/POST/DELETE/PUT> Specify request command to use
```
## Windows文字化け対策

```
$ chcp 65001 : UTF-8 表示モードに変更
$ chcp 932 : SJIS 表示モードに戻す
```