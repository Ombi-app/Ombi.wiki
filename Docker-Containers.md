# Intro
If you're running Ombi in a Docker container, then chances are you're running other services in one as well.<br>
There are things to consider when doing this - primarily, how are your containers going to communicate with each other/other machines?<br>

* [**Installation**](https://github.com/tidusjar/Ombi/wiki/Docker-Containers#installation)
    * [Direct Install](https://github.com/tidusjar/Ombi/wiki/Docker-Containers#direct-command)
    * [Docker Compose](https://github.com/tidusjar/Ombi/wiki/Docker-Containers#docker-compose)
* [**Things to Consider**](https://github.com/tidusjar/Ombi/wiki/Docker-Containers#considerations)
    * [Host vs Bridge Networking](https://github.com/tidusjar/Ombi/wiki/Docker-Containers#host-vs-bridge-networking)
    * [Talking to other services/containers](https://github.com/tidusjar/Ombi/wiki/Docker-Containers#talking-to-other-services)
    * [Finding a container IP](https://github.com/tidusjar/Ombi/wiki/Docker-Containers#finding-container-ip-address)

# Installation
## Direct Command
If you just want Ombi to run, it's entirely possible to do this without having to do much actual configuration.<br>
You'll (ideally) need a location mounted for Ombi to put config files (`/opt/ombi/config/` tends to be a good option on linux based systems).<br>
To create the folder and run Ombi on port 3579 (the default for v4), run the following from the terminal/shell:<br>
```
mkdir -p /opt/ombi/config/

docker run -d --name=ombi -p 3579:3579 --restart=unless-stopped -v /opt/ombi/config:/config linuxserver/ombi:v4-preview
```
This will create the folder and a container named "ombi" that you can then manage like any other docker container.<br>
If you wish to use mysql as a database for ombi, then you'll need to create a "database.json" file in the config folder created before.<br>
Details for the file can be found [here](https://github.com/tidusjar/Ombi/wiki/Using-a-different-database).

## Docker Compose
_Coming soon_



# Considerations

## Host vs Bridge Networking
### Host
Host networking gives the *__container__* direct access to the network adapter of the *__host__* machine (the one running Docker).<br>
This means that the container runs like any other network application, with complete freedom to discover other devices/services on your network. It is appropriate for some systems (like Home Assistant), but one of the benefits of Docker is the 'isolation' of services (so nothing depends on anything else).<br>

### Bridge
Bridge networking makes the Docker Host behave like a VM Host *and* a router, with a whole separate virtual network behind its own LAN IP.<br>
Each *__container__* then gets an IP in a whole different IP range than your LAN itself. Usually, Docker uses 172.17.0.x for these. If the Ombi container was given 172.17.0.3, then it would listen on 172.17.0.3:3579 (for example).<br>
This means that you map ports from the *__host__* to the *__container__*, much like port forwarding for access from outside your network (as you would for passing ports 80 and 443 to your web server, for instance). The two ports do not have to be the same - you could map 3589 on your *__host__* to point to 3579 on your *__container__*.<br>
To access the service from outside of the Docker *__host__*, you'd browse to the LAN IP of said host and the port you mapped - 3589 in the example above. Docker would see the traffic hit the *__host__* on 3589 and pass it through (via Network Address Translation, or 'NAT') to the *__container__* on 172.17.0.3:3579

## Talking to Other Services
If you have an Ombi container, and a Sonarr container (or Radarr/Lidarr/CouchPotato etc), then these services will all need to talk to each other.<br>
If you've configured your containers to use __host__ networking, then all you'll need to do is use the LAN IP of the Docker *__host__* as the IP of the service.<br>
However, if you've used __bridge__, then you can use either the *__container__* IP or the *__container__* name instead (as this stays inside the virtual network that the *__host__* created for all the containers to communicate via).<br>
For example, if you have a Sonarr *__container__* named "sonarr" that has an IP of 172.17.0.17, then you could either enter "sonarr" or "172.17.0.17" as the address for Ombi to reach Sonarr.<br>



## Finding Container IP address
If you want to get the container IP, then you'll need to query docker for it.<br>
Most GUI options for Docker will report it (Portainer is a good one).<br>
If you prefer the CLI/console/bash/shell, then you can inspect the container that way with the below command:
```` bash
docker inspect <container name> | grep "IPAddress"
````
If you don't recall what name you used for the container, then you can find out your container names with:
```` bash
docker container ps
````