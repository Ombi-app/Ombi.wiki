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
        RewriteRule ^(.*)$ /ombi [R=301,L]