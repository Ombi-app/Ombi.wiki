**Nginx:**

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
            rewrite ^/dist/([0-9\d*]).js /ombi/dist/$1.js last;
    }

The url rewrite is required after version 3.0.2517.
This basically rewrites the requests to `/dist/1.js` to `/ombi/dist/1.js` where the number `1` could be any number

If you're using nginx with a custom base url & the rewrite is not working you must do this with the rewrite.

Before:

     if ($http_referer ~* /ombi/) {
          rewrite ^/dist/([0-9\d*]).js /ombi/dist/$1.js last;
     }

After:

     if ($http_referer ~* /YOURBASEURL/) {
          rewrite ^/dist/([0-9\d*]).js /YOURBASEURL/dist/$1.js last;
     }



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