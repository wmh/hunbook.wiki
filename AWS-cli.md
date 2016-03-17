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
