## SQLリファレンス
- w3schools: [SQL Tutorial](https://www.w3schools.com/sql/default.asp) ※　実行環境がついたチュートリアルでとてもわかりやすい
- SPARC SQL ガイド：[SQL構文](http://mogile.web.fc2.com/spark/sql-ref-syntax.html)　総括的な構文
- Zenn:[サクッと始めるデータベース構築【SQL / NoSQL / newSQL】](https://zenn.dev/umi_mori/books/331c0c9ef9e5f0)
- [SQL構文](https://rfs.jp/sb/sql#chapter)
- [SQL 逆引き一覧](https://style.potepan.com/articles/25967.html)

## DML

```sql
/* DML */ 
SELECT * FROM default.athena_t01 WHERE id > 3 and id < 10
SELECT id,name  FROM default.athena_t01 WHERE id > 3 and id < 10
SELECT name,count FROM default.athena_t01 WHERE name LIKE '%川%'
```

## DDL

```sql
/* DDL */ 
CREATE DATABASE IF NOT EXISTS db;
DROP DATABASE IF EXISTS db;
CREATE EXTERNAL TABLE IF NOT EXISTS db.msfstable (
         ID int,
         Name string,
         Count int
    )
    ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
    LOCATION 's3://ms-fs-bucket-u07/athena'
    TBLPROPERTIES ('has_encrypted_data'='false', 'skip.header.line.count'='1')
SHOW CREATE TABLE db.msfstable;  # TABLE CREAT属性表示
DROP TABLE IF EXISTS db.msfstable;
DESCRIBE default.test01;
SHOW DATABASES ;
```