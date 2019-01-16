
## HTTPS

* mitmproxy CA certificate - http://docs.mitmproxy.org/en/stable/certinstall.html
 * Ubuntu/Debian - http://askubuntu.com/questions/73287/how-do-i-install-a-root-certificate/94861#94861

```sh
$ sudo mkdir /usr/share/ca-certificates/extra

$ sudo cp ~/.mitmproxy/mitmproxy-ca-cert.cer /usr/share/ca-certificates/extra/

$ sudo vim /etc/ca-certificates.conf
extra/mitmproxy-ca-cert.cer

$ sudo dpkg-reconfigure ca-certificates
```

* run mitmproxy

```sh
$ sudo mitmproxy -a IP_ADDR -p PORT —-no-upstream-cert
```
