Here are some frequently asked questions! 
If you feel like there should be something added please edit this page!

### How can I upgrade to the newest version of Plex Requests.Net?
So you need to download the latest release (You can find this in the Status settings page).
Once you have downloaded the latests `.zip` (Unblock if on Windows) you can then just overwrite your previous install directory. All your settings will stay, since Plex Requests.Net creates a Database when it starts (`PlexRequests.sqlite`), so you will not be overwriting the database (which contains all of your settings).


### I'm getting a 500 Internal Server error on launching Plex Requests.Net
This is because you never unblocked the `.zip` file!

You will need to Right Click the `.zip` > Properties > Unblock.
You can now extract the `.zip` and run PlexRequests.Net !

### I am having issues allowing Plex Requests.Net through my firewall
This is because HttpListener is built on top of http.sys which will listen on the port you specified on behalf of your program.

I haven't found a way to allow only a single program using HttpListener through the Windows Firewall, but you might want to limit your inbound rule to system components only by:

 - Entering typing system in the field "This program" in the tab "Program and services"
 - Selecting protocol type TCP in the tab "Protocols and Ports" together with the port you will be listening on

### How can I run this on FreeBSD

1. Create a new standard 64bit jail
1. SSH into your freenas server
1. jexec <jail_name> tcsh
1. pkg update && pkg upgrade
1. pkg install wget mono
1. echo 'jail_sysvipc_allow="YES"' >> /etc/rc.conf
1. unzip | wget <release.zip>
1. mv <release_dir> /var/db/plex_requests
1. screen mono /var/db/plex_requests/PlexRequests.exe
1. dedatch screen with ctrl + a d

### How can I change the port of Plex Requests.Net without actually launching the application?
You can do this by passing a valid port via the command line/terminal e.g. `PlexRequests.exe 8080`.

This will start the application up on port 8080 but it will not save this port to the settings. So if you then launch the application without passing in the port like the above it will go back to the old settings.