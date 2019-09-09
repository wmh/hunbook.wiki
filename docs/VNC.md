## server

* `~/.vnc/xstartup`

```sh
#!/bin/sh
# Uncomment the following two lines for normal desktop:
unset SESSION_MANAGER
exec /etc/X11/xinit/xinitrc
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
