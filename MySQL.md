
## 5.7 root without password

```sql
use mysql;
update user set authentication_string=password(''), plugin='mysql_native_password' where user='root';
flush privileges;
```

## JSON

```sql
SET tags=JSON_ARRAY_APPEND(tags, '$', 'Tag4')
```

```sql
SET tags=JSON_SET(tags, "$[0]", "Tag5")
```

```sql
select JSON_SEARCH(tags, 'all', 'Tag3') from t1;
```

```sql
select id, tags->"$[0]" from t1;
```

## Geometry

## load ip-country to mysql

```sql
SHOW VARIABLES LIKE "secure_file_priv";
```

```sh
$ sudo cp ipcountry.csv /var/lib/mysql-files/
```

```sql
LOAD DATA INFILE '/var/lib/mysql-files/ipcountry.csv'
INTO TABLE ipcountry
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
/* IGNORE 1 ROWS */
;
```
