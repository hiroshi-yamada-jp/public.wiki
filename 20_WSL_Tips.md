## Tips

### LinuxコマンドをWindows上のコマンドプロンプトから利用する
```bash
1. bashを起動して、以降Linuxコマンドを利用可能にする
wsl　　# bash起動
pwd   # Linuxコマンドの実行
exit   # bash終了

2. Linuxコマンドを直接実行する
wsl <command>
```

### Windows/WSL間のファイルアクセス

```
1. windowsからWSL: エクスプローラで下記パスを入力
\\wsl$

2. WSLからWindows:  /mnt/{ドライブ名}でアクセス
/mnt/c　　　# cドライブの例
```

### WSLで起動したサーバーにWindowsからアクセスする(Curl/ブラウザ）

下記記事参照
- Microsoft:[https://docs.microsoft.com/ja-jp/windows/wsl/networking](https://docs.microsoft.com/ja-jp/windows/wsl/networking)
- Qiita:[WSL2内で立ち上げたサーバにWindows側からlocalhostで接続する](https://qiita.com/snaka/items/a8eee4cfc8f7d733e6ab)

```bash
# Step1. WSL側のIPアドレスを確認
ip a show dev eth0    # IP Addressの確認（例：17x.xx.xx.xx)
# WSL側でPythonサーバ(ポート番号例:8080)を立ち上げ、アクセスを確認する
python3 xxxx &
curl localhost:8080

# Windows側でpingで確認し、サーバへアクセスする
ping 172.22.237.23
curl localhost:8080 or ブラウザでアクセス
```

### Remote-WSLでVSCodeからWSL2に接続する(Dockerなしで)
下記記事参照
- [WSL2+Docker+VSCodeの開発環境構築とPythonでWebアプリを試すまで](https://zenn.dev/kcabo/articles/c4f9b7fecc503a)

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

# セットアップ編Tips

## Proxy環境の設定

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


## オフライン環境におけるWSL2インストール(Powershellコマンドによるインストール）
- オフライン環境でのインストール:[WSL2のインストールと更新方法](https://codeaid.jp/blog/wsl2%e3%81%ae%e3%82%a4%e3%83%b3%e3%82%b9%e3%83%88%e3%83%bc%e3%83%ab%e3%81%a8%e6%9b%b4%e6%96%b0%e6%96%b9%e6%b3%95/)
- 参考(Windows Storeを使わない場合)：[How to install wsl2 offline](https://ripon-banik.medium.com/how-to-install-wsl2-offline-b470ab6eaf0e)

Step1. powershellを起動する

Step2. Ubuntu 20.04をダウンロードする
```powershell
Invoke-WebRequest -Uri https://aka.ms/wslubuntu2004 -OutFile Ubuntu.appx -UseBasicParsing
```

Step3. powershellを管理者モードで起動し、ダウンロードしたファイルがあるディレクトリに移動する

Step4. インストールする
```powershell
# Syntax：Add-AppxPackage .\<app_name>.appx
Add-AppxPackage .\Ubuntu.appx
```

