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

Run `apt-get install libunwind8`

Seeing this error?    
> System.TypeInitializationException: The type initializer for 'System.Net.Http.CurlHandler' threw an exception.

Run `apt-get install libcurl4-openssl-dev`

#### Run as systemd service (Ubuntu 15.04+)

* `sudo nano /etc/systemd/system/ombi.service`
* Paste the following:
> Warning: you should create your own user/group to run Ombi. Using root is not ideal
```
[Unit]
Description=Systemd script to run Ombi as a service
After=network-online.target

[Service]
User=root
Group=root
WorkingDirectory=/opt/Ombi/
ExecStart=/opt/Ombi/Ombi
TimeoutStopSec=30
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```
* `CTRL+X`
* `sudo systemctl reload-dameon`
* `sudo systemctl start ombi`
* to ensure service is running: `sudo systemctl status ombi`

### MacOS

* Download the latest `osx.zip`
* Extract to a directory
* Set working directory to where you extracted
* Run Ombi `.\Ombi`  

**Default port is 5000** 