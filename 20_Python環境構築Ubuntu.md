## Ubuntu での環境構築

### WSL Ubuntu20.4の実施例

Step1. Python & PIPインストール
```bash
# Python バージョン確認。3.8が標準インストール済なので、通常は更新不要
which python3 or python
python3 -V

#　pip3をインストール
sudo apt update
sudo apt install -y python3-pip
which pip3 or pip
pip3 -V
```

Step2. pipenvを共通環境にインストール
```bash
# pipenvを共通環境にインストール
sudo pip3 install pipenv  # 共通環境にインストールする場合
pipenv -h
which pipenv
```

Step3. pipenvで環境構築
```bash
# pipenv環境を構築
mkdir [xxxxx]
cd [xxxxx]
# 仮想環境の作成（3.8の環境を作成する場合）
pipenv --python 3.8

# pipenvで作られた仮想環境シェルを有効化
pipenv shell

# 必要ライブラリを仮想環境にインストール
pipenv install <package>
 or
pipenv install -r requirements.txt
```


$ python --version
```
```

## Windows10
- 略