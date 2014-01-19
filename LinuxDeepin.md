
# apt source

```sh
#!/bin/bash
cd /usr/share/deepin-software-center/mirrors
create (){
sudo tee -a ncnu.edu.tw.ini  <<==
[mirror]
name[zh_CN] = 國立暨南國際大學
name[en_US] = NCNU (http)
name[zh_TW] = 國立暨南國際大學
name[zh_HK] = 國立暨南國際大學
deepin_url = http://ftp.ncnu.edu.tw/Linux/Deepin/deepin
ubuntu_url = http://ftp.ncnu.edu.tw/ubuntu
==
sudo tee -a ftp.ncnu.edu.tw.ini  <<==
[mirror]
name[zh_CN] = 國立暨南國際大學 (ftp)
name[en_US] = NCNU (ftp)
name[zh_TW] = 國立暨南國際大學 (ftp)
name[zh_HK] = 國立暨南國際大學 (ftp)
ubuntu_url = ftp://ftp.ncnu.edu.tw/ubuntu
deepin_url = ftp://ftp.ncnu.edu.tw/Linux/Deepin/deepin
==
}
clean (){
	sudo rm -f ncnu.edu.tw.ini ftp.ncnu.edu.tw.ini
	echo "clean ok"
}

if [[ $1 = "clean" ]] ;then
	clean
else
	clean
	create
fi
```