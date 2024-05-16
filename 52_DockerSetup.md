- Docker ドキュメント日本語化プロジェクト:[TOP](https://docs.docker.jp/index.html)
 | [逆引きガイド](https://docs.docker.jp/guide.html)
 | [Dockerfile リファレンス](https://docs.docker.jp/engine/reference/builder.html)
  - [Docker Desktop](https://docs.docker.jp/desktop/toc.html)
  - [Docker Engine](https://docs.docker.jp/engine/toc.html)
  - [Docker Compose](https://docs.docker.jp/compose/toc.html)


## Windows
### Dockerインストール
- 参考:[Windows に Docker Desktop をインストール](https://docs.docker.jp/desktop/windows/install.html)

```
Step1. Docker Desktop Installerを公式サイトからダウンロードして実行
Step2. Proxy環境の場合、Docker Desktopを起動してproxyサーバの設定を行う
  - settiongs(歯車アイコン) > Resources > PROXIESの画面を選択
  - Manual Proxy configurationを有効にして、proxyの設定を行う 例：http://proxy.com:8080
  - proxyを設定しないドメインを指定する　例；localhost
Step3. ターミナルから以下のコマンドを実行し、動作確認
> docker -v   # バージョンの確認
> docker run hello-world # コンテナアクセスの確認
```
## Linux Ubuntu
参考
- 公式：[Docker Engine インストール（Ubuntu 向け）](https://matsuand.github.io/docs.docker.jp.onthefly/engine/install/ubuntu/)
| [Docker Engine インストール（Ubuntu 向け）](https://matsuand.github.io/docs.docker.jp.onthefly/engine/install/ubuntu/)

### WSL(Ubuntu 22.04/20.04)
下記資料を参照
- 公式：[Docker Engine インストール（Ubuntu 向け）](https://matsuand.github.io/docs.docker.jp.onthefly/engine/install/ubuntu/)
- 参考:Zenn:[WSL(Ubuntu)にDocker環境を構築する](https://zenn.dev/thyt_lab/articles/fee07c278fcaa8)

### Ubuntu(22.04)
下記資料を参照
- 公式：[Docker Engine インストール（Ubuntu 向け）](https://matsuand.github.io/docs.docker.jp.onthefly/engine/install/ubuntu/)
- Zenn:[Ubuntu22.04にDockerをインストール](https://zenn.dev/rg687076/articles/ac8c4f7e592e57)
- [Ubuntu 22.04にdockerをインストールする](https://higmasan.com/docker/ubuntu-20-04%E3%81%ABdocker%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B/)

