## S3

* AWS S3 cli 的 cp 沒有 copy folder 的概念，會把來源打散
 * 相當於 linux `cp somewhere/folder/* ./ -r`
```
aws --profile mybucket s3 cp s3://mybucket/folder ./ --recursive
```
```
download: s3://mybucket/folder/sub-folder/a.png to sub-folder/a.png
download: s3://mybucket/folder/sub-folder/b.png to sub-folder/b.png
```

 * 反之也是
```
aws --profile mybucket s3 cp sub-folder s3://mybucket/folder --recursive
```
```
upload: sub-folder/a.png to s3://mybucket/folder/a.zip
```

* sync 則以 folder 為主
```
aws s3 sync /data/backup-folder s3://mybucket/backup-folder
```

 * 以月份和主機名區分目錄的備份方式
 ```
 export AWS_ACCESS_KEY_ID=...;
 export AWS_SECRET_ACCESS_KEY=...;
 YESTERDAY_YM=`date -d yesterday +%Y.%m`
 /usr/bin/aws s3 sync \
     /path/to/mylogs/ \
     s3://mybucket/mylogs/${YESTERDAY_YM}/${HOSTNAME}/ \
     --exclude "*" \
     --include "prefix.log.${YESTERDAY_YM}*";
 ```
