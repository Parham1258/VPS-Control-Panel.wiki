# Compatibility
To install the VPS Control Panel you need to have VMware Workstation installed\
Below you can see a list of the supported VMware Workstation versions
| Vmware Workstation version | Supported | Description                                                   |
|----------------------------|:---------:|---------------------------------------------------------------|
| 17+                        | ✅        | Latest version, This panel is also created with this version  |
| 6 - 16                     | ⚠️        | You shouldn't use old versions as they may have issues and vulnerabilities, but if you still have to, it should work as long as `vmrun` is installed |
| 1 - 5                      | ❌        | There is no `vmrun` on these versions                         |

Compatible Operating Systems
| OS         | Supported | Description                             |
|------------|:---------:|-----------------------------------------|
| Windows 🪟  | ✅        | This panel is also created with Windows |
| Linux 🐧   | ✅        | Extra steps required                    |

## Windows Easy Install
To use Windows Install Script
- First, install the latest version of Python from https://www.python.org/ and make sure to check the `Add to PATH`
- Download [this file](https://github.com/Parham1258/VPS-Control-Panel/blob/main/Install.bat) and run it

The setup should guide you
# Steps
Use the command below to clone the repo
```sh
git clone https://github.com/Parham1258/VPS-Control-Panel
```
> [!NOTE]
> You need git to run this command\
> If you're on Linux: `sudo apt install git`\
> You should also install Python 3.12\
> Linux:
```sh
sudo apt update && sudo apt upgrade -y
sudo apt install software-properties-common -y
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.12 -y
sudo apt install curl
sudo curl -sS https://bootstrap.pypa.io/get-pip.py -o get-pip.py
sudo python3.12 get-pip.py
rm get-pip.py -f
```
> Windows: Install the latest Python version at https://www.python.org/ and make sure to use "Add to PATH"

Next, you should run the following
```sh
cd VPS-Control-Panel
pip install -r requirements.txt
```
To install packages
> [!NOTE]
> If you got the error `ERROR: Cannot uninstall 'blinker'. It is a distutils installed project and thus we cannot accurately determine which files belong to it which would lead to only a partial uninstall.` do `sudo apt remove python3-blinker` and then run the command again

> [!IMPORTANT]
> Make sure to configure the VPS Control Panel in `Config.py` and the VM Paths in `VM Paths.json` before using it [Learn more](https://github.com/Parham1258/VPS-Control-Panel/wiki/Config)

If you're on Linux, you should also make the start script executable
```sh
chmod +x start.sh
```
Now run the start script\
On Linux:
```sh
./start.sh
```
On Windows:
```sh
start.bat
```

> [!NOTE]
> If you're on Linux you can use the systemd config below to run it
```
[Unit]
Description=VPS Control Panel service
After=multi-user.target
[Service]
Type=simple
WorkingDirectory=/path/to/vps control panel/
ExecStart=/path/to/vps control panel/start.sh
[Install]
WantedBy=multi-user.target
```
> Make sure to replace `/path/to/vps control panel/` with the VPS Control Panel directory path
> Write that with `sudo nano /etc/systemd/system/vps-control-panel.service` and then do the commands below
```sh
sudo systemctl daemon-reload
sudo systemctl enable vps-control-panel.service
sudo systemctl start vps-control-panel.service
```

And that is all, you can use the panel now.