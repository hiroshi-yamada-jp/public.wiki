## 公式資料
1. [WSL の基本的なコマンド](https://docs.microsoft.com/ja-jp/windows/wsl/basic-commands)
2. [WSL 開発環境を設定する](https://docs.microsoft.com/ja-jp/windows/wsl/setup/environment)

## Tips:利用編

### Linuxコマンドを直接利用する: `wsl <linux command>`
```bash
wsl pwd
wsl ls -l
```

### Windows/WSL間のファイルアクセス
#### 1. WindowsからWSLへのアクセス:エクスプローラで`\\wsl$`を入力
- 複数のWSLがインストールされている場合、上記ディレクトリ以下に複数のLinuxが表示される

#### 2. WSLからCドライブへのアクセス:`/mnt/{ドライブ名}`でアクセス

```bash
# マウントを確認し、Ｃドライブ以下を表示
ls -lsa /mnt
ls /mnt/c/
```

### WSL内の起動サーバーにWindows(Curl/ブラウザ）から接続
- 参考： Microsoft:[WSL を使用したネットワーク アプリケーションへのアクセス](https://docs.microsoft.com/ja-jp/windows/wsl/networking)

```bash
# 1. WSL側: IPアドレス確認:eth0のinet情報を見る
$ ip address show　or　ifconfig
# 2. WSL側: Pythonサーバ(サーバアドレス例：0.0.0.0:8080)を立ち上げ、起動確認
python3 xxxx &
curl localhost:8080
# 3. Windows側: サーバのIPアドレスにアクセス
ping 17x.xx.xx.xx
curl 17x.xx.xx.xx:8080 or ブラウザでアクセス
```

### VSCode:Remote-WSLでVSCodeからWSL2にDockerなしで接続:下記記事参照
- 参考：[WSL2+Docker+VSCodeの開発環境構築とPythonでWebアプリを試すまで](https://zenn.dev/kcabo/articles/c4f9b7fecc503a)

### VSCode:WSL上でVSCodeを起動する
- 参考：[Visual Studio Code で WSL プロジェクトを開く](https://docs.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-vscode#open-a-wsl-project-in-visual-studio-code)
```bash
# 1. WSLを起動し、以下のコマンドをたたく　※　事前に拡張パッケージをインストール済が前提条件
$ code .
# 2. VSCodeが起動されるので、任意ファイルの作成・編集を行う
```

## Tips:セットアップ編

### WSLのProxy環境の設定

#### /etc/apt/apt.conf: 以下を記載

```console
Acquire::http::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
Acquire::https::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
```

#### ~/.bashrc: proxy設定を追加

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

#### ~/.curlrc: 以下を記載
```console
proxy="http://<user>:<pwd>@xxx.proxy.com:8080/"
```

#### ~/.wgetrc: 以下を記載
```console
http_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
https_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
ftp_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
```

### Linux GUI アプリを実行する　※　ビルド 22000 以降のWindows 11が必要
以下の情報を参照
- [Linux GUI アプリのインストール サポート](https://docs.microsoft.com/ja-jp/windows/wsl/tutorials/gui-apps)

## Tips:WSL Command編
参考
- 公式:[WSL の基本的なコマンド](https://learn.microsoft.com/ja-jp/windows/wsl/basic-commands)
- Zenn:[WSL2コマンドメモ](https://zenn.dev/s_ryuuki/articles/41514a18228c02)

### インストール・初期設定関係
```powershell
#　インストールしたWSL一覧の表示
wsl -l -v | wsl --list --verbose

# インストール可能なディストリビューション一覧の表示
wsl -l -o | wsl --list --online

# 指定WSLのインストール
 wsl --install -d Ubuntu-20.04

# 指定WSLのアンインストール
wsl --unregister Ubuntu-20.04

# WSL2をデフォルトに設定
wsl --set-default-version 2
```

### 状態確認
```powershell
# WSL の状態確認
wsl --status

# WSL のシャットダウン
wsl --shutdown
```

### WSL環境のimport/export(Backup/Resotore)

1. WSL環境をTARファイルにエクスポート
```powershell
# 構文: wsl --export <Distribution Name> <TarFileName>
# 実施例
wsl --export Ubuntu-20.04 ./my_ubuntu20.tar
```

2. TAR ファイルからインポート
```powershell
# 構文: wsl --import <Distribution Name> <InstallLocation> <TarFileName>
# 実施例
mkdir ~/AppData/Local/test
wsl --import my_ubuntu20 ~/AppData/Local/test ./my_ubuntu20.tar --version 2
```
