## 関連情報
- 公式：[PyCharm](https://www.jetbrains.com/ja-jp/pycharm/)
  | [ダウンロード](https://www.jetbrains.com/ja-jp/pycharm/download/)
  | [ガイド](https://pleiades.io/help/pycharm/quick-start-guide.html)

## Tips:Pychrm設定

### 日本語化[設定 > プラグイン] 
```
  1. 設定 > プラグイン を選択
  2. 検索窓で'japan'を入力し、'japanease Language Pack'をインストール
```

### エンコードタイプ設定[設定 > エディター > ファイル・エンコーディング]
設定方法：[ファイル・エンコード](https://pleiades.io/help/pycharm/configuring-individual-file-encoding.html)

```
  1. 設定 > エディター > ファイル・エンコーディング を選択
  2. エンコーディングを設定(通常は、UTF-8)
```

### 全角・半角空白文字の表示[設定 > エディター > 外観]
```
  1. 設定 > エディター > 一般 > 外観 を選択
  2. 空白表示をOnにする
```

### タブの設定（スペース文字に設定）[設定 > エディター > コードスタイル > Python]
```
  1. 設定 > エディター > コードスタイル > Python を選択
  2. タブとインデント欄でタブ　を選択
```

### 改行コード設定（複数OS動作環境ではLinux形式に統一する）[設定 > エディター> コードスタイル]
```
  1. 設定 > エディター > コードスタイル を選択
  2. 一般タブで行セパレータを設定する
```

### Docstringをgoogle形式に設定 [設定 > ツール > Python 統合ツール]
```
  1. 設定 > ツール > Python 統合ツールを選択
  2. Docstring形式でgoogleを選択する
  3. 関数等の定義でdoc　Stringを入れると自動でひな型を作成してくれるようになる
```

### コマンドターミナルの変更　[設定 > ツール > ターミナル]
```
  1. 設定 > ツール >  ターミナルを選択
  2. シェルパス欄で任意のものに変更する
```

### 改行コードを一括変換する
```
  1. ファイル（またはフォルダー）を選択
  2. ファイル > ファイルプロパティ > 行セパレータ　を選択
  3. 変換したい改行コードを選択する
```

### pycharmからstreamlitアプリを直接実行
```txt
  1. 実行ファイルを選択　> 実行構成の変更　を選択
  2. インタープリタオプション欄に設定: `-m streamlit run`
    上記設定は右記と同じ意味になる：`python -m streamlit run <file-name>`
```

## Tips:Proxy環境における設定

### Proxy設定[設定> 外観 > システム設定]
参考:PyCharm：[HTTP プロキシ](https://pleiades.io/help/pycharm/settings-http-proxy.html)
```
  1. 設定> 外観 > システム設定 > HTTPプロキシー を選択
  2. 手動プロキシー構成で上記設定を行う。
    HTTP: proxys.xxxx.jp  PORT: xxxx　プロキシなし：localhost等
  3. 接続確認する：　https://pypi.org/
```

### Proxy環境下のPycharm仮想環境でpipコマンドを実行する

Step1. Proxy環境を設定する。
```cmd
# Proxyの設定
set HTTP_PROXY=http://user:pwd@proxy.com:8080
set HTTPS_PROXY=http://user:pwd@proxy.com:8080
```

Step2. 仮想環境に入り、pipコマンドを実行する
```cmd
# 仮想環境に入る
venv\Scripts\activate.bat
# pipコマンドを仮想環境で実行する
pip install fastapi[all],sqlalchemy
## 仮想環境から抜け出す
venv\Scripts\deactivate.bat
```

## Tips:Git連携
- [[Git リポジトリをセットアップする]](https://pleiades.io/help/pycharm/set-up-a-git-repository.html)
- [[GitHub でホストされているプロジェクトを管理する]](https://pleiades.io/help/pycharm/manage-projects-hosted-on-github.html)

## Tips:Pipenv環境の構築

参考：
- pycharm:[Pipenv 環境を構成する](https://pleiades.io/help/pycharm/pipenv.html)
- Qiita: [Windows環境でPycharmにPipenvをセットアップ](https://qiita.com/mairu/items/879ceaafcdce6e5e2e3e)

```
<要点>
  1. Pipenvをインストールする。 (pip install pipenv)
  2. Pipenvのパスを通す(Path変数に環境変数を追加する)
　　　`例：　C:\Users\xxxx\AppData\Local\Programs\Python\Python38\Scripts\`
  3. pycharmで新規プロジェクトダイアログでpipenv を設定する 
```


## Tips:リモート環境のPythonインタプリタを使ってデバッグする方法　※ 有償バージョンのみ利用可能
概略手順 ※ Pro版のみ利用可能

1. リモートサーバのSSH接続設定：　リモートサーバとSSH接続を有効にする設定を行う
2. リモートサーバのpythonインタプリタを設定する：　リモートサーバ上のPythonインタプリタを利用する設定を行う
3. リモートサーバへローカルファイルを転送する：　リモートサーバにローカル環境と同じディレクトリ構成になる様にファイル転送する
4. 任意ファイルのデバッグを行う
5. バグが出たら、ローカルファイルを修正し、再度3～4を繰り返す。

<注意>
- 現時点では、SSHサーバを設定する際に、二段階認証は、正規サポートしていない。（裏技はありそう）

### 1. リモートサーバへのSSH接続設定[ファイル > 設定 > ツール > SSH 設定]　

1-1. SSHサーバ設定
- 参考：[SSH構成を作成する](https://pleiades.io/help/pycharm/create-ssh-configurations.html)
```
  1. ファイル > 設定 > ツール > SSH 設定を選択
  2. +クリックで設定を新規作成
  3. 接続パラメータを設定
    ホスト名：IP address
    ユーザ名：ログインアカウント名
    認証方法：キーペア　※　秘密鍵を設定
  4. 接続テストを実行し、接続設定を確認  
```

1-2. SSHサーバの接続
- 参考：[SSH ターミナルを実行](https://pleiades.io/help/pycharm/running-ssh-terminal.html)

```
  1. ツール > SSHセッションの開始を選択
  2. 接続先のサーバを選択する
  3. サーバに接続されたターミナルが表示される
```

### 2. リモートサーバのPythonインタプリタを設定する

2-1. 初期設定
- 参考：[SSH を使用してインタープリターを構成する](https://pleiades.io/help/pycharm/configuring-remote-interpreters-via-ssh.html)
```
  1. ファイル > 設定 > プロジェクト > Python インタープリター を選択
  2. 次に、歯車アイコンをクリックして、追加を選択
  3. Python インタープリターの追加ダイアログの左側のペインで、SSH インタープリターをクリック
  4. 既存サーバー構成を選択し、SSH接続設定したサーバを選択
  5. ターゲットサーバーに接続するための認証の詳細を入力
  6. 次のダイアログウィンドウで、目的の Python インタープリターへのパスを確認(例：/usr/bin/python3)
  7. インタープリターの追加を完了するには、完了をクリック
```

### 3. リモートサーバへローカルファイルを転送する
- 参考：[ファイルのアップロードとダウンロード](https://pleiades.io/help/pycharm/uploading-and-downloading-files.html)
```
　以下のどれかで行う
　# 方法1
  1. アップロード対象のファイルまたは、ディレクトリを選択する
  2. 次に、ツール > デプロイ > アップロード を選択する。
  3. 次に、アップロード先のメニューが表示されるので、アップロード先のサーバを選択する
  # 方法2
  1. アップロード対象のファイルまたは、ディレクトリを選択し、右クリックする
  2. 次に、デプロイ > アップロード を選択する。
  3. 次に、アップロード先のメニューが表示されるので、アップロード先のサーバを選択する
```

## FAQ

### Q. import文で自作モジュール内のファイルが認識されないずにエラーになる場合がある。
Ans. 該当パッケージに<pre>__init__.py</pre>を追加して実行する
