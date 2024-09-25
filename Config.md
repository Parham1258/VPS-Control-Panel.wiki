# Config file
The default config should look like this\
> [!NOTE]
> You must restart the VPS Control Panel for new config to apply
```py
# Config file for VPS Control Panel
Company="Company" # Company name, will show before the VPS Control Panel text (Currently only shows for english language)

Host="0.0.0.0" # Host (127.0.0.1 for local access only, 0.0.0.0 for remote access)
Port=50009 # Access port
Threads=6 # Number of requests at the same time (if more than the number here they will be placed on queue)

noVNC_Host="hosting.parham200.ir" # Host url for noVNC

# For NAT Loopback:
Lan_IP="192.168.0.213"
Lan_Subnet="192.168."

Multiple_API_Actions=False # Whether you want to allow multiple API actions for a server at once or not

# Cooldown System:
Cooldown_Toggle=True
Cooldown=1 # How many seconds before another API action is allowed
Cooldown_If_In_Cooldown=2 # How many seconds are added to the current Cooldown because you're already on cooldown

If_No_Permission_404=True # If you don't have permission to view a server, return 404 (Not Found) instead of 401 (Unauthorized)

VMRUN_PATH = r'"C:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe"'

Language=None # ISO language code (example: en for English) defaults to en if invalid, None for auto select from user browser headers

# Developer Options:
Debug=False
```
> [!NOTE]  
> You can disable the NAT Loopback feature by setting it to an empty string ""

> [!IMPORTANT]
> If you're using Linux, you should change `VMRUN_PATH` to `/usr/bin/vmrun`
# VM Paths file
This file is where you add VMs to the VPS Control Panel\
This file will also be automatically reloaded once you edit it
```json
{
    "ID of the server": ["path\\to\\your\\vm\\vmx", "The key that will be used for accessing the server", "Name of the server", "noVNC Port (Remove this if you don't want it)", "noVNC Password (Remove this if you don't want it)"]
}
```
> [!WARNING]
> Don't put the noVNC credentials for your servers unless you have noVNC in `/static/noVNC`; otherwise, it will fail.
> [Here](https://github.com/Parham1258/VPS-Control-Panel/wiki/noVNC) you can see how to setup noVNC