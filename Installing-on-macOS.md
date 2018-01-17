# macOS

To configure Ombi to run on a Mac and set it to start up with the system, do the following (via terminal):

### v3

#### Create a location to drop the files (up to you, we'll use /opt/Ombi as an example)

```
sudo install -o $(id -u) -g $(id -g) -d /opt/Ombi
```

#### Download the release tar.gz

```
wget {release tar.gz file url}
tar xzf osx.tar.gz -C /opt/Ombi
```

#### Run Ombi

```
cd /opt/Ombi
./Ombi
```

### v2

#### Create a location to drop the files (up to you, we'll use /opt/Ombi as an example)

```
sudo mkdir /opt/Ombi
```

#### Download the release zip

```
sudo wget {release zip file url}
sudo unzip Ombi.zip -d /opt/Ombi
```

#### Install Mono (must be on v4.x or above for compatibility)

Download and install the Mono OSX (MRE) package from the [mono-project](http://www.mono-project.com/download/#download-mac) website or install through Homebrew if you are using. 

#### Check your Mono version

```
sudo mono --version
```

If you don't see v4.x or above, uninstall it, and check here for instructions:
http://www.mono-project.com/docs/getting-started/install/mac/

#### Verify Mono properly runs PlexRequests

```
sudo /usr/bin/mono /opt/Ombi/Release/Ombi.exe
```

#### The following instructions will cover installation as a local user (which will start when the user logs in) and an admin user (which will start when the computer starts up)

***

### Autostart on macOS

#### As a local user

1. Create a file called `net.tidusjar.ombi.plist` in your `~/Library/LaunchAgents` directory with the following content:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>KeepAlive</key>
	<dict>
		<key>SuccessfulExit</key>
		<false/>
	</dict>
	<key>Label</key>
	<string>Ombi</string>
	<key>ProgramArguments</key>
	<array>
		<string>/usr/local/bin/mono</string>
		<string>Ombi.exe</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>WorkingDirectory</key>
	<string>/opt/Ombi/Release</string>
</dict>
</plist>
```

2. Open up Terminal and run `which mono` to get the absolute path of the mono executable. Make sure line 14 matches in the plist file
3. Change line 20 to the absolute path of your Ombi folder
4. Make sure your Ombi folder matches your user permissions (otherwise the launchd service might fail to start):

	`sudo chown -R $(whoami) /opt/Ombi`

5. In the Terminal:
	
	To enable the daemon: `launchctl load ~/Library/LaunchAgents/net.tidusjar.ombi.plist`
	
	To disable the daemon: `launchctl unload ~/Library/LaunchAgents/net.tidusjar.ombi.plist`

6. Enjoy! This will automatically start Ombi when you login


#### As an admin user

1. Create a file called `net.tidusjar.ombi.plist` in your `/Library/LaunchAgents` directory with the following content:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>KeepAlive</key>
	<dict>
		<key>SuccessfulExit</key>
		<false/>
	</dict>
	<key>Label</key>
	<string>Ombi</string>
	<key>ProgramArguments</key>
	<array>
		<string>/usr/local/bin/mono</string>
		<string>Ombi.exe</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>WorkingDirectory</key>
	<string>/opt/Ombi/Release</string>
</dict>
</plist>
```

2. Open up Terminal and run `which mono` to get the absolute path of the mono executable. Make sure line 14 matches in the plist file
3. Change line 20 to the absolute path of your Ombi folder
4. In Terminal:
	
	To enable the daemon: `sudo launchctl load /Library/LaunchAgents/net.tidusjar.ombi.plist`
	
	To disable the daemon: `sudo launchctl unload /Library/LaunchAgents/net.tidusjar.ombi.plist`

5. Enjoy! This will automatically start Ombi when your machine boots
