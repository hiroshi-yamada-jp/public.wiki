## SQLリファレンス
- Qiita: [SQL構文まとめ](https://qiita.com/tatsuya4150/items/69c2c9d318e5b93e6ccd)
- Qiita: [SQL文の基礎文法をまとめました](https://qiita.com/kaito_program/items/1b42d42e42f9cf868bf8)
- SPARC SQL ガイド：[SQL構文](http://mogile.web.fc2.com/spark/sql-ref-syntax.html)
- [SQL構文](https://rfs.jp/sb/sql#chapter) : よさそう
- [SQL 逆引き一覧](https://style.potepan.com/articles/25967.html)

# SQL構文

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