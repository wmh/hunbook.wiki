


```sh
certbot --version

certbot certificates

certbot certonly --manual --agree-tos \
    -d "*.example.com" \
    -d example.com \
    --email you@example.com \
    --preferred-challenges dns \
    --manual-public-ip-logging-ok \
    --server https://acme-v02.api.letsencrypt.org/directory \
```

```sh
/usr/local/bin/certbot renew -q -a certbot-plugin-gandi:dns --certbot-plugin-gandi:dns-credentials /etc/letsencrypt/gandi/gandi.ini --server https://acme-v02.api.letsencrypt.org/directory
```
