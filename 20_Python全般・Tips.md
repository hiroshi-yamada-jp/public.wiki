## Python
- PSF Python公式（英):[[Top]](https://www.python.org/)
- [[Python Japan]](https://www.python.jp/index.html)
  - [[Python ドキュメント]](https://docs.python.jp/3/index.html)
  - [[ライブラリリファレンス]](https://docs.python.jp/3/library/index.html)

## Anaconda Python
- Anaconda Python公式（英）:[[Top]](https://www.anaconda.com/)
- [[日本語参考文献]](https://www.python.jp/install/anaconda/index.html)

## よく使う一般サイト
- note.nkmk.me:[[Top]](https://note.nkmk.me/python/)
 : リファレンスとして役に立つ
- 自調自考の旅: [[サイトマップ]](https://own-search-and-study.xyz/%E3%82%B5%E3%82%A4%E3%83%88%E3%83%9E%E3%83%83%E3%83%97/)
 : 実装時に参考になる。特にPandas系は使える。
- [[Python ヒッチハイク・ガイド]](http://python-guideja.readthedocs.io/ja/latest/index.html)
 : 内容的に使える　(ライブラリ選定・開発環境・パッケージ等）
- [[Python学習講座]](http://www.python.ambitious-engineer.com/)
 | [[入門編]](http://www.python.ambitious-engineer.com/introduction-index)
 | [[応用編]](http://www.python.ambitious-engineer.com/application)

- とほほのWWW入門:[[Top]](http://tohoho-web.com/www.htm) 
 | [[Python]](http://tohoho-web.com/python/index.html)

# Python環境構築

### Ubuntu 20.04
- 参考：[Python 3をインストールしUbuntu 20.04サーバーにプログラミング環境を設定する方法](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-programming-environment-on-an-ubuntu-20-04-server-ja)

```bash
# バージョン確認。3.8がインストールされているので、通常は更新不要
which python3
python3 -V

#　pip3をインストール
sudo apt update
sudo apt install -y python3-pip
whick pip3
pip3 -V

# pipenvを共通環境にインストール
sudo pip3 install pipenv
pipenv -h
which pipenv
```

# Python Tips
### WSL2(ubuntu: 20.04)で Jupyter notebook
- [WSL2(ubuntu: 20.04)で Jupyter notebook インストールメモ](https://zenn.dev/akiyuu/articles/e6a8135858a26f2e5681)

### Web Server(http.server)の起動
- [Python の http.server を使って簡単にWebサーバーを立てる](http://blog.serverworks.co.jp/tech/2020/02/11/python-http-server/)

1. Web Serverを起動
```
python -m http.server 8080 (port番号は空いていれば任意)
 or 
py -m http.server 8080
```

2. Browserでlocalhost:8080にアクセスする
```
echo '{"key": "value"}' | python -m json.tool
```

### ユーザ定義モジュールのパッケージ化
-HatenaBlog:Python入門[[モジュールとパッケージ]](http://python-works.hatenablog.com/entry/2017/01/23/022416)

###  PythonでWindows実行ファイルを作成する方法 
- [[pythonスクリプトをexeに変換する（つまづきポイントまとめ）]](https://qiita.com/pocket_kyoto/items/80a1ac0e46819d90737f)

1. Pyinstallerパッケージをインストール
2. exeファイルへ変換する
```
 pyinstaller file-name.py  --onefile
 --onefile: exeを一つのファイルにまとめるオプション
```

