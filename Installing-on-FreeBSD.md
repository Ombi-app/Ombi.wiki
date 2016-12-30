This script should do the trick. Entirely untested and theoretical.

```
#!/bin/sh
# Installs Ombi to /opt/Ombi and adds rc.d script to starup
# Should be run with root privileges

set -e 

# Fetch dependencies
pkg update && pkg upgrade
pkg install wget mono

# Install 
# Get the latest URL from https://github.com/tidusjar/Ombi/releases/latest here
mkdir /opt/Ombi; cd $!
wget LatestURL/Ombi.zip
unzip Ombi.zip
mv Release/* .
rm -r Release

# Add rc.d script 
cat > /usr/local/etc/rc.d/ombi << EOF
#!/bin/sh

# PROVIDE: Ombi

. /etc/rc.subr

name=ombi
rcvar=ombi_enable

command="mono /opt/Ombi/Ombi.exe"

load_rc_config $name
run_rc_command "$1"
EOF

# Enable Ombi service
echo "ombi_enable=\"YES\"" >> /etc/rc.conf

service ombi start
service ombi status
```