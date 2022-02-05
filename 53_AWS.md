# Amazon AWS

# EC2

## 初期設定
- [AWS EC2 AmazonLinux2 の初期設定はこれぐらいやっとけばいいかな](https://qiita.com/t_murotani/items/4ae1b7d09d1f22a56340)
- [【AWS】AmazonLinux2の初期設定リスト～これだけはやっとく～](https://pig-log.com/aws-initialsetting-amazonlinux2/)


# API Gateway

< AWS 公式資料>
- [API Gateway Top](https://aws.amazon.com/jp/api-gateway/)
- [AWS Black Belt Online Seminar:Amazon API Gateway 資料](https://aws.amazon.com/jp/blogs/news/webinar-bb-amazon-api-gateway-2019/)　: 最初にこれを見ると良い。
- [外部から AWS のバックエンドサービス利用を実現する仕組みをグラレコで解説](https://aws.amazon.com/jp/builders-flash/202004/awsgeek-api-gateway/)  : 図解が概念的にわかりやすい

### 1. API設定から検証までの流れ

<事前準備情報>

- Lambdaへの登録プログラム一式（API処理用）
- APIスキーマ情報(OpenAPI 3.0) JSONファイル
- 実行制御情報

<実施手順>
1. Lambdaへ作成したプログラムを登録する
2. API G/WでAPIを作成する
3. API G/WでAPIメソッドとLamdaプログラムの関連付を行う。

### 2. API G/Wにおける`Lambda統合プロキシ`の意味について

<参考>
  - Qiita: [API Gateway + Lambda プロキシ結合の使用有無による違い](https://qiita.com/yuuwatanabe/items/a3bd65e709f20574b6db)

<要点> 

```python
import json

def lambda_handler(event, context):
    # TODO implement
    return {
        'statusCode': 200,
        'body': json.dumps('Hello World')
    }

# Proxy統合した場合の表示結果(Body部の内容が表示)
  "Hello World"
# Proxy統合しない場合の表示結果 (return内容がそのまま表示)
  {
    statusCode: 200,
    body: ""Hello World""
  }
```

<要点> 統合プロキシを使うと、Queryパラメータがevent変数より取得可能となる

```python
# Access URI = /uri?id=15
import json

def lambda_handler(event, context):
    id = event['queryStringParameters']['id'] #　event変数内のQueryパラメータのアクセス
    return {
        'statusCode': 200,
        'body': json.dumps(id))  
    }
```

# Amazon Lambda

### 外部ライブラリの利用方法
#### Layerへのライブラリの登録方法#1
正規手順は、以下の参考文献を参考
- Qiita:[pandasをLambdaのLayerとして追加する](https://qiita.com/thimi0412/items/4c725ec2b26aef59e5bd)
-[AWS LambdaにLayerなるものが追加されたのでPythonで簡単に使ってみる](https://dev.classmethod.jp/articles/lambda-layer-simply-use-by-python/)
  
#### Layerへのライブラリの登録方法#2

- 先人のライブラリを確認し、利用する　※　本番環境では正規なやり方を推奨する
参考: Qiita: [AWS LambdaでPython外部ライブラリのLayerを作る前に](https://qiita.com/polarbear08/items/202752d5ffcb65595bd9)
1. [keithrozario/Klayers](https://github.com/keithrozario/Klayers)にアクセスする
2. 上記から[Klayers/deployments/python3.7/arns/ap-northeast-1.csv](https://github.com/keithrozario/Klayers/blob/master/deployments/python3.7/arns/ap-northeast-1.csv) をたどる
```
補足：サイト構造
  [deployments] -> [python3.x] -> [arns] -> [リージョン名]の構造
  従って、[python3.x]や[リージョン名]は、自分の利用に合わせて、選択する
``` 
3. 上記CSVから対象ライブラリのARNをコピーする。
```
補足：requestsのARN例
  arn:aws:lambda:ap-northeast-1:113088814899:layer:Klayers-python37-requests:14
```
4. AWS > Lambda 画面で利用関数を選択、Layerの追加を行う。
5. Layerの追加で`ARN を指定`を選択し、先ほどのARNを指定して追加ボタンを押す。
6. Lambda関数でimportした関数の動作確認を行う。


# AWS Cloud9
ブラウザでコードを記述、実行、デバッグできるクラウドベースの統合開発環境 (IDE)で、JavaScript、Python等の言語に対応しています。

## セットアップ手順
- 資料1: [AWS Cloud9の使い方を解説](https://nullpo-dev.net/aws/cloud9/)
- 資料2: [cloud9でpython学習とpipインストールについて](https://www.acrovision.jp/service/aws/?p=2972)

# Amazon Athena
Amazon S3上のデータに対して標準SQLを使用してデータ分析を簡易化するインタラクティブなクエリサービス。

<概要資料>
- AWS: [Amazon Athena](https://aws.amazon.com/jp/athena/)
- AWS: [Amazon Athena のよくある質問](https://aws.amazon.com/jp/athena/faqs/)：　概要がわかりやすい
- AWS：[AWS Black Belt Online Seminar： Amazon Athena 資料](https://aws.amazon.com/jp/blogs/news/webinar-bb-amazon-athena-2020/)　：　全容把握に最適
- [AWS のデータ分析⼊⾨](https://d0.awsstatic.com/events/jp/2017/summit/slide/D4T3-2.pdf) : AWSデータ分析用資料

<利用方法の資料>
- [AWSサービス「Amazon Athena」とは？](https://www.fenet.jp/aws/column/aws-beginner/301/) : よくまとまっている
- [Amazon AthenaでS3上のファイルにSQLアクセスしてみる](https://www.tdi.co.jp/miso/amazon-athena-s3-sql) - 図が使える
- Qiita:[入門 Amazon Athena](https://qiita.com/simonritchie/items/069c75059af3ba2ba914) : AWSコンソールの使い方の参考
- Qiita:[AWS Athena で CREATE TABLE する](https://qiita.com/yoshiyama_hana/items/3d532c7ecc5f08c0d040) : データごとのデータ定義が参考になりそう

# Amazon Glue
<概要資料>
- [AWS Black Belt Online Seminar：AWS Glue](https://www.youtube.com/watch?v=px96mjFoZwM)
- [AWS Glueを使ってRDSから S3+Athena環境を作ってみよう](https://www.youtube.com/watch?v=sR3vbH1G-tU) : わかりやすく、glue/athenaの実践で使える
  - 13:40: S3からGlueクローラを作成