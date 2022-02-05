

### Python環境設定
- [windowsでのpython開発環境構築例（wsl2, vscode, pipenv）](https://qiita.com/imasaaki/items/25694783ae50dd66303e)
- [WSL2+Docker+VSCodeの開発環境構築とPythonでWebアプリを試すまで](https://zenn.dev/kcabo/articles/c4f9b7fecc503a)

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