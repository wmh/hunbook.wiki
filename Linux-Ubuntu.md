## My PC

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
