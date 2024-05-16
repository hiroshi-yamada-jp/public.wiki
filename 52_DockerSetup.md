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
| [Linux インストール後の作業](https://matsuand.github.io/docs.docker.jp.onthefly/engine/install/linux-postinstall/)

### WSL(Ubuntu 22.04/20.04)
公式資料を参照
- 追加参考:Zenn:[WSL(Ubuntu)にDocker環境を構築する](https://zenn.dev/thyt_lab/articles/fee07c278fcaa8)

### Ubuntu(22.04)
公式資料を参照


