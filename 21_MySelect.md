## 選定ライブラリ

### ロギング関連

制約がない場合は、**loguru**の一択
- loguru:[公式](https://loguru.readthedocs.io/en/stable/api/logger.html) 

- ポイント
-- 簡単かつ使いやすく、ログのファイル保存やカラー表示も装備
-- FastApiやFlaskでの使い方も簡単

### Excel操作
決め手はないがとりあえず以下を使う
- openpyxl: Excel操作
- panadas: Excelファイルのデータ集計、集計結果の書き込み

### APIサーバ
制約がない場合は、FastAPIが現時点では一番便利、次点がFlask

- ポイント
-- SwageerUIにより、ドキュメント性も非常に高い（※　設計ドキュメントは、ソースをちゃんと書けばほぼ不要）
-- SwageerUIで、テストクライアントの作成不要で動作確認が可能
-- Flaskに比較的近いが、簡単かつ便利



