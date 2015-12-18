

## sed

* Show single line

```
sed -n '123p' myfile
```

* Remove first N lines
```
sed -i '1,10d' myfile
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
