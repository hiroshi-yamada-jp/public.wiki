** PSF Python
-PSF Python公式（英）：[[Top>https://www.python.org/]]

日本語ドキュメント
-[[Python Japan>https://www.python.jp/index.html]]
-[[Python ドキュメント>https://docs.python.jp/3/index.html]]
-[[総合目次>https://docs.python.jp/3/library/index.html]] 
-[[ABC索引>https://docs.python.jp/3/genindex.html]]
-[[プログラミング FAQ>https://docs.python.jp/3.3/faq/programming.html#id1]]
-[[ライブラリリファレンス>https://docs.python.jp/3/library/index.html]]

** Anaconda Python
-Anaconda Python公式（英）:[[Top>https://www.anaconda.com/]]

日本語参考文献
-[[https://www.python.jp/install/anaconda/index.html]]


* 技術情報 [#pc2fac03]

**Python技術情報 [#t40e7a6c]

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



-静岡理工科大学:[[組み込み関数>https://www.sist.ac.jp/~suganuma/Python/library/imbed.htm]]
--　簡単な組み込み関数の一覧として使えるかも。　見やすさはいまいち


-[[Pythonスクリプトを書くときに頻繁に調べるものをまとめた>http://posnum.hatenablog.com/entry/2017/06/24/151926]]
-- 微妙な内容だが、使えるかも


- とほほのWWW入門:[[Top>http://tohoho-web.com/www.htm]]
--[[Python>http://tohoho-web.com/python/index.html]]
-- 対象：不明
-- JS/JAVA/PHP等の総合サイト


-Qiita:[[初心者メモ：PythonのList/Tuple/Set/Dictのチートシート>https://qiita.com/ishida330/items/9692836aa860b2d0c36c]]
-- よくまとまっていて便利かも？


* ユーザ定義モジュールのパッケージ化 [#oc078e40]

** 参考情報 [#u1e47e05]

-HatenaBlog:[[Python入門 - モジュールとパッケージ>http://python-works.hatenablog.com/entry/2017/01/23/022416]] ＠2017-01-23


* pip（パッケージインストーラ） [#c00e728d]
-機能：　Pythonのパッケージインストーラ

** 利用方法 [#cd9f2ef1]

 パッケージのインストール※　バージョン指定も可能
 $ pip install 'pandas'
 $ pip install 'pandas==0.16.2'
 パッケージを再インストール
 $ pip install -I pandas
 パッケージのアップグレード
 $ pip install -U pandas
 パッケージのアンインストール
 $ pip uninstall -y pandas
 ----
 インストールパッケージの一覧表示
 $ pip list
 インストール済みパッケージの情報表示
 $ pip show pandas

 == Proxy環境の例 ==
 > py -m pip install --proxy="http://proxy.fujixerox.co.jp:8080"  requests==2.18.4
 > py -m pip install --proxy="http://proxy.fujixerox.co.jp:8080"  -r kdbV2_pkg.txt

** PIP 参考情報 [#iaf80f26]
-[[【Python】pipの使い方>http://www.task-notes.com/entry/20150810/1439175600]] ※　わかりやすい

- [[Pythonのパッケージを管理する>https://iotdiyclub.net/python-pip-command-1/]]
- [[pipの使い方 (2014/1バージョン)>http://tdoc.info/blog/2014/01/15/pip.html]]
- [[pip installをオフライン環境で行う方法>https://qiita.com/hiro-abe/items/2565adbb2c900e6738cd]]



* Pythonの仮想環境: venv [#eace8cda]
- Python 3.4? 以降の標準仮想環境ツール

** 仮想環境の作成 [#k2823752]
-仮想環境の作成
Step1. cmdツールを起動
Step2. 仮想環境を作るTopディレクトリに移動
 cd C:\Users\fxat00898\Desktop\venv
Step3. 仮想環境を作成
 py -m venv Django    #  仮想環境(=Django)を作成
 py -m venv Flask    #  別の仮想環境(=Flask)を作成
 venv以下に仮想環境フォルダー(Django/Flask)が作成される


** 仮想環境の有効化～ライブラリインストール～無効化 [#oe2dfe57]
Step1. cmdツールを起動
Step2. 仮想環境のtopディレクトリに移動し、仮想環境を有効化
 cd C:\Users\fxat00898\Desktop\venv
 .\Django\Scripts\activate       #  仮想環境を有効化する
 .\Django\Scripts\activate.bat   #  仮想環境を有効化する
 (Django) C:\Users\fxat00898\Desktop\venv>   # 仮想環境名が表示されるようになる
　
Step3. 必要な固有ライブラリを任意にインストール
 pip install --proxy="http://proxy.fujixerox.co.jp:8080"  xxx # インストール
 pip install --proxy="http://proxy.fujixerox.co.jp:8080"  -r requirements.txt # パッケージ一覧をインストールする場合
 pip list  # インストールを確認

Step9. 作業完了後、仮想環境を無効化する
 deactivate    #  無効化すると仮想環境名が非表示になる。
 例：　C:\Users\fxat00898\Desktop\venv>


** 仮想環境の削除 [#m959a4a8]
- 多分仮想環境のディレクトリを削除すればOK ?


** 参考文書 [#l2394090]
-[[複数バージョンのPython2系と3系をvenv(virtualenv)で切り替えて使用する環境構築まとめ(windows編)>https://web.plus-idea.net/2017/02/python2-3-venv-virtualenv/]]
-[[venv: Python 仮想環境管理>https://qiita.com/fiftystorm36/items/b2fd47cf32c7694adc2e]]


* Pythonで実行ファイル形式を作成する方法 [#ie9893ef]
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





* Apatch環境でpythonを動作させる方法 [#ea86bc81]
-Qiita
--[[Python Windows で mod_wsgi を Apache に組み込む方法>https://qiita.com/hatai/items/279ec1dfd28cb9693a1f]] @2018年08月26日
--[[FlaskアプリをApache + mod_wsgi on windowsで動かす>https://qiita.com/TakenoriHirao/items/e28624a62be2ff685123>2019年01月17日に更新
]]

--状況：未検証


*FAQ & Tips [#a246f69c]


**Q.　XXXXXをしたい。 [#n57c044d]

>''Ans''　XXを行う
-利用方法：　利用方法は下記参照
-参照情報
--[[]]


**Q.　XXXXXをしたい。 [#v1d32d9a]

>''Ans''　XXを行う
-利用方法：　利用方法は下記参照
-参照情報
--[[]]


*便利利用情報入力用掲示板 [#y66bb3c0]

#tracker(,tips)


**便利利用情報一覧 [#y2fc1924]

#tracker_list(,tips)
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

