```
git clone https://github.com/andrewmriley/PHP-Speed-Tests.git
```

## Ubuntu 13.10 i386

* PHP 5.5.3-1ubuntu2.2
* Apache/2.4.6

### cli

```
$ php variables.php
(int control) time: 1.4791431427002
(int string) time: 2.2059090137482
(intval string) time: 2.9872889518738
(int int) time: 1.8500099182129
(intval int) time: 2.6770219802856
(int string int) time: 2.2576248645782
(intval string int) time: 3.0368509292603
(int real) time: 1.9482262134552
(intval real) time: 2.7326838970184
```

### apache2

```
# ab -n 5000 -c 100 http://localhost/date.php

; without opcache
Time taken for tests:   0.553 seconds
Requests per second:    9044.34 [#/sec] (mean)
```

## LinuxDeepin

* PHP 5.4.9-4ubuntu2.4
* Apache/2.2.22

### cli

```
# php variables.php
(int control) time: 1.4676990509033
(int string) time: 2.0603880882263
(intval string) time: 2.8033990859985
(int int) time: 1.7817809581757
(intval int) time: 2.5697360038757
(int string int) time: 2.3859360218048
(intval string int) time: 2.8841707706451
(int real) time: 1.8401849269867
(intval real) time: 2.5940158367157
```

### apache2

* date.php
```php
<?php 
echo date('Y-m-d H:i:s');
```

```
# ab -n 5000 -c 100 http://localhost/date.php

; without apc
Time taken for tests:   1.183 seconds
Requests per second:    4225.55 [#/sec] (mean)

; with apc
Time taken for tests:   0.835 seconds
Requests per second:    5991.58 [#/sec] (mean)
```