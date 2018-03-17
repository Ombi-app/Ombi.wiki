[Prerequisites](https://github.com/tidusjar/Ombi/wiki/Prerequisites)

### Windows

* Download the latest `windows.zip`  @ https://github.com/tidusjar/Ombi/releases/latest for stable and use 
  https://ci.appveyor.com/project/tidusjar/requestplex/branch/DotNetCore/artifacts for any other branches
* Right click > Properties > Unblock
* Extract the zip
* Run Ombi.exe


### Linux systems

* `mkdir /opt/Ombi`
* cd into that directory `cd /opt/Ombi`
* Download the latest `linux.tar.gz` @ https://github.com/tidusjar/Ombi/releases/latest for stable and use 
  https://ci.appveyor.com/project/tidusjar/requestplex/branch/DotNetCore/artifacts for any other branches
* With the newly downloaded linux.tar.gz file in /opt/Ombi run `tar xzf linux.tar.gz`
* In the /opt/Ombi directory make the Ombi file an executable: `chmod +x Ombi`
* Install `libicu-dev` if it isn't already installed: `sudo apt-get install libicu-dev`
* Install `libunwind8` if it isn't already installed: `sudo apt-get install libunwind8`
* Install 'libcurl4-openssl-dev' if it isn't already installed: `sudo apt-get install libcurl4-openssl-dev`
* In the /opt/Ombi directory run Ombi `./Ombi`
* Verify correct Locale settings as this can prevent Ombi from talking to Plex in some LXC container installs:
``` env | grep LANG ``` should return ```LANG=en_US.UTF-8```
``` env | grep LC_ALL``` should return ```LC_ALL=en_US.UTF-8```. You can also try the ```locale``` command. In some systems, setting LC_ALL is all that is necessary. If you need to update your locale, you can do so as follows:
```
$ sudo locale-gen "en_US.UTF-8"
Generating locales...
  en_US.UTF-8... done
Generation complete.

$ sudo dpkg-reconfigure locales
Generating locales...
  en_US.UTF-8... up-to-date
Generation complete.
```
> If you decide to run Ombi as a different user, other than root, in accordance with the below warning;
> you need to chown the Ombi folder to the user you change the systemd service to.
> `sudo chown -R ombi:nogroup /opt/Ombi`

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
* `sudo systemctl daemon-reload`
* `sudo systemctl start ombi`
* to enable Ombi to run on startup: `sudo systemctl enable ombi.service`
* to ensure service is running: `sudo systemctl status ombi`

#### Run as upstart service (Ubuntu Pre-15.04)

* `sudo nano /etc/init.d/ombi`
> Warning: you should create your own user to run Ombi. Using root is not ideal.
> Recommended settings are:
> * User: **ombi**
* Paste the following:

```bash
#!/bin/sh
### BEGIN INIT INFO
# Provides:          ombi
# Required-Start:    $local_fs $remote_fs $network
# Required-Stop:     $local_fs $remote_fs $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Ombi
# Description:       A personal media assitant. A simple way for shared media users to request and download content
### END INIT INFO

. /lib/lsb/init-functions
################################################################################
# Update these variables to reflect your system
################################################################################
DAEMON_PWD="/opt/Ombi"
DAEMON_USER="root"
DAEMON_NAME="ombi"
DAEMON_LOG="/var/log/${DAEMON_NAME}.log"
DAEMON_PATH="${DAEMON_PWD}/Ombi"
DAEMON_OPTS="--host http://*:5000 --storage ${DAEMON_PWD}"
DAEMON_DESC=$(get_lsb_header_val $0 "Short-Description")
DAEMON_PID="/var/run/${DAEMON_NAME}.pid"
DAEMON_NICE=0

[ -r "/etc/default/${DAEMON_NAME}" ] && . "/etc/default/${DAEMON_NAME}"

do_start() {
  local result

  pidofproc -p "${DAEMON_PID}" "${DAEMON_PATH}" > /dev/null
  if [ $? -eq 0 ]; then
    log_warning_msg "${DAEMON_NAME} is already started"
    result=0
  else
    log_daemon_msg "Starting ${DAEMON_NAME}"
    touch "${DAEMON_LOG}"
    chown $DAEMON_USER "${DAEMON_LOG}"
    chmod u+rw "${DAEMON_LOG}"
    if [ -z "${DAEMON_USER}" ]; then
      start-stop-daemon --start --quiet --oknodo --background \
        --nicelevel $DAEMON_NICE \
        --chdir "${DAEMON_PWD}" \
        --pidfile "${DAEMON_PID}" --make-pidfile \
        --startas /bin/bash -- -c "exec ${DAEMON_PATH} ${DAEMON_OPTS} >> ${DAEMON_LOG} 2>&1"
      result=$?
    else
      start-stop-daemon --start --quiet --oknodo --background \
        --nicelevel $DAEMON_NICE \
        --chdir "${DAEMON_PWD}" \
        --pidfile "${DAEMON_PID}" --make-pidfile \
        --chuid "${DAEMON_USER}" \
        --startas /bin/bash -- -c "exec ${DAEMON_PATH} ${DAEMON_OPTS} >> ${DAEMON_LOG} 2>&1"
      result=$?
    fi
    log_end_msg $result
  fi
  return $result
}

do_stop() {
  local result

  pidofproc -p "${DAEMON_PID}" "${DAEMON_PATH}" > /dev/null
  if [ $? -ne 0 ]; then
    log_warning_msg "${DAEMON_NAME} is not started"
    result=0
  else
    log_daemon_msg "Stopping ${DAEMON_NAME}"
    killproc -p "${DAEMON_PID}" "${DAEMON_PATH}"
    result=$?
    log_end_msg $result
    rm "${DAEMON_PID}"
  fi
  return $result
}

do_restart() {
  local result
  do_stop
  result=$?
  if [ $result = 0 ]; then
    do_start
    result=$?
  fi
  return $result
}

do_status() {
  local result
  status_of_proc -p "${DAEMON_PID}" "${DAEMON_PATH}" "${DAEMON_NAME}"
  result=$?
  return $result
}

do_usage() {
  echo $"Usage: $0 {start | stop | restart | status}"
  exit 1
}

case "$1" in
start)   do_start;   exit $? ;;
stop)    do_stop;    exit $? ;;
restart) do_restart; exit $? ;;
status)  do_status;  exit $? ;;
*)       do_usage;   exit  1 ;;
esac
```
* Press <kbd>Ctrl</kbd>+<kbd>X</kbd> then <kbd>y</kbd> to save (assuming you're using nano).
* `sudo chmod +x /etc/init.d/ombi` (this makes the above script executable)
* `sudo update-rc.d ombi defaults` (this tells the system when to start the service based on run-level)
* `sudo service ombi start` (this starts the service)
* to ensure service is running: `sudo service ombi status`

### MacOS

* Download the latest `osx.zip`
* Extract to a directory
* Set working directory to where you extracted
* Run Ombi `./Ombi`

**Default port is 5000**