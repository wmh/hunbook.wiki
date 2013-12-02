## cURL

*  `-i` 顯示 header

```sh
curl -i https://api.github.com/users/wmh
```

* `-u` 帶入帳號/密碼

```sh
curl -i -u username https://api.github.com/users/wmh
```

```sh
curl -i -u username:password https://api.github.com/users/wmh
```

## wget

* 直接使用 header 提供的檔名存檔

```sh
wget --content-disposition
```