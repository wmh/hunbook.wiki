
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
