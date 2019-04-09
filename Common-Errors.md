### Error updating from Web UI
In certain builds running an update from the web interface fails. In this instance a manual update is required.<br>
1. Stop Ombi.
2. Download the [latest release of Ombi](https://github.com/tidusjar/Ombi/releases/) for your system from the Releases page.
3. Back up the contents of your Ombi directory. Pay particular attention to:
* Ombi.db
* OmbiExternal.db
* OmbiSettings.db
* Schedules.db
4. Delete the contents of the Ombi directory.
5. Extract the contents of the new version into your Ombi directory.
6. Copy the 4 backed up db files back into your Ombi directory (Schedules is optional if you haven't adjusted them).
7. Start Ombi again.

***

### libunwind8 error
> libunwind.so.8: cannot open shared object file You may need to install libwind8.   

Run `apt install libunwind8`

***

### System.Net.Http.CurlHandler
> System.TypeInitializationException: The type initializer for 'System.Net.Http.CurlHandler' threw an exception.

Run `apt install libcurl4-openssl-dev`


***

### Proxmox LXC Containers
`set LC_ALL=en_US.UTF-8`

or

`sudo locale-gen "en_US.UTF-8"`

or 

`sudo dpkg-reconfigure locales`

 and reboot

[#1783](https://github.com/tidusjar/Ombi/issues/1783)

Taken from https://github.com/tidusjar/Ombi/issues/1783#issuecomment-351498238

***

### N: Skipping acquire of configured file 'main/binary-i386/Packages' as repository 'http://repo.ombi.turd.me/develop jessie InRelease' doesn't support architecture 'i386'

`sudo nano /etc/apt/sources.list.d/ombi.list`

`change: deb http://repo.ombi.turd.me/stable/ jessie main`

`to: deb [arch=amd64] http://repo.ombi.turd.me/stable/ jessie main`

***