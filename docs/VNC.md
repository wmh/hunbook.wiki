## server

* ubuntu 19.10
    * 需要先手動跑一次 `/usr/bin/fcitx-autostart &`
    * 才能 `vncserver -localhost no`
    * 或是 `sudo -u {user} vncserver -localhost no`

* `~/.vnc/xstartup`

```sh
#!/bin/sh

# Uncomment the following two lines for normal desktop:
unset SESSION_MANAGER
exec /etc/X11/xinit/xinitrc
exec /etc/X11/xinit/xinput.d/fcitx
/usr/bin/fcitx-autostart &
vncconfig -nowin &

[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
```

* commands

```sh
vncserver -kill :1

# if use kill -9
rm .X1-lock
rm /tmp/.X11-unix/X1
```

```sh
vncserver -localhost no
```
