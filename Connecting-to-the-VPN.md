Using the virtual private network (VPN) is necessary to access
many BU resources off-campus, including
[SCC OnDemand](https://github.com/hasselmonians/knowledge-base/wiki/SCC-OnDemand)
and
CAS fileservers.

## Installing the VPN

The best way to acquire the required Cisco software is to visit

```
https://vpn.bu.edu/2fa
```

You will need to login using your BU/Kerberos credentials
and use 2-factor authentication via Duo.

Once logged in, you will be able to download the Cisco AnyConnect installer.

### Windows

Download and run the executable (.exe) to install Cisco AnyConnect.
You should then be able to access the VPN by running that program
from the start menu.

### Mac

Download the .dmg file and drag it onto Applications to install.
You should then be able to access the VPN by running that program
from the Applications launcher.

### GNU/Linux

Download the shell script (.sh).
Run the following commands from the terminal.
They may vary based on your distribution and the name of the downloaded shell script.

```bash
# navigate to the directory containing the shell script
cd ~/Downloads
# make the shell script executable
sudo chmod a+x anyconnect-linux64-4.7.01076-core-vpn-webdeploy-k9.sh
# install the shell script
sudo ./anyconnect-linux64-4.7.01076-core-vpn-webdeploy-k9.sh
```

The Cisco AnyConnect client will install and should be available from your launcher.
