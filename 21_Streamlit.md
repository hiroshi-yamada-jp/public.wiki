## 公式
- 英：[Streamlit](https://streamlit.io/) | [Documentation](https://docs.streamlit.io/)
- 追加コンポーネント一覧:[Components](https://streamlit.io/components)
  - Edior GUI:[streamlit_ace](https://github.com/okld/streamlit-ace)

### 一般サイト
- datacamp(英):[Python Tutorial: Streamlit](https://www.datacamp.com/community/tutorials/streamlit) 👍 
- qiita：[Streamlit を用いたデータ分析アプリ制作](https://qiita.com/keisuke-ota/items/a18f158389f1585a9aa0)
- [Python: Streamlit を使って手早く WebUI 付きのプロトタイプを作る](https://blog.amedama.jp/entry/streamlit-tutorial)

## Tips

### PyCharm を使ってstreamlitアプリを実行
#### 方法1: (debug実行も可能)
参考:Qiita:[StreamlitをPyCharmでデバックする](https://qiita.com/ohru131/items/bf4f596060cd6c86cb35)
1. 実行ファイルを選択　> 実行構成の変更　を選択
2. script選択欄をmoduleに変更し、空欄枠にstreamlitを記入
3. その下の空欄に`run xxxx.py`を記入(xxx.pyは実行するファイル名)
4. debug起動または通常起動する

#### 方法2: (debug実行不可)
1. 実行ファイルを選択　> 実行構成の変更　を選択
2. インタープリタオプション欄に次の文字列を設定して起動: `-m streamlit run`
  - 上記設定により、次の実行と同じ意味になる：`python -m streamlit run <file-name>`


#### 方法3: (現在は、実行するとエラーが発生するようになった)
- 参考: stackoverflow:[How to run/debug a streamlit application from an IDE](https://stackoverflow.com/questions/60172282/how-to-run-debug-a-streamlit-application-from-an-ide)

下記ファイルを作成して、streamlitアプリのメインファイルを起動する

```python
# filename: run.py

from streamlit.web import bootstrap

real_script = 'main_script.py'  # main_script.pyは起動するstreamlitの実行ファイル名で置き換える
bootstrap.run(real_script, f'run.py {real_script}', [], {})
```

### 実装上の注意点

#### パラメータの値を変更すると、メインループの頭から再実行される
- 複数パラメータをいじる機能を実装する場合はst.formを使って一括変更させると多少、再実行の頻度を減らせるかも

#### 属性名で同じ名前を使いまわすと実行エラーが発生

