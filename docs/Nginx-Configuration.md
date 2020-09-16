
## build

```
sudo apt-get update
sudo apt-get install libpcre3 libpcre3-dev
sudo apt-get install zlib1g-dev
```

## php7.2-fpm

```conf
location ~ [^/]\.php(/|$) {
    fastcgi_split_path_info ^(.+?\.php)(/.*)$;
    set $path_info $fastcgi_path_info;
    fastcgi_param PATH_INFO $path_info;
    fastcgi_param XBTW_RUNTIME_ENVIRONMENT dev;
    fastcgi_param RUNTIME_ENVIRONMENT dev;

    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
}
```

## Proxy

```conf
location /ccapi/ {
    rewrite ^/ccapi/(.*) /$1 break;
    proxy_pass https://min-api.cryptocompare.com;
}
```

* zimg

```conf
location ~ "^/([0-9a-f]{32})_(80|150|200)x(80|150|200)(.jpg|.png|.gif)?" {
    proxy_pass http://127.0.0.1:9869/$1?w=$2&h=$3;
}

location ~ "^/([0-9a-f]{32})(\??.*)" {
    proxy_pass http://127.0.0.1:9869/$1;
}

location ~ "^/upload" {
    proxy_pass http://127.0.0.1:9869;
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
