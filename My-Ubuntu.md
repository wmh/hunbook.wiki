## S410

### apt

```
apt-get install libappindicator1 # for chrome
apt-get -f install
apt-get install git screen vim curl bison
apt-get install apache2 mysql-server php5 php5-curl phpmyadmin
apt-get install npm
apt-get install Mercurial # for go-find-references
apt-get install grc # universal coulouriser
```

### php

```
curl -sS https://getcomposer.org/installer | php
```

### npm

```
sudo npm install -g grunt-cli
```

### atom

* packages
  * atom-autocomplete-php
  * atom-beautify
  * editorconfig
  * file-icons
  * go-plus
  * gp-rename
  * linter
  * linter-jshint
  * linter-php
  * minimap

* https://github.com/FriendsOfPHP/PHP-CS-Fixer
* ```go get -v github.com/redefiance/go-find-references```


## G530

+ LiLi USB Creator + SY-H61-U3M
 + Ubuntu Server 13.10 x86_64 --> USB Mode: Forced FDD
 + Ubuntu Server 13.10 i386 --> USB Mode: Auto

## Install Ubuntu 14.04 inside Win7

+ Boot From Ubuntu USB
+ Choose Install Ubuntu in Win7
+ Restart in Win7
+ Use Wubi (It works now!)

### After kernel upgrade

+ If it can't boot from the new kernel, edit ```/boot/grub/grub.cfg``` to boot from the old kernel by default is a workaround.

## apt source

+ vim /etc/apt/sources.list
```
:%s/us.archive.ubuntu.com/free.nchc.org.tw/g
```
