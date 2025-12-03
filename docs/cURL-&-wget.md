## cURL

```sh
echo '{"k":"v"}' | gzip | curl -v -i --data-binary @- -H "Content-Encoding: gzip" example.com
```

* `-i` 顯示 response header
* `-v` verbose，可觀察 request header

```sh
curl -i -v https://api.github.com/users/wmh
```

* `-b -c` 可存取 cookie

```sh
curl -b cookie.txt -c cookie.txt http://localhost/login
```

* `-D` 把 response header 寫入檔案

```sh
curl -D headers.txt http://localhost/
```

* `-d` POST

```sh
curl -d "user=username&password=your_password" http://localhost/login
```

**Security Note:** This is an example. In production, always use HTTPS for transmitting credentials.

* `-F` form string (for file upload)

```sh
curl -F "user=user" -F "key=val" -F "file=@/tmp/file.png" http://localhost/upload
```

* `-u` 帶入帳號/密碼

```sh
curl -i -u username https://api.github.com/users/wmh
```

```sh
curl -i -u username:password https://api.github.com/users/wmh
```

* S3 putObjct to presignedURL

```sh
curl -XPUT -H "Content-type: image/png" -T file.png {{presignedURL}}
```

* json body

```sh
curl --header "Content-Type: application/json" \
  --request POST \
  --data '{"username":"xyz","password":"xyz"}' \
  http://localhost:3000/api/login
```

## wget

* 直接使用 header 提供的檔名存檔

```sh
wget --content-disposition
```
