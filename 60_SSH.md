## WindowsからSSH接続

### 参考情報
- [Windows10に標準搭載されているOpenSSHクライアントを使う](https://4thsight.xyz/2783)
- [SSH　踏み台サーバーを経由してSSH接続（多段SSH）](http://www.ajisaba.net/server/ssh/ssh_multistage.html)

### 接続手順

```cmd
# Step1. 踏み台への接続確認
> ssh {踏み台サーバのアドレス} -l {踏み台サーバのログインユーザ名}　　# user/password認証の場合
> ssh -i /.ssh/id_rsa {ログインユーザ名}@h{踏み台サーバのアドレス} 　　# RSAキーペア認証の場合
# Step2. ターゲットホストへの接続確認　※　上記踏み台ログインした状態から実行
> ssh {target_address} -l {target_login_user}　　# user/password認証の場合
> ssh {target_address} -l {target_login_user} -p  {target_port}　　# user/password認証で接続先port番号がデフォルト以外の場合
```

```cmd
# Step3. 接続確認出来たら、~/.ssh/configファイルに以下を設定（新規作成）する

# 踏み台のホスト名(任意名)
Host bastion
  # 踏み台サーバのパブリックIP
  HostName xxx.xxx.xxx.xxx
  # sshポート番号(省略可能)
  Port 22
  # 踏み台サーバのログインユーザ名
  User user1
  # ローカル端末に保存した、踏み台サーバの秘密鍵の保管場所
  IdentityFile ~/.ssh/id_rsa
　# 端末タイムアウト接続の防止
  ServerAliveInterval 600
  TCPKeepAlive yes

# 接続先のホスト名(任意名で複数設定も可能)
Host svr1
  # 接続先ホストのプライベートIP
  HostName xxx.xxx.xxx.xxx
  # sshポート番号(省略可能)
  Port 22
  # 接続先ホストのログインユーザ名
  User user2
  # 踏み台サーバ経由のログイン設定
  ProxyCommand ssh bastion -W %h:%p
  # ローカル端末に保存した、踏み台サーバの秘密鍵の保管場所
  IdentityFile ~/.ssh/id_rsa

# Step4. サーバへ接続する
> ssh svr1
```

## RloginによるSSH接続

### 参考資料
- 公式：[[RLogin]](https://kmiya-culti.github.io/RLogin/)

- [RLoginで踏み台経由でログインする](https://nekodeki.com/rlogin%E3%81%A7%E8%B8%8F%E3%81%BF%E5%8F%B0%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%99%E3%82%8B/)
- [WindowsからSSHでサーバに接続する方法(RLogin利用)](https://blog.proglus.jp/520/)
- [pemファイルとppkファイルの相互変換](https://ryoheihey.com/pem-ppk-2/525/)
- Qiita:[ssh公開鍵認証設定まとめ](https://qiita.com/ir-yk/items/af8550fea92b5c5f7fca)
