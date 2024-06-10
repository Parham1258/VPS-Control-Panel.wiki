# Server Installation
# Compatibility
To install VPS Control Panel you need to have VMware Workstation installed  
Bellow you can see a list of the supported VMware Workstation versions
| Vmware Workstation version       | Supported          | Description                                                   |
|----------------------------------|:------------------:|---------------------------------------------------------------|
| VMware Workstation 17            | ✅                 | Latest version, This panel is also created with this version  |
| VMware Workstation 16 and bellow | ⚠️ | **You shouldn't use old versions as they may have issues and vulnerabilities** *but if you still have to*, should work as long as there is a `vmrun` |
| VMware Workstation 5 and bellow  | ❌ | There is no vmrun on these versions                                           |

Compatible Operating Systems
| OS         | Supported | Description                             |
|------------|:---------:|-----------------------------------------|
| Windows 🪟  | ✅        | This panel is also created with Windows |
| Linux 🐧   | ✅        | Extra steps required                    |

# Steps
Use the command below to clone the repo
```sh
git clone https://github.com/Parham1258/VPS-Control-Panel
```
> [!NOTE]
> You should install python 3.12
> Linux: `sudo apt-get install python3.12` and `sudo apt install python3-pip` (May vary depending on distro)  
> Windows: Install the latest python version at https://www.python.org/ and make sure to use "Add to PATH"

Next you should run the following
```sh
cd VPS-Control-Panel
pip install -r requirements.txt
```

To install packages
> [!IMPORTANT]
> Make sure to configure the VPS Control Panel in `Config.py` and the VM Paths in `VM Paths.json` before using it.
> [!WARNING]
> Don't put the noVNC credentials for your servers unless you have noVNC in `/static/noVNC`; otherwise, it will fail.

Now run the main.py with python
```sh
python main.py
```

> [!NOTE]
> The command might be either `python` or `python3` depending of your os
> If you're on linux, you can also use systemd to run it

And that is all, you can use the panel now.

> [!NOTE]
> To add/remove servers from the VPS Control Panel, edit the `VM Paths.json` and it will be automatically reloaded