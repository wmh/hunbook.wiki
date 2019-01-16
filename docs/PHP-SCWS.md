## Installation

```
wget -q -O - http://www.xunsearch.com/scws/down/scws-1.2.3.tar.bz2 | tar xjf -
cd scws-1.2.3 ; ./configure ; sudo make install
(==> installed in /usr/local/scws)
```

```
./configure --with-scws=/usr/local --with-php-config=/usr/bin/php-config
```

```
cd /etc/php/7.0/mods-available
sudo vim scws.ini
extension = scws.so
scws.default.charset = utf-8
scws.default.fpath = $prefix/etc
```

```
cd /etc/php/7.0/cli/conf.d
sudo ln -s ../../mods-available/scws.ini 50-scws.ini
```

```
cd /etc/php/7.0/apache2/conf.d
sudo ln -s ../../mods-available/scws.ini 50-scws.ini
sudo service apache2 restart
```

## Dictionary

* http://www.xunsearch.com/scws/download.php

```
wget http://www.xunsearch.com/scws/down/scws-dict-cht-utf8.tar.bz2
tar jxvf scws-dict-cht-utf8.tar.bz2
```

## Test Script

```php
<?php
$sh = scws_open();
scws_set_charset($sh, 'utf-8');
scws_set_dict($sh, './dict_cht.utf8.xdb');
scws_set_rule($sh, './scws-1.2.1/etc/rules_cht.utf8.ini');
$text = "這是一個新的建築與設計節目，將會介紹八位普立茲克獎建築大師及台灣傑出設計師。";
scws_send_text($sh, $text);
$top = scws_get_tops($sh, 5);
foreach ($top as $data) {
    echo $data['word'], "\t\t", $data['weight'], "\t", $data['attr'], "\t", $data['times'], "\n";
}
```

```
建築            13.479999542236 n       2
台灣            11.039999961853 ns      1
設計師          9.3100004196167 n       1
傑出            9.1599998474121 a       1
大師            7.9499998092651 n       1
```
