

## Proxy

```conf
location /ccapi/ {
    rewrite ^/ccapi/(.*) /$1 break;
    proxy_pass https://min-api.cryptocompare.com;
}
```

## Direct Response

```conf
location ~* ./some/path/end$ {
   default_type application/json;
   return 200 '{"Status":0}';
}

location ~* ./another/path/.*$ {
   default_type application/json;
   return 200 '{"Status":0}';
}
```

## Multiple conditions

```
location ^~ /mycdn {
     if ($remote_addr = 127.0.0.1) { set $stat OK;}
     if ($remote_addr = 8.8.8.8) { set $stat OK;}
     if ($remote_addr = 8.8.4.4) { set $stat OK;}
     if ($stat != OK) {
         set $stat OUT;
     }
     if ($request_uri ~ ^/mycdn/myfunc/themes-resource/(.*)/banner.png$) {
         set $stat "${stat}1";
         set $theme_id $1;
     }
     if ($stat = OUT1) {
         rewrite ^ http://mycdn.example.com/myfunc/themes/$theme_id/banner.png;
     }
     if ($request_uri ~ ^/mycdn/myfunc/themes-beta/(.*)/(.*)$) {
         set $stat "${stat}2";
         set $theme_id $1;
         set $theme_file $2;
     }
     if ($stat = OUT2) {
         rewrite ^ http://mycdn.example.com/myfunc/themes/$theme_id/$theme_file;
     }
     if ($stat = OUT) {
         return 404;
     }
   alias /data/mycdn;
}
```
