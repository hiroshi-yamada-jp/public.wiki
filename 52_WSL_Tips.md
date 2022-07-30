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
1. windowsからWSLへのアクセスが、エクスプローラで左記を入力： `\\wsl$`
2. WSLからCドライブへアクセスは、下記でアクセス可能：`/mnt/{ドライブ名}`
```bash
# マウントを確認し、Ｃドライブ以下を表示
ls -lsa /mnt
ls /mnt/c/
```

### WSL内で起動したサーバーにWindows(Curl/ブラウザ）から接続
- 参考： Microsoft:[WSL を使用したネットワーク アプリケーションへのアクセス](https://docs.microsoft.com/ja-jp/windows/wsl/networking)

```bash
# 1. WSL側: IPアドレス確認:eth0のinet情報を見る
$ ip address show
 or
$ ifconfig
# 2. WSL側: Pythonサーバ(サーバアドレス例：0.0.0.0:8080)を立ち上げ、起動確認
python3 xxxx &
curl localhost:8080

# 3. Windows側: サーバのIPアドレスにアクセス
ping 17x.xx.xx.xx
curl 17x.xx.xx.xx:8080 or ブラウザでアクセス
```

### VSCode:Remote-WSLでVSCodeからWSL2にDockerなしで接続:下記記事参照
- 参考：[WSL2+Docker+VSCodeの開発環境構築とPythonでWebアプリを試すまで](https://zenn.dev/kcabo/articles/c4f9b7fecc503a)

## Tips:セットアップ編

### WSLのProxy環境の設定

#### /etc/apt/apt.conf: 以下を記載

```bash
Acquire::http::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
Acquire::https::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
```

#### ~/.bashrc: proxy設定を追加

```bash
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
```bash
proxy="http://<user>:<pwd>@xxx.proxy.com:8080/"
```

#### ~/.wgetrc: 以下を記載
```bash
http_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
https_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
ftp_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
```

### オフライン環境におけるWSL2インストール(Powershellコマンドによるインストール）
- 公式サイト:[以前のバージョンの WSL の手動インストール手順](https://docs.microsoft.com/ja-jp/windows/wsl/install-manual)

1. 対象ファイルを公式サイトからダウンロードする
2. powershellを管理者モードで起動し、ファイルがあるディレクトリに移動して、インストールする
```powershell
# Syntax：Add-AppxPackage .\<app_name>.appx
Add-AppxPackage .\Ubuntu.appx
```

### WSL Distributionのtarファイルへのimport/export

- ディストリビューションを TAR ファイルにエクスポート
```powershell
wsl --export <Distribution Name> <FileName>
例：wsl --export Ubuntu-20.04 ./my_ubuntu20.tar
```

- TAR ファイルからインポート
```powershell
wsl --import <Distribution Name> <InstallLocation> <FileName>
mkdir ~/AppData/Local/test
wsl --import my_ubuntu20 ~/AppData/Local/test ./my_ubuntu20.tar --version 2
```

### Linux GUI アプリを実行する　※　ビルド 22000 以降Windows 11が必要
以下の情報を参照
- [Linux GUI アプリのインストール サポート](https://docs.microsoft.com/ja-jp/windows/wsl/tutorials/gui-apps)

