- 公式(英): [Docker Desktop for Windowsユーザーマニュアル](https://docs.docker.com/docker-for-windows/)
- Docker ドキュメント日本語化プロジェクト: [Top](https://docs.docker.jp/)
|　[逆引きガイド](https://docs.docker.jp/guide.html)
|  [DockerDesktop](https://docs.docker.jp/desktop/toc.html)

## 参考文献
- Qiita: [dockerコマンド一覧](https://qiita.com/suzukihi724/items/961112f6578a60dd6266)
- [Dockerコマンドの一覧（オリジナルな実例付き](https://www.memotansu.jp/docker/642/)

## Docker コマンド抜粋


### 管理コマンド
```
docker version          # バージョン情報の表示
docker system info      # Docker 実行環境の表示
docker system df        # 各Dockerイメージのディスク利用状況の表示
docker info             # Docker インストールに関するシステム情報を表示
```

### イメージ管理コマンド
```
docker pull [オプション] イメージ名[:タグ名]  # リポジトリよりDockerイメージをローカル環境に取得する
> docker pull python:3.8        # python3.8 のイメージを取得

docker images  # 取得イメージを一覧表示
>docker images
REPOSITORY      TAG         IMAGE ID        CREATED         SIZE
python         latest       a7cda474cef4    7 weeks ago     882MB
ubuntu         18.04        6526a1858e5d    2 months ago    64.2MB

docker rmi <イメージID>      # 取得イメージの削除
docker history <イメージID>  # イメージの履歴表示
docker inspect <コンテナID>  # コンテナ詳細情報を表示
```

### コンテナ管理コマンド
```
docker run -it <イメージID> /bin/bash  # コンテナを作成し、そのコンテナを起動する
 # -itを付けると、コンテナ起動後に自動的にターミナルに入り、付けないとコンテナ起動だけで処理が終了する
 #  /bin/bash をつけるとlinuxの場合、bashが起動される
docker run -dit --init --name ubuntsu ubuntu:18.04
docker run -it --name python36 python:3.6 /bin/bash

docker ps -a                # コンテナ一覧表示
>docker ps -a
CONTAINER ID   IMAGE         COMMAND        CREATED         STATUS  PORTS     NAMES
c9a7bb46181f   python:3.8    "/bin/bash"    2 days ago      Up 8 minutes      py38

docker rm <CONTAINER ID>      # コンテナ削除 ※　停止状態にあること
docker start/stop　<CONTAINER ID> or <NAMES>  # コンテナを起動/再開/停止
docker exec -it <CONTAINER ID> /bin/bash      #  起動中コンテナにログインし、bash起動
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