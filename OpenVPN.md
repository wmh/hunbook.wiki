
## Forwarding

* `/etc/sysctl.conf`

```
net.ipv4.ip_forward=1
```

* iptables

```
iptables -I FORWARD -i tun+ -o eth0 -j ACCEPT
iptables -I FORWARD -i eth0 -o tun+ -j ACCEPT
```
