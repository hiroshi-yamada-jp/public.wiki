## PSF Python
-PSF Python公式（英）：[[Top>https://www.python.org/]]

日本語ドキュメント
- [[Python Japan]](https://www.python.jp/index.html)
-[[Python ドキュメント>https://docs.python.jp/3/index.html]]
-[[総合目次>https://docs.python.jp/3/library/index.html]] 
-[[ABC索引>https://docs.python.jp/3/genindex.html]]
-[[プログラミング FAQ>https://docs.python.jp/3.3/faq/programming.html#id1]]
-[[ライブラリリファレンス>https://docs.python.jp/3/library/index.html]]

## Anaconda Python
-Anaconda Python公式（英）:[[Top>https://www.anaconda.com/]]

日本語参考文献
-[[https://www.python.jp/install/anaconda/index.html]]

# 技術情報

## Python技術情報

- note.nkmk.me:[[Top>https://note.nkmk.me/python/]]
-- 対象：中上級者向け Python専門サイト
-- 評価：　★★★　リファレンスとして役に立つ使い方が色々記載されており、内容も奥が深く使える

- 自調自考の旅: [[サイトマップ>https://own-search-and-study.xyz/%E3%82%B5%E3%82%A4%E3%83%88%E3%83%9E%E3%83%83%E3%83%97/]]
-- 対象：中上級者向け Python専門サイト
-- 評価：　★★☆　内容が深いので実装時に参考になる。特にPandasは使える。

-[[Python ヒッチハイク・ガイド>http://python-guideja.readthedocs.io/ja/latest/index.html]] 
-- 対象：中上級者向け Python専門サイト
-- 内容的に高度でかなり使える。　(ライブラリ選定・開発環境・パッケージ等）

-Python-izm: [[Top>https://www.python-izm.com/introduction/]]
-- 対象：初～中級者向け Python専門サイト
-- 評価：　★☆　内容全般を網羅しており、初学段階では使いやすい

-[[Python学習講座>http://www.python.ambitious-engineer.com/]]
--[[入門編>http://www.python.ambitious-engineer.com/introduction-index]]
--[[応用編>http://www.python.ambitious-engineer.com/application]]
-- 対象：中上級者向け Python専門サイト
-- 部分的に役に立ちそう

- とほほのWWW入門:[[Top>http://tohoho-web.com/www.htm]]
--[[Python>http://tohoho-web.com/python/index.html]]
-- JS/JAVA/PHP等の総合サイト

# ユーザ定義モジュールのパッケージ化
## 参考情報
-HatenaBlog:[[Python入門 - モジュールとパッケージ>http://python-works.hatenablog.com/entry/2017/01/23/022416]] ＠2017-01-23

# Pythonで実行ファイル形式を作成する方法 [#ie9893ef]
-実施手順

+ Pyinstallerパッケージをインストール
+ exeファイルへ変換する
 pyinstaller file-name.py  --onefile
 
 --onefile: exeを一つのファイルにまとめるオプション

-注意事項
--変換したexeファイルの起動が遅い場合
> PyInstallerでexe化する場合、実行環境にインストールされている外部モジュールが全て取り込まれてしまう。　このため、exe化する際には本当に必要な外部むジュールのみインストールした環境でexe化を行うと、ファイルサイズも小さくなり、起動も多少は早くなる。
 
- 参考記事
--[[pythonをwindows環境で動作するexeファイルにする>https://www.sejuku.net/blog/65881]]

--[[pythonスクリプトをexeに変換する（つまづきポイントまとめ）>https://qiita.com/pocket_kyoto/items/80a1ac0e46819d90737f]]


# Python Tips各種

## Web Server(http.server)

### 参考記事
- [Python の http.server を使って簡単にWebサーバーを立てる](http://blog.serverworks.co.jp/tech/2020/02/11/python-http-server/)

### Python 組み込みwebサーバの起動方法

1. Web Serverを起動
```
python -m http.server 8080 (port番号は空いていれば任意)
 or 
py -m http.server 8080
```

2. Browserでlocalhost:8080にアクセスする
```
python -m json.tool --help
 or 
echo '{"key": "value"}' | python -m json.tool
```

