### Windows

* Download the latest `windows.zip`
* Right click > Properties > Unblock
* Extract the zip
* Run Ombi.exe


### Linux systems

* `mkdir /opt/ombi`
* cd into that directory `cd /opt/ombi`
* Download the latest `linux.tar.gz` @ 
  https://ci.appveyor.com/project/tidusjar/requestplex/branch/DotNetCore/artifacts
* With the newly downloaded linux.tar.gz file in /opt/ombi run `tar xzf linux.tar.gz`
* In the /opt/ombi directory make the Ombi file an executable: `chmod +x Ombi`
* In the /opt/ombi directory run Ombi `./Ombi`  

> If you decide to run Ombi as a different user, other than root, in accordance with the below warning; you need     
> to chown the Ombi folder to the user you change the systemd service to.
> `sudo chown -R ombi:nogroup /opt/ombi`

#### Run as systemd service (Ubuntu 15.04+)

* `sudo nano /etc/systemd/system/ombi.service`
> Warning: you should create your own user to run Ombi. Using root is not ideal.  
> Recommended settings are:
> * User: **ombi**
> * Group: **nogroup** (built-in non-privileged group)  
* Paste the following:
```
[Unit]
Description=Ombi - PMS Requests System
After=network-online.target

[Service]
User=root
Group=root
WorkingDirectory=/opt/Ombi/
ExecStart=/opt/Ombi/Ombi
Type=simple
TimeoutStopSec=30
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```
* Press <kbd>Ctrl</kbd>+<kbd>X</kbd> then <kbd>y</kbd> to save (assuming you're using nano).
* `sudo systemctl daemon-reload`
* `sudo systemctl start ombi`
* to ensure service is running: `sudo systemctl status ombi`

### MacOS

* Download the latest `osx.zip`
* Extract to a directory
* Set working directory to where you extracted
* Run Ombi `.\Ombi`  

**Default port is 5000** 