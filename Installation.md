### Windows

* Download the latest `windows.zip`
* Right click > Properties > Unblock
* Extract the zip
* Run Ombi.exe


### Linux systems

* Download the latest `linux.zip`
* Extract to a directory e.g. `/opt/Ombi`
* Set working directory as `/opt/Ombi`
* Make the Ombi file an executable: `chmod +x Ombi`
* Run Ombi `./Ombi`  

Note: If you get the following:
> libunwind.so.8: cannot open shared object file You may need to install libwind8.   

Run `apt install libunwind8`

Seeing this error?    
> System.TypeInitializationException: The type initializer for 'System.Net.Http.CurlHandler' threw an exception.

Run `apt install libcurl4-openssl-dev`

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
* `sudo systemctl dameon-reload`
* `sudo systemctl start ombi`
* to ensure service is running: `sudo systemctl status ombi`

### MacOS

* Download the latest `osx.zip`
* Extract to a directory
* Set working directory to where you extracted
* Run Ombi `.\Ombi`  

**Default port is 5000** 