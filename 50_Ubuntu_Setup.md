## Ubuntu初期設定
- 参考情報:[WSL2上のUbuntuで最初にする作業まとめ](https://qiita.com/nab/items/18b5b6092ae0fc31a457)

1. ubuntu起動
2. proxy設定を必要に応じて実施: 設定方法はTips参照
3. パッケージ更新
```bash
sudo apt update && sudo apt upgrade -y
sudo apt autoremove -y
```

4.各種パッケージのインストール

> 4-1: Pyhon環境構築: [[20_Python環境構築]]参照

> 4-2: docker環境構築: [[52_DockerSetup]]参照

> 4-3: 各種DB環境構築: 各DB項目を参照

## Tips

### Q. Linux(Ubuntu)のProxy環境の初期設定方法は ?
- Ans. 下記ファイルにProxy環境を設定する

#### /etc/apt/apt.conf
```console
Acquire::http::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
Acquire::https::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
Acquire::ftp::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
```

#### ~/.bashrc or .profile
```console
function proxy_on(){
  # 認証が必要なプロキシ
  PROXY="http://<user>:<pwd>@xxx.proxy.com:8080/"
  export http_proxy=$PROXY
  export https_proxy=$PROXY
  export ftp_proxy=$PROXY
  export no_proxy="localhost,127.0.0.1"
  # 大文字しか認識しないプログラム用設定
  export HTTP_PROXY=$PROXY
  export HTTPS_PROXY=$PROXY
  export FTP_PROXY=$PROXY
  export NO_PROXY="localhost,127.0.0.1"
}
proxy_on
```

#### ~/.curlrc
```console
proxy="http://<user>:<pwd>@xxx.proxy.com:8080/"
```

#### ~/.wgetrc
```console
http_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
https_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
ftp_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
```

#### ~/.wgetrc
```console
http_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
https_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
ftp_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
```

### Q. Linux(Ubuntu)のDocker用のProxy環境の初期設定方法は ?
- Ans. 下記ファイルにProxy環境を設定する

#### /etc/systemd/system/docker.service.d/http-proxy.conf
```console
# ディレクトリの確認（なければ作成）
sudo mkdir /etc/systemd/system/docker.service.d
# ファイルの作成
cd /etc/systemd/system/docker.service.d/
sudo nano http-proxy.conf
(ファイル内容の作成)
# 作成ファイルの確認
cat http-proxy.conf
[Service]
Environment = 'http_proxy=http://<user>:<pwd>@xxx.proxy.com:8080' 'https_proxy=http://<user>:<pwd>@xxx.proxy.com:8080'
```

#### ~/.docker/config.json
```console
{
 "proxies":
 {
   "default":
   {
     "httpProxy": "http://<user>:<pwd>@xxx.proxy.com:8080",
     "httpsProxy": "http://<user>:<pwd>@xxx.proxy.com:8080",
     "noProxy": "localhost,127.0.0.0/8"
   }
 }
}
```

### Q. WSLのUbuntu20.04 LTSをUbuntu 22.04 LTSに更新したい場合は?
-Ans:[【WSL2】Ubuntu 20.04.4 LTSを22.04 LTS へアップグレードした](https://zenn.dev/ryuu/articles/upgrade-ubuntu2204-wsl)を参照のこと

#### 要点:下記操作で成功

```bash
# 事前準備
cat /etc/os-release
sudo apt update && sudo apt upgrade
# ディストリビューションのアップグレードを確認するために必要なパッケージをインストール
sudo apt dist-upgrade && sudo apt install update-manager-core
# 以下のファイルでPrompt=ltsとなっていることを確認
sudo cat /etc/update-manager/release-upgrades
# Upgradeの実行（時間が少しかかる): 途中で実行確認メッセージがでるので、yで実行する
sudo do-release-upgrade -d
```

### Q.　Linuxサーバ(Ubuntu)の固定IP addressの設定方法は？
- Ans:/etc/netplan/00-installer-config.yamlファイルでnetplansを設定:[Ubuntu22.04で固定IPの設定やDNSの変更をする (netplan)](https://tex2e.github.io/blog/linux/ubuntu-netplan)を参照

```text
# /etc/netplan/00-installer-config.yamlファイル例
 # addressesで自分自身の静的IPアドレスを指定
 # nameserversで接続先DNSサーバの一覧を指定
 # routesでデフォルトゲートウェイを指定　
# 以下設定内容例
network:
  ethernets:
    ens160:
      addresses:
      - 172.xx.xx.177/24
      nameservers:
        addresses:
          - 172.17.xx.251
          - 172.17.xx.240
        search: []
      routes:
      - to: default
        via: 172.17.xx.1
  version: 2
```


