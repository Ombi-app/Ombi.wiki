> Note: These examples assume you are using **_/ombi_** as your **Base URL**.  
> If your **Base URL** differs, replace all instances of **_/ombi_** with **_/YourBaseURL_**.  
> If you're using a **subdomain** (ombi.example.com), replace all instances of **_/ombi_** with **_/_**, and remove the first _location_ block.
<br>

Server type:<br>
* [Nginx](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples#nginx)<br>
* [Apache](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples#apache)<br>
* [IIS](https://github.com/tidusjar/Ombi/wiki/Reverse-Proxy-Examples#iis)<br>

## **Nginx:**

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

***

## **Apache:**

        <Location /ombi>
        Allow from 0.0.0.0 
        ProxyPass "http://127.0.0.1:5000/ombi" connectiontimeout=5 timeout=30 keepalive=on 
        ProxyPassReverse "http://127.0.0.1:5000/ombi" 
        </Location>

***

## **IIS:** 
- _(Below rules DO WORK with OMBI v3 - Edited 22 APR 18 by @seanvree)_

- _NOTE1:  Below rules assume you have a "virtual directoy" named "OMBI" under your default website in IIS.  That VD should target a physical directory that resides at c:\inetpub\wwwroot\ombi .  Within this directory you would place the below rules in a web.config file. There should be no other files in this directory. (This is/should NOT be your OMBI install directory)_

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

***

**Caddy:**

```   
proxy /ombi 127.0.0.1:5000 {
  transparent
  }
```