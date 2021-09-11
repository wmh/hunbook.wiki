## gm - crop

```
gm convert 'dino.png' -crop 24x24+0+0  dino0.png
gm convert 'dino.png' -crop 24x24+24+0 dino1.png
gm convert 'dino.png' -crop 24x24+48+0 dino2.png
```

## SSH

* reverse ssh tunnel

```sh
# reverse tunnel remote_port:localhost:local_port
ssh -NfR 3128:localhost:3128 rdp

# 把自己的 2222 port 給 remote 3333，在 remote 用 3333 等於連到自己的 2222
ssh -NfR 3333:localhost:2222 remote
```

```conf
# system
export HTTP_PROXY="http://localhost:3128/"
export HTTPS_PROXY="http://localhost:3128/"

# /etc/wgetrc
use_proxy = on
http_proxy = http://localhost:3128/
https_proxy = http://localhost:3128/

# /etc/apt/apt.conf
Acquire::http::Proxy "http://localhost:3128";

# /etc/systemd/system/docker.service.d/https-proxy.conf
[Service]
Environment="HTTPS_PROXY=http://127.0.0.1:3128/" "HTTP_PROXY=http://127.0.0.1:3128/"

# npm
npm config set proxy http://localhost:3128/
npm config set https-proxy http://localhost:3128/

# snap
sudo snap set system proxy.http="http://127.0.0.1:3128/"
sudo snap set system proxy.https="http://127.0.0.1:3128/"

# /etc/maven/settings.xml
<proxies>
  <proxy>
    <id>dev-proxy</id>
    <active>true</active>
    <protocol>http</protocol>
    <username></username>
    <password></password>
    <host>host</host>
    <port>port</port>
    <nonProxyHosts>ignore1.example.com|ignore2.example.com</nonProxyHosts>
  </proxy>
</proxies>

```

## Harddisk

```
smartctl -H /dev/sda
```

## while
while true; do             ;done

## awk

```
aws s3 ls s3:/my-bucket/ | awk '{print $4}'
```

* split

```
awk '{split($7,a,"/"); print a[5]}'
```

## cut

```
cut -c 1-100 logfile
```

```
cat logfile | cut -c 1-100 | less
```

## sed

* Show single line

```
sed -n '123p' myfile
```

* Remove first N lines

```
sed -i '1,10d' myfile
```

* Replace string

```
sed 's/{OLD}/{NEW}/g' myfile
```

## misc

* terminal title

```sh
printf '\033]2;My Title!!\a'
```

* date

``` sh
$ date -d '1 day ago' +%Y-%m-%d__%H:%M:%S__%T
2021-01-01__10:01:57__10:01:57
```

* alternatives
```
sudo update-alternatives --config java
```

* HDD speed
```
sudo hdparm -Tt /dev/sda
```
```
dd if=/dev/zero of=/tmp/output bs=8k count=10k; rm -f /tmp/output
```

* lsof

```
lsof | grep deleted
```

## history completion

* Ubuntu
```
bind '"":history-search-forward'
```

* CentOS
```
# ~/.inputrc
"\e[A": history-search-backward
"\e[B": history-search-forward
```

* .zshrc
```
bindkey '^[OA' history-search-backward
bindkey '^[OB' history-search-forward
```

## tc

```
tc qdisc show
tc class show dev eth0
tc filter show dev eth0
```

## rpm

* find package by file

```
# rpm -qf /usr/bin/scp
openssh-clients-5.3p1-123.el6_9.x86_64
```

## 获取占用CPU高：

```
cat >/opt/kingsoft/CPUUtilization-high-pull.sh<<EOF
#!/bin/bash
echo " " >> /data/log/CPUtilization_process.log
date >> /data/log/CPUtilization_process.log
ps -eo pcpu,pid,user,args | sort -k1 -r | head -10 >> /data/log/CPUtilization_process.log
mpstat -P 0 1 10 >> /data/log/CPUtilization_process.log
sleep 60
EOF

chmod +x /opt/kingsoft/CPUUtilization-high-pull.sh

echo "*/2 * * * * root /bin/bash /opt/kingsoft/CPUUtilization-high-pull.sh" >> /etc/cron.d/CPUUtilization-high-pull
```

## 获取占用内存高：

```
cat >/opt/kingsoft/memory-high-pull.sh<<EOF
#!/bin/bash
ps -eo user,%cpu,%mem,rsz,args|sort -rnk4|awk 'BEGIN {printf "%8s\\t%6s\\t%6s\\t%8s\\t%s\\n","USER","%CPU","%MEM","RSZ","COMMAND"}{printf "%8s\\t%6s\\t%6s\\t%8s MB\\t%-12s\\n",$1,$2,$3,$4/1024,$5}'|head -n10 >> /data/log/memory_process.log
sleep 60
EOF

chmod +x /opt/kingsoft/memory-high-pull.sh
echo "*/2 * * * * root /bin/bash /opt/kingsoft/memory-high-pull.sh" >> /etc/cron.d/memory-high-pull
```
