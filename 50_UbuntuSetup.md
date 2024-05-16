## 参考資料
- [WSL2上のUbuntuで最初にする作業まとめ](https://qiita.com/nab/items/18b5b6092ae0fc31a457)


## Ubuntu Setup ※公式資料#3を参照
1. Ubuntuを起動　※　初回の場合は、ユーザとパスワードを設定
2. windowsからWSLをアクセス可能にする: エクスプローラで`\\wsl$`を入力
3. proxy設定: 下記Tips参照　※　必要に応じて実施
4. パッケージの追加・更新
```bash
sudo apt update && sudo apt upgrade -y
sudo apt autoremove -y
```

## WSL UbuntuにPyhon環境構築
- [[20_Python環境構築]]参照

## WSLにdocker環境構築
- TBD

## WSLに各種DBセットアップ
- 各DB項目を参照

## Tips

### Q. コンソールでの文字化けの解消
- Ans: ターミナルのフォントに日本語フォントを設定する(MSゴシックなど)


### Q. Proxy環境の設定
- Ans. 下記ファイルにProxy環境を設定する

#### /etc/apt/apt.conf
```console
Acquire::http::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
Acquire::https::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
Acquire::ftp::proxy "http://<user>:<pwd>@xxx.proxy.com:8080/";
```

#### ~/.bashrc or .profile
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

#### ~/.curlrc
```console
proxy="http://<user>:<pwd>@xxx.proxy.com:8080/"
```

#### ~/.wgetrc
```console
http_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
https_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
ftp_proxy=http://<user>:<pwd>@xxx.proxy.com:8080/
```

### Q. 上記手順でインストールエラーが起きた場合
-Ans: [以前のバージョンのWSLの手動インストール手順](https://docs.microsoft.com/ja-jp/windows/wsl/install-manual)の手順4を参照。
Linuxカーネル更新プログラムパッケージをダウンロードして実行する

### Q. Ubuntu20.04 LTSをUbuntu 22.04 LTSにOS更新する場合
-Ans:[【WSL2】Ubuntu 20.04.4 LTSを22.04 LTS へアップグレードした](https://zenn.dev/ryuu/articles/upgrade-ubuntu2204-wsl)参照

#### 要点:下記操作の実行で成功

```bash
# 事前準備
cat /etc/os-release
sudo apt update && sudo apt upgrade
# ディストリビューションのアップグレードを確認するために必要なパッケージをインストール
sudo apt dist-upgrade && sudo apt install update-manager-core
# 以下のファイルでPrompt=ltsとなっていることを確認
sudo cat /etc/update-manager/release-upgrades
# Upgradeの実行（時間が少しかかる): 途中で実行確認メッセージがでるので、yで実行する
sudo do-release-upgrade -d
```

