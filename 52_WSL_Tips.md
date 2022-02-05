## Tips

### Linuxコマンドをコマンドプロンプトから利用する
```bash
1. bashを起動して、以降Linuxコマンドを利用可能にする
wsl　　# bash起動
pwd   # Linuxコマンドの実行
exit   # bash終了

2. Linuxコマンドを直接実行する
wsl <command>
```

### Windows/WSL間のファイル・アクセス

```
1. windowsからWSL: エクスプローラで下記パスを入力
\\wsl$

2. WSLからWindows:  /mnt/{ドライブ名}でアクセス
/mnt/c　　　# cドライブの例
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
