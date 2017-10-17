# Debian/Ubuntu

To configure Ombi to run on debian/ubuntu and set it to start up with the system, do the following (via terminal):

#### Create a location to drop the files (up to you, we'll use /opt/Ombi as an example)

```sudo mkdir /opt/Ombi```

#### Download the release zip

```
sudo wget {release zip file url}
sudo unzip Ombi.zip -d /opt/Ombi
```

>Note you need unzip for the above command `sudo apt-get install zip unzip`

#### Install Mono (must be on v4.x or above for compatibility)

```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list
```

##### For Debian 8 or above you must add an additional repository

```
echo "deb http://download.mono-project.com/repo/debian wheezy-libjpeg62-compat main" | sudo tee -a /etc/apt/sources.list.d/mono-xamarin.list
```

##### Update your sources and install Mono

```
sudo apt-get update
sudo apt-get install mono-devel
```



#### Check your Mono version

```sudo mono --version```

if you don't see v4.x or above, uninstall it, and check here for instructions:
http://www.mono-project.com/docs/getting-started/install/linux/

#### Verify Mono properly runs Ombi

```sudo /usr/bin/mono /opt/Ombi/Release/Ombi.exe```

#### The following instructions will be slightly different depending on the version/flavor of linux that you are currently running. The first group is for upstart, the second group is for systemd.

***

#### Upstart Instructions (Ubuntu 14.10 and earlier)

##### Create an upstart script to auto-start Ombi with your system (using port 80 in this example)

```sudo nano /etc/init/ombi.conf```

##### Paste in the following:

```
start on runlevel [2345]
stop on runlevel [016]

respawn
expect fork

pre-start script
    # echo ""
end script

script
    exec /usr/bin/mono /opt/Ombi/Release/Ombi.exe
end script
```

#### Systemd instructions (Debian 8 and later/Ubuntu 15.04 and later)

##### Create a systemd script to auto-start Ombi with your system (using port 80 in this example)

```sudo nano /etc/systemd/system/ombi.service```

##### Paste in the following

```
[Unit]
Description=Systemd script to run Ombi as a service
After=network-online.target

[Service]
User=root
Group=root
Type=simple
ExecStart=/usr/bin/mono /opt/Ombi/Release/Ombi.exe
TimeoutStopSec=30
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

##### Next, reload the daemon and enable the service:

```sudo systemctl daemon-reload```

```sudo systemctl enable ombi.service```

***

#### Reboot, then open up your browser to check that it's running!

```
sudo shutdown -r 00
```


# Production Process Manager 

You can also use [https://github.com/Unitech/pm2](PM2) to mange your services, follow instructions to install and use this command inside Ombo folder to start it up

`pm2 start Ombi`

pm2 ls will display running services


