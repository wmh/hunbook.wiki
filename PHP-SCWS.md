```
wget -q -O - http://www.xunsearch.com/scws/down/scws-1.2.1.tar.bz2 | tar xjf -
cd scws-1.2.1 ; ./configure ; sudo make install
(==> installed in /usr/local/bin/scws)
```

```
./configure --with-scws=/usr/local --with-php-config=/usr/bin/php-config
```

```
cd /etc/php5/mods-available
sudo vim scws.ini
extension = scws.so
scws.default.charset = utf-8
scws.default.fpath = $prefix/etc
```

```
cd /etc/php5/cli/conf.d
sudo ln -s ../../mods-available/scws.ini 50-scws.ini
```

```
cd /etc/php5/apache2/conf.d/
sudo ln -s ../../mods-available/scws.ini 50-scws.ini
sudo service apache2 restart
```
