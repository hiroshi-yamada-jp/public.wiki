## DOSコマンド
- [コマンドプロンプト](https://www.k-tanaka.net/cmd/) ※　便利そう
- プロエンジニア:[基本コマンドプロンプト25選！逆引きコマンド一覧](https://proengineer.internous.co.jp/content/columnfeature/5007)
- Programming Field:[DOS コマンド一覧](https://www.pg-fl.jp/program/dos/doscmd/)
- 日経クロステック:[管理者必見！ ネットワーク・コマンド集](https://xtech.nikkei.com/it/article/COLUMN/20060224/230618/)

## Batchファイル
- [とほほのバッチ入門](https://www.tohoho-web.com/ex/bat.html)
- ITトレンド:[バッチファイル(BATファイル)とは？作り方や書き方を初心者向けに解説！](https://it-trend.jp/development_tools/article/32-0040)

## POWERSHELL
- Microsoft:[PowerShell](https://learn.microsoft.com/ja-jp/powershell/)
| [概要](https://learn.microsoft.com/ja-jp/powershell/scripting/overview)


## コマンド備忘録
#### Proxy環境変数の設定
```cmd
set HTTP_PROXY=proxy.xxx.com:8080
set HTTPS_PROXY=proxy.xxx.com:8080
```

#### 文字化け対策のエンコード設定: chcp xxx   
```cmd
chcp 65001  // UTF8 表示モードに変更
chcp 932    //  Shift-JIS 表示モードに戻す
```

#### ドライブの変更
```cmd
cd /d d:¥www  //  Dドライブの\wwwに変更する
d:            // Dドライブに変更する
```

#### フォルダ構造の図式表示: tree xxx
```cmd
形式：tree[/A] [/F] [<directory>]
tree <directory>
```



