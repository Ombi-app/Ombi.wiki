### Systemd (Ubuntu based distros)

**Create the Ombi update script**
       
    nano ~/update_pr.sh

**Paste in the following code (right click if using terminal)**
```
#!/bin/dash
curl -sL http://git.io/viA9C | grep -Po '(?<="browser_download_url": ")(.+\.zip)' | xargs wget --quiet -O Ombi.zip
sudo systemctl stop ombi.service
sudo unzip -o -q Ombi.zip -d /opt/Ombi
sudo systemctl start ombi.service
rm -f Ombi.zip
```

Press <kbd>Ctrl</kbd>+<kbd>X</kbd> then <kbd>y</kbd> to save (assuming you're using nano).

Make it executable

```
chmod +x ~/update_pr.sh 
```

When an update is provided for Ombi simply run

```
./update_pr.sh
```