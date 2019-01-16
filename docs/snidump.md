

## CentOS

```
yum install -y git libpcap-devel pcre-devel
git clone https://github.com/kontaxis/snidump.git
cd snidump
make
```

```
bin/snidump -i eth0
```
