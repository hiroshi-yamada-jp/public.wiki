# DOSコマンド

## 参考
- [コマンドプロンプト](https://www.k-tanaka.net/cmd/) ※　便利そう
- [基本コマンドプロンプト25選！逆引きコマンド一覧](https://proengineer.internous.co.jp/content/columnfeature/5007)
- Programming Field:[DOS コマンド一覧](https://www.pg-fl.jp/program/dos/doscmd/)


## Proxy環境のPIP用の変数設定
```cmd
set HTTP_PROXY=proxy.xxx.com:8080
set HTTPS_PROXY=proxy.xxx.com:8080
```

## Windows上での文字化け対策

```cmd
chcp 65001  // UTF8 表示モードに変更
chcp 932    //  SJIS 表示モードに戻す
```

## ドライブの変更

```cmd
cd /d d:¥www  //  Dドライブの\wwwに変更する
d:            // Dドライブに変更する
```

## フォルダ構造の図式表示
```cmd
形式：tree[/A] [/F] [<directory>]
tree 
```
