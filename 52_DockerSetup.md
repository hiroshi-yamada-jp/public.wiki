- 公式(英): [Docker Desktop for Windowsユーザーマニュアル](https://docs.docker.com/docker-for-windows/)
- Docker ドキュメント日本語化プロジェクト: [Top](https://docs.docker.jp/)
|　[逆引きガイド](https://docs.docker.jp/guide.html)
|  [DockerDesktop](https://docs.docker.jp/desktop/toc.html)


## Windows 10 : Docker Desktop インストール
- [Windows に Docker Desktop をインストール](https://docs.docker.jp/desktop/windows/install.html)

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

## WSL(Ubuntu): dockerインストール(2024年度版)
下記資料を参照
- Zenn:[WSL(Ubuntu)にDocker環境を構築する](https://zenn.dev/thyt_lab/articles/fee07c278fcaa8)


## Linux: dockerインストール
下記資料を参照
- 公式：[Docker Engine インストール（Ubuntu 向け）](https://matsuand.github.io/docs.docker.jp.onthefly/engine/install/ubuntu/)
- Qiita:[Ubuntu で Docker のインストール](https://qiita.com/tf63/items/c21549ba44224722f301)
- DigitalOcean:[Ubuntu 20.04へのDockerのインストールおよび使用方法](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04-ja)
- [Ubuntu 20.04 LTS に Docker をインストールする](https://www.softek.co.jp/SID/support/sidfmvm/guide/install-docker-ubuntu2004.html)
