



```sh
sudo docker run -d --restart unless-stopped \
    -v /data/docker/srs:/usr/local/srs \
    -p 1935:1935 -p 1985:1985 -p 8080:8080 \
    ossrs/srs:3
```
