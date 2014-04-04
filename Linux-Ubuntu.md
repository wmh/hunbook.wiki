## My PC

+ LiLi USB Creator + SY-H61-U3M
 + Ubuntu Server 13.10 x86_64 --> USB Mode: Forced FDD
 + Ubuntu Server 13.10 i386 --> USB Mode: Auto

## Install Ubuntu inside Win7

+ Boot From Ubuntu USB
+ Choose Install Ubuntu in Win7
+ Restart in Win7
+ Use Wubi (It works now!)

## apt source

+ vim /etc/apt/sources.list
```
:%s/us.archive.ubuntu.com/free.nchc.org.tw/g
```
