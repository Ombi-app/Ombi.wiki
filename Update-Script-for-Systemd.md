### Systemd (Ubuntu based distros)

**Create the PlexRequests update script**
       
    nano ~/update_pr.sh

**Paste in the following code (right click if using terminal)**
```
#!/bin/dash
if [ "$1" = "" ]
then
  echo "Usage: $0 <version number>"
  exit
fi
wget https://github.com/tidusjar/PlexRequests.Net/releases/download/v$1/PlexRequests.zip
sudo systemctl stop plexrequests.service
sudo unzip -o PlexRequests.zip -d /opt/PlexRequests
sudo systemctl start plexrequests.service
rm -f PlexRequests.zip
```

Press <kbd>Ctrl</kbd>+<kbd>X</kbd> then <kbd>y</kbd> to save (assuming you're using nano).

Make it executable

```
chmod +x ~\update_pr.sh 
```

When an update is provided for PlexRequests simply run
`./update_pr.sh 1.9.2`
where 1.9.2 is the new version number.


***

**Alternatively, you can automatically get lastest version using the follow code:**

```
#!/bin/dash
curl -sL http://git.io/viA9C | grep -Po '(?<="browser_download_url": ")(.+\.zip)' | xargs wget --quiet -O PlexRequests.zip
sudo systemctl stop plexrequests.service
sudo unzip -o PlexRequests.zip -d /opt/PlexRequests
sudo systemctl start plexrequests.service
rm -f PlexRequests.zip
```