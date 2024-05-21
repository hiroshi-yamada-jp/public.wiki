- Docker ドキュメント日本語化プロジェクト:[TOP](https://docs.docker.jp/index.html)
 | [逆引きガイド](https://docs.docker.jp/guide.html)
 | [Dockerfile リファレンス](https://docs.docker.jp/engine/reference/builder.html)
  - [Docker Desktop](https://docs.docker.jp/desktop/toc.html)
  - [Docker Engine](https://docs.docker.jp/engine/toc.html)
  - [Docker Compose](https://docs.docker.jp/compose/toc.html)


## Windows
### Dockerインストール
- 参考:[Windows に Docker Desktop をインストール](https://docs.docker.jp/desktop/windows/install.html)

```text
Step1. Docker Desktop Installerを公式サイトからダウンロードして実行
Step2. Proxy環境の場合、Docker Desktopを起動してproxyサーバの設定を行う
  - settiongs(歯車アイコン) > Resources > PROXIESの画面を選択
  - Manual Proxy configurationを有効にして、proxyの設定を行う 例：http://proxy.com:8080
  - proxyを設定しないドメインを指定する　例；localhost
Step3. ターミナルから以下のコマンドを実行し、動作確認
> docker -v   # バージョンの確認
> docker run hello-world # コンテナアクセスの確認
```

## Linux
参考
- 公式：[Docker Engine インストール（Ubuntu 向け）](https://matsuand.github.io/docs.docker.jp.onthefly/engine/install/ubuntu/)
| [Linux インストール後の作業](https://matsuand.github.io/docs.docker.jp.onthefly/engine/install/linux-postinstall/)

#### Ubuntu 22.04/20.04/24.4 (WSL Ubuntuも共通）

詳細は公式資料参照:以下抜粋
```text
Step1. リポジトリのセットアップ
sudo apt update
sudo apt install ca-certificates curl gnupg lsb-release
# Docker の公式 GPG 鍵を追加
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
# 安定版（stable）リポジトリをセットアップ
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

Step2. Docker Engine のインストール
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin

Step3. root ユーザー以外でも Dockerを実行可能に設定する
sudo groupadd docker
sudo usermod -aG docker $USER
# いったんログアウトし、再ログインすることで、設定を反映する

Step4. ユーザモードでのDocker起動テスト
docker -v
docker ps -a
docker run hello-world
```


