# Windows

## DOSコマンド
- [コマンドプロンプト](https://www.k-tanaka.net/cmd/) ※　便利そう
- [基本コマンドプロンプト25選！逆引きコマンド一覧](https://proengineer.internous.co.jp/content/columnfeature/5007)
- Programming Field:[DOS コマンド一覧](https://www.pg-fl.jp/program/dos/doscmd/)
- [[管理者必見！ ネットワーク・コマンド集]](https://xtech.nikkei.com/it/article/COLUMN/20060224/230618/)

### Proxy環境の変数設定
```cmd
set HTTP_PROXY=proxy.xxx.com:8080
set HTTPS_PROXY=proxy.xxx.com:8080
```

### 文字化け対策のエンコード設定

```cmd
chcp 65001  // UTF8 表示モードに変更
chcp 932    //  Shift-JIS 表示モードに戻す
```

### ドライブの変更

```cmd
cd /d d:¥www  //  Dドライブの\wwwに変更する
d:            // Dドライブに変更する
```

### フォルダ構造の図式表示
```cmd
形式：tree[/A] [/F] [<directory>]
tree 
```

## WSL設定
- オフライン環境でのインストール方法
  - [WSL2のインストールと更新方法](https://codeaid.jp/blog/wsl2%e3%81%ae%e3%82%a4%e3%83%b3%e3%82%b9%e3%83%88%e3%83%bc%e3%83%ab%e3%81%a8%e6%9b%b4%e6%96%b0%e6%96%b9%e6%b3%95/)
  - 参考：英語版：[How to install wsl2 offline](https://ripon-banik.medium.com/how-to-install-wsl2-offline-b470ab6eaf0e)
