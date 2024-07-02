## 公式
- 英：[Streamlit](https://streamlit.io/) | [Documentation](https://docs.streamlit.io/)
- 追加コンポーネント一覧:[Components](https://streamlit.io/components)
  - Edior GUI:[streamlit_ace](https://github.com/okld/streamlit-ace)

### 一般サイト
- datacamp(英):[Python Tutorial: Streamlit](https://www.datacamp.com/community/tutorials/streamlit) 👍 
- qiita：[Streamlit を用いたデータ分析アプリ制作](https://qiita.com/keisuke-ota/items/a18f158389f1585a9aa0)
- [Python: Streamlit を使って手早く WebUI 付きのプロトタイプを作る](https://blog.amedama.jp/entry/streamlit-tutorial)

## Tips

### PyCharm からstreamlitアプリを実行　[実行ファイルを選択　> 実行構成の変更]
1. 実行ファイルを選択　> 実行構成の変更　を選択
2. インタープリタオプション欄に次の文字列を設定して起動: `-m streamlit run`
  - 上記設定により、次の実行と同じ意味になる：`python -m streamlit run <file-name>`

### PyCharm からstreamlitアプリをデバッグ付きで実行　[実行ファイルを選択　> 実行構成の変更]
参考:Qiita:[StreamlitをPyCharmでデバックする](https://qiita.com/ohru131/items/bf4f596060cd6c86cb35)
1. 実行ファイルを選択　> 実行構成の変更　を選択
2. script選択欄をmoduleに変更しstreamlitを記入
3. その下のに`run xxxx.py`を記入(xxx.pyは実行するファイル名)
4. debug起動する(私の実行環境では通常のrun起動も可能だった)


### PyCharmを使ってstreamlitアプリのデバッグ起動を可能にする方法
- 参考: stackoverflow:[How to run/debug a streamlit application from an IDE](https://stackoverflow.com/questions/60172282/how-to-run-debug-a-streamlit-application-from-an-ide)

上記記事を参考に、下記ファイルを作成して、streamlitアプリのメインファイルを起動すると、実行可能（デバッガなしでも実行可能となる）

```python
# filename: run.py

from streamlit.web import bootstrap

real_script = 'main_script.py'  # main_script.pyは起動するstreamlitの実行ファイル名で置き換える
bootstrap.run(real_script, f'run.py {real_script}', [], {})
```







