> Note: These examples assume you are using **_/ombi_** as your **Base URL**.  
> If your **Base URL** differs, replace all instances of **_/ombi_** with **_/YourBaseURL_**.  
> If you're using a **subdomain** (ombi.example.com), replace all instances of **_/ombi_** with **_/_**, and remove the first _location_ block.
<br>

Server type:<br>
* [Nginx](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples#nginx)
  * [Nginx with subdomain](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples#nginx-with-subdomain)
* [Apache](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples#apache)
* [IIS](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples#iis)
  * [IIS with subdirectory](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples#iis-with-subdirectory)
  * [IIS with subdomain](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples#iis-with-subdomain)
* [Caddy](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples#caddy)

## **Nginx:**
To use nginx as a reverse proxy requires no extra modules, but it does require configuring.<br>
In the configuration for your nginx site (nginx.conf for the default site), you'll need to add a 'block' for catching ombi as a subpath. If you wish to use a subdomain, there is an [example further down](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples#nginx-with-subdomain).<br>
It goes directly below the default location, which usually looks like this:<br>

    location / {
        root   html;
        index  index.html index.htm;
    }

The block to add looks like this (some changes can be made depending on your setup, but generally this works).<br>
Note that if the machine hosting your application is not the same as your web server, then you'll need to replace "127.0.0.1" with the IP of your Ombi host.<br>
Nginx is smart enough to match the "ombi" in your location to the "ombi" in your BaseURL.<br>

    location /ombi/ {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Host $server_name;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Ssl on;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout  90;
        proxy_redirect http://127.0.0.1:5000 https://$host;
    }

### nginx with Subdomain
If you wish to use ombi.example.com rather than example.com/ombi, then you need to create a site per service.<br>
You will also need to ensure that ombi is not configured to use a BaseURL. <br>
Each site has a separate config file in the sites-available directory. By default, this is `/etc/nginx/sites-available`.<br>
We're going to use the site name as the file name, so in this case we need to put the following into <br>`/etc/nginx/sites-available/ombi.example.com.conf`<br>
Note that this example does not enable SSL or generate a certificate, but that can be done afterwards using a tool like Certbot. Certbot will add the `listen 443`, generate, and apply the certificates using LetsEncrypt.<br>
Of course, replace 127.0.0.1:5000 with whatever IP and port combination you are using for Ombi.<br>
Ensure your Application Url (in Ombi) matches the `server_name` field.

````conf
server {
  listen 80;
  listen [::]:80;

  server_name ombi.example.com;

  location / {
      proxy_pass http://127.0.0.1:5000/;
  }
}
````
Disable support for Websockets. Disable these items by commenting them out:
````conf
    # Allow websockets on all servers
    #proxy_http_version 1.1;
    #proxy_set_header Upgrade $http_upgrade;
    #proxy_set_header Connection "upgrade";
````

Once the config file has been created (_and saved_), we need to enable the site. This is done by symlinking the config file into the sites-enabled directory. The below commands will achieve this (obviously, replace the `ombi.example.com` sections with whatever names you used for your setup.<br>
__Linux:__<br>
`ln -s /etc/nginx/sites-available/ombi.example.com.conf /etc/nginx/sites-enabled/ombi.example.com.conf`<br>
__Windows:__<br>
`mklink C:\nginx\conf\sites-enabled\ombi.example.com.conf C:\nginx\conf\sites-available\ombi.example.com.conf`<br>
We then restart nginx to load the new config file, at which point your system will be listening on http://ombi.example.com for traffic (after you set up certbot, it will change to https://ombi.example.com).<br>
__Linux:__<br>
`service nginx restart`<br>
__Windows:__<br>
`nginx -s reload`<br>

***

## **Apache:**
To run Apache with a reverse proxy setup, you'll need to activate certain modules.
#### Ubuntu 18.04
(assume all commands require sudo):<br>
````bash
apt-get install -y libapache2-mod-proxy-html libxml2-dev
a2enmod proxy
a2enmod proxy_http
a2enmod proxy_ajp
a2enmod rewrite
a2enmod deflate
a2enmod headers
a2enmod proxy_balancer
a2enmod proxy_connect
a2enmod proxy_html
````
In your Virtualhost configuration file you'll need to add a few things.<br>
_**Note:** VirtualHost configurations are usually under /etc/apache2/sites-enabled/_<br>

Just below the `DocumentRoot` entry:<br>
`ProxyPreserveHost On`<br>

You can then add the configuration for each item you wish to proxy.<br>
There are two methods for doing this.<br>
One is with a 'Location' section, the other is simply a direct mapping (the dirty way).<br>
The mapping goes just before the `</VirtualHost>` closing tag, regardless of the method.<br>
If you want to run ombi.example.com instead of site.example.com/ombi, then replace `/ombi` with `/` and drop the `/ombi` from the end of the internal addresses, as well as removing the BaseURL from Ombi itself.

##### Location:
    <Location /ombi>
    Allow from 0.0.0.0 
    ProxyPass "http://ip.of.ombi.host:5000/ombi" connectiontimeout=5 timeout=30 keepalive=on 
    ProxyPassReverse "http://ip.of.ombi.host:5000/ombi" 
    </Location>
##### Direct Mapping
    ProxyPass /ombi http://ip.of.ombi.host:5000/ombi
    ProxyPassReverse /ombi http://ip.of.ombi.host:5000/ombi

Once all your changes are done, you'll need to run `service apache2 restart` to make the changes go live.

***

## **IIS:** 
- _(Below rules DO WORK with OMBI v3 - Edited 22 APR 18 by @seanvree)_
### **IIS With Subfolder:**
- _NOTE1:  Below rules assume you have a "virtual directory" named "OMBI" under your default website in IIS.  That VD should target a physical directory that resides at c:\inetpub\wwwroot\ombi .  Within this directory you would place the below rules in a web.config file. There should be no other files in this directory. (This is/should NOT be your OMBI install directory)_

- _NOTE2:  Change "yourdomain.com"_

```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <system.webServer>

        <defaultDocument>
            <files>
            </files>
        </defaultDocument>

        <rewrite>
            <rules>
                <clear />
                <rule name="ReverseProxyInboundOMBI" stopProcessing="true">
                    <match url="(.*)" />
                    <action type="Rewrite" url="http://localhost:5000/ombi/{R:1}" />
                    <serverVariables>
                        <set name="host" value="$host" />
                        <set name="HTTP_X_FORWARDED_HOST" value="$server_name" />
                        <set name="HTTP_X_REAL_IP" value="$remote_addr" />
                        <set name="HTTP_X_FORWARDED_FOR" value="$proxy_add_x_forwarded_for" />
                        <set name="HTTP_X_FORWARDED_PROTO" value="$scheme" />
                        <set name="HTTP_X_FORWARDED_SSL" value="on" />
                    </serverVariables>
                    <conditions trackAllCaptures="true">
                    </conditions>
                </rule>
            </rules>

            <outboundRules>
                <clear />

                <rule name="Restore Encoding" preCondition="Restore HTTP_ACCEPT_ENCODING}" enabled="true">
                    <match serverVariable="HTTP_ACCEPT_ENCODING" pattern="^(.+)" />
                    <conditions logicalGrouping="MatchAll" trackAllCaptures="true" />
                    <action type="Rewrite" value="{HTTP_X_ORIGINAL_ACCEPT_ENCODING}" />
                </rule>

                <rule name="ReverseProxyOutboundOMBI" preCondition="ResponseIsHtml1" enabled="true" stopProcessing="false">
                    <match filterByTags="A, Area, Base, Form, Frame, Head, IFrame, Img, Input, Link, Script" pattern="^http(s)?://localhost:5000/ombi/(.*)" />
                    <conditions logicalGrouping="MatchAll" trackAllCaptures="true">
                        <add input="{HTTP_REFERER}" pattern="/ombi" />
                    </conditions>
                    <action type="Rewrite" value="http{R:1}://YOURDOMAIN.com/ombi/{R:2}" />
                </rule>

		<preConditions>
			<preCondition name="ResponseIsHtml1">
				<add input="{RESPONSE_CONTENT_TYPE}" pattern="^text/html" />
			</preCondition>
			<preCondition name="Restore HTTP_ACCEPT_ENCODING}">
                        	<add input="{RESPONSE_CONTENT_TYPE}" pattern=".+" />
			</preCondition>
		</preConditions>

            </outboundRules>
        </rewrite>
        <security>
            <authentication>
            </authentication>
        </security>
        <urlCompression doStaticCompression="true" doDynamicCompression="false" />
    </system.webServer>
</configuration>
```
### **IIS With Subdomain**
- _NOTE1:  Below rules assume you have a dedicated site to run Ombi under in IIS. The address for this needs to match your application URL in Ombi. That should target a physical directory that resides at c:\inetpub\ombi.  Within this directory you would place the below rules in a web.config file. There should be no other files in this directory. (This is/should NOT be your OMBI install directory)_

- _NOTE2:  Change "yourdomain.com"_
- _NOTE 3: Change "ombi_ip:port" to whatever your local address for Ombi is._
- _NOTE 4: Be sure you set your application URL in Ombi to whatever your site in IIS is listening to._
```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
	<system.webServer>
		<rewrite>
			<rules>
	<rule name="HTTP to HTTPS redirect" stopProcessing="true">
		<match url="(.*)" />
			<conditions>
				<add input="{HTTPS}" pattern="off" ignoreCase="true" />
			</conditions>
		<action type="Redirect" redirectType="Found" url="https://{HTTP_HOST}/{R:1}" />
	</rule>
                <rule name="AddTrailingSlashRule1" stopProcessing="true" enabled="false">
                    <match url="(.*[^/])$" />
                    <conditions>
                        <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
                        <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
                    </conditions>
                    <action type="Redirect" url="{R:1}/" />
                </rule>
				<rule name="RP_Ombi" stopProcessing="true">
					<match url="(.*)" />
					<action type="Rewrite" url="http://ombi_IP:port/{R:1}" />
					<serverVariables>
					</serverVariables>
				</rule>
			</rules>
	<outboundRules>
		<clear />
		<preConditions>
			<preCondition name="Restore HTTP_ACCEPT_ENCODING}">
				<add input="{RESPONSE_CONTENT_TYPE}" pattern=".+" />
			</preCondition>
		</preConditions>
	</outboundRules>
</rewrite>
</system.webServer>
</configuration> 
```
***

## **Caddy:**
Caddy is a lightweight web server ideal for reverse proxy deployments.<br>
You can find Caddy [here](https://caddyserver.com/), and their getting started guide [here](https://caddyserver.com/tutorial).<br>
If you'd like a docker image with Let's Encrypt and Caddy already configured to play nicely, then one recommended by the community is [abiosoft/caddy](https://hub.docker.com/r/abiosoft/caddy/).<br>
_**Note:** the abiosoft image does not include any of the DNS plugins needed for wildcard certificates or DNS verification instead of port 80 verification. If your connection blocks port 80, this image will not work for you out of the box._

```   
proxy /ombi 127.0.0.1:5000 {
  transparent
  }
```