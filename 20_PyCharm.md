## 参考情報
- 公式：[PyCharm](https://www.jetbrains.com/ja-jp/pycharm/)
  | [ダウンロード](https://www.jetbrains.com/ja-jp/pycharm/download/)
  | [ガイド](https://pleiades.io/help/pycharm/quick-start-guide.html)

## Tips:初期設定編

#### 日本語化[設定 > プラグイン] 
1. 設定 > プラグイン を選択
2. 検索窓で'japan'を入力し、`japanease Language Pack`をインストール

#### Proxy設定　[設定> 外観 > システム設定 >HTTPプロキシ]
参考:PyCharm：[HTTP プロキシ](https://pleiades.io/help/pycharm/settings-http-proxy.html)
1. 設定> 外観 > システム設定 > HTTPプロキシ を選択
2. Proxyサーバを設定: 例：手動プロキシー構成で設定: ```HTTP: proxy.xxx.com  PORT: 8008　プロキシなし：localhost等```
3. 接続確認ボタンで接続確認：　https://pypi.org/

#### エンコードタイプ設定[設定 > エディター > ファイル・エンコーディング]
設定方法：[ファイル・エンコード](https://pleiades.io/help/pycharm/configuring-individual-file-encoding.html)

1. 設定 > エディター > ファイル・エンコーディング を選択
2. エンコーディングを設定: 通常は、`UTF-8`

#### マウス操作でフォントサイズを変更[設定 > エディター > 一般]
1. 設定 > エディター > 一般 を選択
2. マウスコントロール: On

#### 全角・半角空白文字の表示[設定 > エディター > 外観]
1. 設定 > エディター > 一般 > 外観 を選択
2. 空白表示を`On`に設定

#### タブ入力をスペース文字に設定　[設定 > エディター > コードスタイル > Python]
1. 設定 > エディター > コードスタイル > Python を選択
2. タブとインデント欄で`タブ`を選択

#### 改行コード設定[設定 > エディター> コードスタイル]　※　複数OS環境ではLinux形式に統一する
1. 設定 > エディター > コードスタイル を選択
2. 一般タブで`改行コード`を設定

#### Docstring をgoogle形式に設定　[設定 > ツール > Python 統合ツール]
1. 設定 > ツール > Python 統合ツールを選択
2. Docstring 形式で`google`を選択
3. 関数定義等のでdoc　Stringを挿入すると自動でひな型を作成してくれる

#### コマンドターミナルの変更　[設定 > ツール > ターミナル]
1. 設定 > ツール >  ターミナルを選択
2. シェルパス欄で任意のものに変更する

## GitリポジトリからPycharmプロジェクト環境構築
#### Git連携: 下記資料を参照
- PyCharm公式:[Gitリポジトリをセットアップする](https://pleiades.io/help/pycharm/set-up-a-git-repository.html)
- PyCharm公式:[GitHub でホストされているプロジェクトを管理する](https://pleiades.io/help/pycharm/manage-projects-hosted-on-github.html)

#### Git連携手順
1. Git初期設定: [[60_Git]]を参照
2. GitHub(Gitlab)からクローンする
```cmd
# Cloneしたい場所に移動(通常、PycharmプロジェクトのTopディレクトリ）し、git環境からCloneする。
cd  C:\Users\xxxx\PycharmProjects
git clone https://url/xxx.git
 or
git clone -b <branch_name> https://url/xxx.git
```

3. PycharmからCloneしたディレクトリを開き、動作環境を設定する(git連携先/Python環境など)

## Tips:利用編

#### 改行コードの一括変換　[変換対象フォルダーを選択　> ファイル > ファイルプロパティ > 行セパレータ]
1. 変換対象フォルダー（またはファイル）を選択
2. ファイル > ファイルプロパティ > 行セパレータ　を選択
3. 変換したい改行コードを選択すると、指定フォルダー（またはファイル）の改行コードが一括変換される

#### Pipenv環境をPyCharmで利用する: 下記資料を参照
- pycharm公式:[Pipenv 環境を構成する](https://pleiades.io/help/pycharm/pipenv.html)

```
<要点>
1. Pipenvのインストール: pip install pipenv
2. Pipenvのパスを通す(Path変数の追加例)：　C:\Users\xxxx\AppData\Local\Programs\Python\Python38\Scripts\
3. pycharmの新規プロジェクトダイアログでpipenv を設定する 
```

#### poetry環境をPyCharmで利用する: 下記資料を参照
- pycharm公式:[poetry 環境を構成する](https://pleiades.io/help/pycharm/poetry.html)

```
<要点>
1. poetryのインストール　(Powershell)
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
2.  poetryのパスを通す(Path変数の追加例)：　C:\Users\xxxx\AppData\Roaming\Python\Scripts\
3.  poetryの確認：　poetry -V poetry --help
4. pycharmの新規プロジェクトダイアログでpoetry を設定する 
```

#### PyCharm からstreamlitアプリを直接実行　[実行ファイルを選択　> 実行構成の変更]
1. 実行ファイルを選択　> 実行構成の変更　を選択
2. インタープリタオプション欄に次の文字列を設定して起動: `-m streamlit run`
  - 上記設定により、次の実行と同じ意味になる：`python -m streamlit run <file-name>`

#### Proxy環境下のPyCharm仮想環境でpipコマンドを実行する

```bash
# 1. Proxy環境の設定
set HTTP_PROXY=http://user:pwd@proxy.com:8080
set HTTPS_PROXY=http://user:pwd@proxy.com:8080
# 2. 仮想環境に入る
venv\Scripts\activate.bat
# 3. pipコマンドを仮想環境で実行する
pip install -r requirements.txt
pip install fastapi[all]
# 4. 仮想環境から抜け出す
venv\Scripts\deactivate.bat
```

## WSL2環境のPythonを使って実行　※ 有償版のみ利用可能

#### WSL環境のPythonを使った実行 ※　お手軽
- 参考：公式:[WSLを使用してインタープリターを構成](https://pleiades.io/help/pycharm/using-wsl-as-a-remote-interpreter.html)

<概略>
1. WSL上にPython仮想環境を構築
```
1-1. 設定 > Pythonインタープリタ > インタープリタの追加でWSLを選択
1-2. Linuxディストリビューションを確認し、次へを選択
1-3. Virtualenv環境を選択し、基本インタープリタのバージョンを選択後に新規インタプリタを作成 ※　複数バージョンのPythonが存在しなければpython3でOK
```

2. Python仮想環境に必要パッケージをインストール
- 方法1. PycharmのGUIで必要パッケージを追加
- 方法2. WSLのPython仮想環境に入り、必要パッケージを追加
3. 環境構築完了後、Pychramから指定ファイルを実行する


## Remote環境のPythonを使って実行　※ 有償版のみ利用可能

#### リモート環境(SSH接続したLinux等）のPythonインタプリタを使った実行
<概略>
1. リモートサーバのSSH接続設定：　リモートサーバとSSH接続を有効にする設定を行う
2. リモートサーバのpythonインタプリタを設定：　リモートサーバ上のPythonインタプリタを利用する設定を行う
3. リモートサーバへローカルファイルを転送、またはgit clone：　リモートサーバにローカル環境と同じディレクトリ構成になる様にファイル転送する
4. 任意ファイルのデバッグを行う
5. バグが出たら、ローカルファイルを修正し、再度3～4を繰り返す。

<注意>
- SSHサーバの二段階認証を使う場合は、.sshファイルを設定する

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

### Q. import文で自作モジュール内のファイルが認識されずにimportエラーになる。
Ans. 該当パッケージに`__init__.py`を追加し、再実行してみる
