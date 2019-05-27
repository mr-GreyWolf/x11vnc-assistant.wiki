# x11vnc-assistant

![x11vnc Logo](https://github.com/mr-GreyWolf/x11vnc-assistant/blob/master/icons/x11vnc24.png)

**Remote assistant**

## x11vnc-xrdp
Example settings for [xrdp](https://github.com/neutrinolabs/xrdp), section of file /etc/xrdp/xrdp.ini
```
[x11vnc]
name=x11vnc
lib=libvnc.so
ip=127.0.0.1
port=ask5901
username=na
password=ask
```
## IceWM
Example for run from [IceWM](https://github.com/bbidulock/icewm)
```
prog "=  Remote assistant" /opt/x11vnc-assistant/icons/x11vnc.ico /opt/x11vnc-assistant/x11vnc-assistant.py
```