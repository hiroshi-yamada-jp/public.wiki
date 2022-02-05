## Linux系

### Ubuntu 20.04でのインストール実施例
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

## Windows10
- 略