Under Settings -> Movies / TV / Music, you'll find the configuration sections for each of the following:<br>
* Sonarr
* Radarr
* Lidarr

Each one does a different thing, but they're all based on the same codebase - so their configurations are similar.<br>
Fill in each field with connection info for *__your__* instance of each service (if you have it running).<br>
If you don't use a particular service, don't tick the 'enable' field. Simple.<br>

As an example address, assume we use a service behind a reverse proxy, with each service being accessible at the following addresses:<br>
Sonarr: `https://app.example.com/sonarr`<br>
Lidarr: `https://app.example.com/lidarr`<br>
Radarr: `https://app.example.com/radarr`<br>

## Enabled (tickbox)
This tells Ombi whether to use this service or not. Don't run the service? Don't enable it.<br>

## V3 (tickbox)
This is a Sonarr thing.<br>
Currently Sonarr is in the process of migrating from V2 to V3, and is actively maintaining both versions. If you're running V3, tick this, otherwise leave it blank.<br>

## Hostname
This is the address you use to connect to the service. If it's running on the same machine as Ombi, localhost usually works.<br>
If, however, you use the service behind a [reverse proxy](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples), then the 'hostname' field is the bit from __before__ the 'baseurl' - in the examples above, this would be `app.example.com`.

## Port

## API key

## SSL (tickbox)