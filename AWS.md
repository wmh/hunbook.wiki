## Athena

* partition
 * 可節省掃描的資料容量（省錢）
 * s3 路徑和資料來源都必須要有 partition 的欄位



## Redshift

* COPY
 * target table 欄位可以比較多，給 FILLRECORD 參數可填入預設值
 * source 欄位比較多則會出錯，只能先存到暫存表再複製到目的表

```
COPY public.test1(datetime,host,mcc,uuid,cnl,dt)
  FROM 's3://my-bucket/my/path/app.log'
  CREDENTIALS 'aws_access_key_id=A...Q;aws_secret_access_key=0...N'
  FILLRECORD TRUNCATECOLUMNS IGNOREBLANKLINES MAXERROR 100;
```

```
UNLOAD ('SELECT DISTINCT uuid FROM test1 WHERE uuid<>\\'\\' AND (mcc=\\'310\\' OR mcc=\\'311\\')')
  TO 's3://my-bucket/my/path/uuid.log'
  CREDENTIALS 'aws_access_key_id=A...Q;aws_secret_access_key=0...N'
  GZIP NULL '' ALLOWOVERWRITE;
```
