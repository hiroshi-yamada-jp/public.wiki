# SSH接続

## WindowsからSSH接続

### sshコマンド
```
# ユーザー名とパスワードを使用して接続
> ssh user-name@host-address
 or
> ssh host-address -l user-name

# キーペアを使用して接続
> ssh -i /.ssh/id_rsa user-name@host-address
```

### 参考情報
- [Windows10に標準搭載されているOpenSSHクライアントを使う](https://4thsight.xyz/2783)
- [SSH　踏み台サーバーを経由してSSH接続（多段SSH）](http://www.ajisaba.net/server/ssh/ssh_multistage.html)
- [Windows で SSH](https://www.media.hiroshima-u.ac.jp/services/web/login/windows-ssh/)
- [RLoginで踏み台経由でログインする](https://nekodeki.com/rlogin%E3%81%A7%E8%B8%8F%E3%81%BF%E5%8F%B0%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%99%E3%82%8B/)
