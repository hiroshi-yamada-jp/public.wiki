## 参考文献
- 公式(英): [Docker Desktop for Windowsユーザーマニュアル](https://docs.docker.com/docker-for-windows/)
- 公式: [Docker ドキュメント日本語化プロジェクト](https://docs.docker.jp/)
  - [Docker ドキュメント逆引きガイド](https://docs.docker.jp/guide.html)

- Qiita: [dockerコマンド一覧](https://qiita.com/suzukihi724/items/961112f6578a60dd6266)
- [Docker](hhttps://www.memotansu.jp/category/docker/)
 ※　各コマンドの使い方が実例付きで掲載
- [docker execコマンドの使い方](https://www.memotansu.jp/docker/591/)

## Docker セットアップ
- Qiita: [【入門】はじめての Docker Desktop for Windows のインストールと CentOS の仮想環境構築のセットアップ](https://qiita.com/gahoh/items/7b21377b5c9e3ffddf4a)

### Windows上でのDocker Desktop
1. Docker Desktopを公式サイトからダウンロードしてインストール
2. Proxy環境の場合、proxyサーバの設定を行う
  - タスクトレイのDockerアイコンからsettiongsをクリックし起動する。
  - Resources > PROXIESの画面を選択
  - Manual Proxy configurationを有効にして、proxyの設定を行う 例：http://proxy.com:8080
  - proxyを設定しないドメインを指定する　例；localhost
3. 動作確認
```
> docker -v   # バージョンの確認
> docker run hello-world # コンテナアクセスの確認
```
  
### Linux環境でのセットアップ

1. docker インストール 参考資料：https://docs.docker.com/engine/install/ubuntu/
- 実施例
   ```
   sudo -s
   apt-get update
   apt-get remove docker docker-engine docker.io containerd runc
   apt-get install     apt-transport-https     ca-certificates     curl     gnupg-agent     software-properties-common
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
      $(lsb_release -cs) \
      stable"
   apt-get update
   apt-get install docker-ce docker-ce-cli containerd.io
   ```
2. docker-compose インストール 参考資料：https://docs.docker.com/compose/install/
- 実施例

```shell
   sudo -s
   curl -L "https://github.com/docker/compose/releases/download/1.26.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   chmod +x /usr/local/bin/docker-compose
```

## Docker 管理コマンド
```
docker version          # バージョン情報の表示
docker system info      # Docker 実行環境の表示
docker system df        # 各Dockerイメージのディスク利用状況の表示
docker info             # Docker インストールに関するシステム情報を表示

Management Commands:
  app*        Docker Application (Docker Inc., v0.8.0)
  builder     Manage builds
  buildx*     Build with BuildKit (Docker Inc., v0.3.1-tp-docker)
  config      Manage Docker configs
  container   Manage containers
  context     Manage contexts
  image       Manage images
  manifest    Manage Docker image manifests and manifest lists
  mutagen*    Synchronize files with Docker Desktop (Docker Inc., testing)
  network     Manage networks
  node        Manage Swarm nodes
  plugin      Manage plugins
  secret      Manage Docker secrets
  service     Manage services
  stack       Manage Docker stacks
  swarm       Manage Swarm
  system      Manage Docker
  trust       Manage trust on Docker images
  volume      Manage volumes
```

## Docker イメージ管理コマンド
```
docker pull [オプション] イメージ名[:タグ名]  # リポジトリよりDockerイメージをローカル環境に取得する
> docker pull python:3.8        # python3.8 のイメージを取得

docker images               # 取得イメージを一覧表示
>docker images
REPOSITORY      TAG         IMAGE ID        CREATED         SIZE
python         latest       a7cda474cef4    7 weeks ago     882MB
ubuntu         18.04        6526a1858e5d    2 months ago    64.2MB

docker rmi <イメージID>      # 取得しているイメージを削除
docker history <イメージID>      # イメージの履歴表示
docker inspect <コンテナID>     # コンテナの詳細情報を表示


備考　一覧
Commands:
  build       Build an image from a Dockerfile
  history     Show the history of an image：イメージの履歴表
  import      Import the contents from a tarball to create a filesystem image
  inspect     Display detailed information on one or more images：コンテナの詳細情報を表：
  load        Load an image from a tar archive or STDIN
  ls          List images
  prune       Remove unused images
  pull        Pull an image or a repository from a registry
  push        Push an image or a repository to a registry
  rm          Remove one or more images
  save        Save one or more images to a tar archive (streamed to STDOUT by default)
  tag         Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE
```

## Docker コンテナ起動コマンド

```
docker run -it <イメージID> /bin/bash  # コンテナを作成し、そのコンテナを起動する
 # -itを付けると、コンテナ起動後に自動的にターミナルに入り、付けないとコンテナ起動だけで処理が終了する
 #  /bin/bash をつけるとlinuxの場合、bashが起動される
docker run -dit --init --name ubuntsu ubuntu:18.04
docker run -it --name pytest python:3.6 /bin/bash
docker run -p 8089:8089 -it -–name python:3.8 /bin/bash

docker ps -a                # コンテナを一覧表示
>docker ps -a
CONTAINER ID   IMAGE         COMMAND        CREATED         STATUS  PORTS     NAMES
4c907e3725ec   ubuntu:18.04  "/bin/bash"    24 hours ago    Exited (0) ...    ubuntsu18
c9a7bb46181f   python:3.8    "/bin/bash"    2 days ago      Up 8 minutes      py38

docker rm <CONTAINER ID>      # コンテナを削除 ※　停止状態にあること

docker start/stop　<CONTAINER ID> or <NAMES>  # コンテナを起動/再開/停止

docker exec -it <CONTAINER ID> /bin/bash      #  起動中コンテナにログインし、bash起動
```

## 補足：docker run & docker exec

- docker run: コンテナを作成して起動するコマンド

下記は、Ubuntu公式イメージを使用して、コンテナ名=testvmを作成して、そのコンテナを起動するまでを行う。
```
> docker run -dit --init --name testvm ubuntu

上記は、次の２つのコマンドを１つのコマンドで実現できるコマンド
> docker create -it --init --name testvm ubuntu     // Ubuntu公式イメージを使用して、コンテナ名=testvmを作成
> docker start testvm                               // 作成したコンテナ名=testvmを起動する
```

- docker execコマンド: 起動中のコンテナ内で、指定したコマンドを実行するコマンド
下記コマンドは、Ubuntu公式イメージを使用して、コンテナtestvmを作成して、そのコンテナを起動するまでを行う。
```
> docker run -dit --init --name testvm ubuntu

上記は、次の２つのコマンドを１つのコマンドで実現できるコマンド
> docker create -it --init --name testvm ubuntu
> docker start testvm
```


## Docker コンテナ起動(起動済コンテナの再起動までの一連の操作）

```
>docker start py38　     #  コンテナ起動。　<CONTAINER ID>も指定可能
py38
> docker ps              #  コンテナ起動状態の確認
CONTAINER ID   IMAGE       COMMAND       CREATED       STATUS          PORTS     NAMES
c9a7bb46181f   python:3.8  "/bin/bash"   2 days ago    Up 20 minutes             py38
>docker exec -it py38 /bin/bash  #  起動中コンテナにログインし、bash起動。　<CONTAINER ID>も指定可能
root@xxx:/#         <-- Linux console
root@xxx:/# python -V
Python 3.8.5

>docker start reverent_shaw　     #  コンテナ起動。　<CONTAINER ID>も指定可能
reverent_shaw
> docker ps              #  コンテナ起動状態の確認
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
b6a1f981f6f9        f9f56587cce1        "/bin/bash"         6 minutes ago       Up 6 minutes                            reverent_shaw
>docker exec -it reverent_shaw /bin/bash  #  起動中コンテナにログインし、bash起動。　<CONTAINER ID>も指定可能
runner@b6a1f981f6f9:~$ pwd
/home/runner
runner@b6a1f981f6f9:~$ ls /usr/local/bin/pyth*
/usr/local/bin/python2.7          /usr/local/bin/python3.4m         /usr/local/bin/python3.6          /usr/local/bin/python3.7m-config
/usr/local/bin/python2.7-config   /usr/local/bin/python3.4m-config  /usr/local/bin/python3.6m         /usr/local/bin/python3.8
/usr/local/bin/python3.10         /usr/local/bin/python3.5          /usr/local/bin/python3.6m-config  /usr/local/bin/python3.8-config
/usr/local/bin/python3.10-config  /usr/local/bin/python3.5m         /usr/local/bin/python3.7          /usr/local/bin/python3.9
/usr/local/bin/python3.4          /usr/local/bin/python3.5m-config  /usr/local/bin/python3.7m         /usr/local/bin/python3.9-config
runner@b6a1f981f6f9:~$
```

## Docker コンテナ/ホスト間のコピー

```
docker cp [ホストファイルパス] [コンテナID or Name]:[コンテナコピー先パス]
## 単独ファイルのコピー (* wildcardの指定は使えない)
docker cp ./test01_env.py c9a7bb46181f:/tmp         or
docker cp ./test02_json.py py38:/tmp
## ディレクトリ単位のコピー
docker cp OSTest py38:/
docker cp Python_lib py38:/
docker cp crems py38:/
docker cp OSTest reverent_shaw:/home/runner/

ホスト(windows)→コンテナ(linux)へのコピー
> docker cp <コンテナID>:<コピー元ファイルのフルパス> <コピー先>

コンテナ(linux)→ホスト(windows)へのコピー
> docker cp <コピー元> <コンテナID>:<コピー先のフルパス>
```

