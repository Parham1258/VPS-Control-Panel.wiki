# What is noVNC
[noVNC](https://novnc.com/) is the open-source VNC client that runs on a browser
# Installation
First, enable VNC for your VMware Workstation VM\
Then you must clone the noVNC GitHub repo on `/static/`
```sh
cd static
git clone https://github.com/novnc/noVNC
```
Now you should run websockify\
Install websockify first
```
pip install websockify
```
Then run websockify
```
websockify 0.0.0.0:noVNC Port localhost:VNC Port
```
Done! you can use noVNC now.