Tested and working.

First, update and upgrade pkg then install dependencies

```
pkg update && pkg upgrade
pkg install mono ca_root_nss unzip sqlite3
```

Download the latest release of Ombi, then extract to /usr/local/bin

```
fetch -o /tmp https://github.com/tidusjar/Ombi/releases/download/v2.2.1/Ombi.zip
mkdir -p /usr/local/bin/ombi
unzip -d /tmp /tmp/Ombi.zip
mv /tmp/Release/* /usr/local/bin/ombi/
rm -r /tmp/Release/ /tmp/Ombi.zip
```

Create a service account for Ombi, then give it permissions on the Ombi folder

```
pw useradd ombi -d /nonexistent -s /usr/bin/nologin -c "ombi service account"
chown -R ombi:ombi /usr/local/bin/ombi
```

Create a new rc.d file for the service

```
touch /etc/rc.d/ombi
chmod +x /etc/rc.d/ombi
```

Edit the file and insert the contents below

```
#!/bin/sh
#
# $FreeBSD$
#
# PROVIDE: ombi
# REQUIRE: LOGIN
# KEYWORD: shutdown
#
# Add the following lines to /etc/rc.conf.local or /etc/rc.conf
# to enable this service:
#
# ombi_enable (bool):        Set to NO by default.
#                       Set it to YES to enable it.
# ombi_user:         The user account ombi daemon runs as what
#                       you want it to be. It uses 'ombi' user by
#                       default. Do not sets it as empty or it will run
#                       as root.
# ombi_group:        The group account ombi daemon runs as what
#                       you want it to be. It uses 'ombi' group by
#                       default. Do not sets it as empty or it will run
#                       as wheel.
# ombi_data_dir:	Directory where ombi configuration
#			data is stored.
#			Default: /usr/local/bin/ombi

. /etc/rc.subr

name=ombi
rcvar=ombi_enable
load_rc_config ${name}

: ${ombi_enable:=NO}
: ${ombi_user:=ombi}
: ${ombi_group:=ombi}
: ${ombi_data_dir:="/usr/local/bin/ombi"}

pidfile="${ombi_data_dir}/ombi.pid"
procname="/usr/local/bin/mono"
command="/usr/sbin/daemon"
command_args="-f ${procname} /usr/local/bin/ombi/Ombi.exe"

start_precmd=ombi_precmd
ombi_precmd() {
    if [ ! -d ${ombi_data_dir} ]; 
    then install -d -o ${ombi_user} -g ${ombi_group} ${ombi_data_dir}
    fi
    export XDG_CONFIG_HOME=${ombi_data_dir}
}

run_rc_command "$1"
```

Enable the service, then start

```
sysrc ombi_enable=YES
service ombi start
```