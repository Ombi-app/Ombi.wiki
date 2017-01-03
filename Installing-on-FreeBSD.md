This script should do the trick. Entirely untested and theoretical.

```
#!/bin/sh
# Installs PlexRequests.Net to /opt/PlexRequests and adds rc.d script to starup
# Should be run with root privileges

set -e 

# Fetch dependencies
pkg update && pkg upgrade
pkg install wget mono

# Install 
mkdir /opt/PlexRequests; cd $!
wget https://github.com/tidusjar/PlexRequests.Net/releases/download/v1.9.7/PlexRequests.zip
unzip PlexRequests.zip
mv Release/* .
rm -r Release

# Add rc.d script 
cat > /usr/local/etc/rc.d/plexrequests << EOF
#!/bin/sh

# PROVIDE: plexrequests

. /etc/rc.subr

name=plexrequests
rcvar=plexrequests_enable

command="mono /opt/PlexRequests/PlexRequests.exe"

load_rc_config $name
run_rc_command "$1"
EOF

# Enable plexrequests.net service
echo "plexrequests_enable=\"YES\"" >> /etc/rc.conf

service plexrequests start
service plexrequests status
```