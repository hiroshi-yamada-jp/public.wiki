## 公式資料
1. [WSL の基本的なコマンド](https://docs.microsoft.com/ja-jp/windows/wsl/basic-commands)
2. [WSL 開発環境を設定する](https://docs.microsoft.com/ja-jp/windows/wsl/setup/environment)

## Tips:利用編

### Linuxコマンドをコマンドプロンプトから直接利用する: `wsl <command>`

### Windows/WSL間のファイルアクセス
```
1. windowsからWSL: エクスプローラで下記パスを入力
\\wsl$

2. WSLからWindows:  /mnt/{ドライブ名}でアクセス
/mnt/c　　　# cドライブの例
```

### WSL内で起動したサーバーにWindowsから接続する(Curl/ブラウザ）
下記参照
- Microsoft:[https://docs.microsoft.com/ja-jp/windows/wsl/networking](https://docs.microsoft.com/ja-jp/windows/wsl/networking)
- Qiita:[WSL2内で立ち上げたサーバにWindows側からlocalhostで接続する](https://qiita.com/snaka/items/a8eee4cfc8f7d733e6ab)

```bash
# Step1. WSL側のIPアドレスを確認:eth0のinet情報を見る
$ ifconfig
 or 
$ ip a show
# WSL側でPythonサーバ(ポート番号例:8080)を立ち上げ、アクセス可能なことを確認する
python3 xxxx &
curl localhost:8080

# WindowsからpingでIPアドレスにアクセス確認後、サーバへアクセスする
ping 17x.xx.xx.xx
curl localhost:8080 or ブラウザでアクセス
```

### WSL2内のサーバにWindows側から接続する
- OK：[WSL2で起動したサーバーに外部の端末からアクセスする](https://gunmagisgeek.com/blog/other/7171)
```
# WSL側でIP Addressの確認（例：172.26.105.228)
$ ip a show dev eth0
# WSL側でサーバを立ち上げる
# python3 xxxx &
# curl localhostでサーバアクセスを確認する

# Windows側でpingで確認する
ping xxxxx
# Windows側のブラウザからサーバへアクセスする
例：172.26.105.228:808x/xxxx
```

### VSCode:Remote-WSLでVSCodeからWSL2にDockerなしで接続
下記記事参照
- [WSL2+Docker+VSCodeの開発環境構築とPythonでWebアプリを試すまで](https://zenn.dev/kcabo/articles/c4f9b7fecc503a)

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

