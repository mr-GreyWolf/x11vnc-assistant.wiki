# x11vnc-assistant

![x11vnc Logo](https://github.com/mr-GreyWolf/x11vnc-assistant/blob/master/icons/x11vnc24.png)

**Remote assistant**

The script is written in Python, the graphical user interface is implemented using the [wxWidgets](https://github.com/wxWidgets/wxWidgets) library.

This solution allows the user to independently enable / disable access to his session on the server; for access, the [x11vnc](http://www.karlrunge.com/x11vnc/) server is used, which is run as the current user.

This solution can be useful for the following tasks:
* Providing technical support to the user (management)
* The user can broadcast their actions to other users (view only)

The type of connection to the session is determined by the type of password:
* view only
* for management

Information to connect to the session:
* Server name
* Port number
* Password to manage
* Password to view

All these parameters are also available in the form of a list, so it is convenient to copy them.

To connect to a user session, you can use any RDP client; when connecting to a terminal server (the Server Name parameter), you only need to select the appropriate connection, for example x11vnc and specify the appropriate Port number and Password.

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