### Systemd (Ubuntu based distros)

**Create the Ombi update script**
       
    nano ~/update_ombi.sh

**Paste in the following code (right click if using terminal)**
```
#!/bin/dash
curl -sL http://git.io/viA9C | grep -Po '(?<="browser_download_url": ")(.+\.zip)' | xargs wget --quiet -O ombi.zip
sudo systemctl stop ombi.service
sudo unzip -o -q ombi.zip -d /opt/ombi
sudo systemctl start ombi.service
rm -f ombi.zip
```

Press <kbd>Ctrl</kbd>+<kbd>X</kbd> then <kbd>y</kbd> to save (assuming you're using nano).

Make it executable

```
chmod +x ~/update_ombi.sh 
```

When an update is provided for Ombi simply run

```
./update_ombi.sh
```