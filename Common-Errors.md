### Error updating from Web UI
In certain builds running an update from the web interface fails. In this instance a manual update is required.<br>
1. Stop Ombi.
2. Download the [latest release of Ombi](https://github.com/tidusjar/Ombi/releases/) for your system from the Releases page.
3. Back up the contents of your Ombi directory. Pay particular attention to:
* Ombi.db
* OmbiExternal.db
* OmbiSettings.db
4. Delete the contents of the Ombi directory.
5. Extract the contents of the new version into your Ombi directory.
6. Copy the 3 backed up db files back into your Ombi directory.
7. Start Ombi again.

***
### When searching for a TV Show, it appears and then disappears straight away! Or doesn't appear at all!

This is due to our TV Provider [TVMaze](https://www.tvmaze.com/) not having the metadata we need to process that TV Show. We require TV Maze to supply us with a TVDBId for that show.
You can easily check this by calling the TV Maze API: http://api.tvmaze.com/search/shows?q=Dexter

You can see under the `externals` object there should be a `theTvDb` property. If that is `null` then Ombi cannot process that show.

You can request the `theTvDb` id to be added [here](https://www.tvmaze.com/threads/2677/edit-requests)

***
If you search for a TV show and get this error:

![sorry](https://i.imgur.com/v4NbRjL.jpg)

_This most commonly is caused by incorrect spelling._ 😃

This could also be caused by there not being enough metadata available such as `thetvdbid` and/or episiode information.

These are two checks that Ombi looks for to verify that a show exists and is available to be requested.

Most of the time, you can freely edit the listings on [TVMAZE](https://www.tvmaze.com/) and the [theTVDB](https://www.thetvdb.com/) to have the information needed to make an item available.

If you have edited the TVMAZE and/or theTVDB listings for a show, there is a time delay before the api's have the new information.  Give it a few hours before searching again.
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
### Mobile Notifications Not Working (PiHole/Adguard Users Mostly)

When testing mobile notifications you get an error similar to 

`There was an error when sending the Mobile message. Please check your settings`.

Ombi uses OneSignal to send notifications but OneSignal's domain is part of some of the PiHole/Adguard blocklists. 

Check your PiHole/Adguard immediately after hitting the "Test Notification" button and if you see "onesignal.com" being blocked, whitelist it and try again.