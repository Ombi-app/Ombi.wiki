> Note: These examples assume you are using **_/ombi_** as your **Base URL**.    	
> If your **Base URL** differs, replace all instances of **_/ombi_** with **_/YourBaseURL_**.		

**Nginx:**

     location /ombi {		
         return 301 $scheme://$host/ombi/;		
    }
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
    if ($http_referer ~* /ombi/) {
            rewrite ^/dist/(.*) $scheme://$host/ombi/dist/$1 permanent;
    }

> The url rewrite is required after version 3.0.2517.
> This rewrites all requests to `/dist/*` to `/ombi/dist/*`

***


**Apache:**

        <Location /ombi>
        Allow from 0.0.0.0 
        ProxyPass "http://127.0.0.1:5000/ombi" connectiontimeout=5 timeout=30 keepalive=on 
        ProxyPassReverse "http://127.0.0.1:5000/ombi" 
        </Location>
        RewriteEngine on 
        RewriteRule ^/ombi$ https://mywebsite.com/ombi/ [R=301,L] 
        RewriteCond %{HTTP_REFERER} "https://mywebsite.com/ombi/" 
        RewriteCond %{REQUEST_URI} !^/ombi 
        RewriteRule ^(.*)$ /ombi$1 [R=301,L]


If you are using Ombi directly on a subdomain, you do NOT need to specify a base URL in the Ombi settings.

This config is enough in that case:
```
        <VirtualHost *:80>
                ServerName request.domain.io
                ProxyPass / http://127.0.0.1:5000/
                ProxyPassReverse / http://127.0.0.1:5000/
        </Virtualhost>
```

**IIS** (Note: IIS Reverse proxy is NOT working for V3, however, the example below DOES work for V2)

```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <system.webServer>
        <defaultDocument>
            <files>
                <remove value="index.html" />
            </files>
        </defaultDocument>
        <rewrite>
            <rules>
                <clear />
                <rule name="ReverseProxyInboundOMBI" stopProcessing="true">
                    <match url="(.*)" />
                    <action type="Rewrite" url="http://localhost:5000/OMBI/{R:1}" />
                    <serverVariables>
                        <set name="host" value="$host" />
                        <set name="HTTP_X_FORWARDED_HOST" value="$server_name" />
                        <set name="HTTP_X_REAL_IP" value="$remote_addr" />
                        <set name="HTTP_X_FORWARDED_FOR" value="$proxy_add_x_forwarded_for" />
                        <set name="HTTP_X_FORWARDED_PROTO" value="$scheme" />
                        <set name="HTTP_X_ORIGINAL_ACCEPT_ENCODING" value="{HTTP_ACCEPT_ENCODING}" />
                    </serverVariables>
                </rule>
            </rules>
            <outboundRules>
                <clear />
                <rule name="ReverseProxyOutboundOMBI" preCondition="ResponseIsHtml1">
                    <match filterByTags="A, Area, Base, Form, Frame, Head, IFrame, Img, Input, Link, Script" pattern="^http(s)?://localhost:5000/OMBI/(.*)" />
                     <!-- CHANGE DOMAIN BELOW -->
                    <action type="Rewrite" value="http{R:1}://yourdomain.com/OMBI/{R:2}" />
                </rule>
            </outboundRules>
        </rewrite>
        <security>
            <authentication>
            </authentication>
        </security>
        <urlCompression doStaticCompression="false" doDynamicCompression="false" />
    </system.webServer>
</configuration>
```

**Caddy:**

    rewrite {
        r ^/dist
        to /ombi/{uri}
    }
   
    proxy /ombi 127.0.0.1:5000 {
        transparent
    }