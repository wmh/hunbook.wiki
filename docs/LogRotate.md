## Conf Example

```
/tmp/log/*.log {
    daily
    dateext
    dateyesterday
    rotate 7
    missingok
    notifempty
    compress
    copytruncate
}
```
