# Compatibility
To install VPS Control Panel you need to have VMware Workstation installed\
Bellow you can see a list of the supported VMware Workstation versions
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

# Steps
Use the command below to clone the repo
```sh
git clone https://github.com/Parham1258/VPS-Control-Panel
```
> [!NOTE]
> You need git to run this command
> If you're on Linux: `sudo apt install git`
> You should also install python 3.12\
> Linux: ```sh
apt update && apt upgrade -y
apt install software-properties-common -y
add-apt-repository ppa:deadsnakes/ppa
apt update
apt install python3.12 -y
curl -sS https://bootstrap.pypa.io/get-pip.py
```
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
> The command might be either `python` or `python3` depending of your os\
> If you're on linux, you can also use systemd to run it

And that is all, you can use the panel now.

> [!NOTE]
> To add/remove servers from the VPS Control Panel, edit the `VM Paths.json` and it will be automatically reloaded