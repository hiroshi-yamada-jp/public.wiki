
# VScode

## VSCodeでSwaggerを利用する

<特徴>
- VSCodeのプラグインだけで利用可能で導入が簡単
- yamlファイルで記述されたOpenAPI文書をSwaggerドキュメントの表示・実行が可能　※　表示形式が素晴らしい


<参考資料>
- 公式：[Swagger Viewer](https://marketplace.visualstudio.com/items?itemName=Arjun.swagger-viewer)
- [Visual Studio CodeでSwagger viewerを導入する方法](https://qiita.com/ogomr/items/0b5c4de7f38fd1482a48)

<備考>　Swagger viewer類似ツールとして、以下も同様な機能を持つ
- 公式：[OpenAPI (Swagger) Editor](https://omathin.com/2020/08/01/visualstudiocode-swagge-viewer/)

## VSCへのSwagger Viewerセットアップ
1. VSCode をインストール
1. VSCodeに以下のアドオンを追加
    - Swagger Viewer : yaml形式のOpenAPIの表示
1. VSCodeを再起動
1. yamlファイルでopen APIを作成する
1. yamlファイルをSwagger Viewerで表示する。
　※　表示 > コマンドパレットを開き、"Preview Swagger"を入力する。
　※　または、ショートカットキー(Shift＋Alt+P)でも実行可能
