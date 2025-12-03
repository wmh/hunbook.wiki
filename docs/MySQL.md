## Enable query log

```
SET global general_log_file='/tmp/mysql-query.log';
SET global log_output = 'file';
SET global general_log = on;
```

## Dump

* `--no-data` - schema only

```sh
/usr/bin/mysqldump database_name --lock-tables=FALSE --column-statistics=0 --no-data --dump-date=false
```

## MySQL 8.0 docker

```sh
docker pull mysql:8.0
```

* 跑 mysql docker

```sh
docker run --name mysql8 \
    --restart unless-stopped \
    -e MYSQL_ROOT_PASSWORD=CHANGE_THIS_PASSWORD \
    -v mysql8-data:/var/lib/mysql \
    -p 3306:3306 \
    -d \
    mysql:8.0
```

**Security Note:** Replace `CHANGE_THIS_PASSWORD` with a strong password and consider:
- Not exposing port 3306 externally (remove `-p` flag for internal-only access)
- Using MySQL secrets or environment variable files instead of command-line arguments

* **MySQL 8 docker 跑起來後大約要等十幾秒鐘後才能連線**

```sh
mysql -h 127.0.0.1 -P 3306 -u root -p
```

## docker phpmyadmin

```sh
docker pull phpmyadmin:latest

docker run --name phpmyadmin -d \
    --restart unless-stopped \
    --link mysql57:db \
    -e PMA_ARBITRARY=1 \
    -p 9980:80 \
    -v /Users/wmh/.config/phpmyadmin/config.user.inc.php:/etc/phpmyadmin/config.user.inc.php \
    phpmyadmin
```

## Timezone

**Client 要明確表示自己的時區，Date/Time/Timestamp 才會正確顯示及處理**

### mysql client

```sql
SET time_zone='+08:00'
```

### phpmyadmin

```php
$cfg['Servers'][$i]['SessionTimeZone'] = '+08:00';
```

### sqlx - golang

* go 比較特別，內部都是 UTC 時間，作為 Client 時，要表明自己為 UTC 時間

```go
const dsn = "root@tcp(localhost:3306)/test?parseTime=true&time_zone=%27%2B00:00%27"
```

or

```go
db.MustExec(`SET time_zone='+00:00'`)
```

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
