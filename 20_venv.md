
### Step4. 仮想環境の作成と初期設定
```bash
# 仮想環境を作成
## Case1. システムデフォルトのpython3(例3.8)で仮想環境を作る場合
python3 -m venv py38_env
## Case2. 追加インストールしたpython(例:3.9)で仮想環境を作る場合
python3.9 -m venv py39_env

# 仮想環境に入る: 以下のどちらを実施
source ./py38_env/bin/activate
source ./py39_env/bin/activate
# 仮想環境のpythonバージョンを確認
python -V
pip list
# 初期パッケージを更新
pip install -U pip setuptools
# 必要パッケージをインストール
pip install fastapi[all]
pip install -r requirements.txt
# 全パッケージのインストール完了後にfreeze
pip freeze > requirements.txt
# 仮想環境から抜け出す
deactivate
```