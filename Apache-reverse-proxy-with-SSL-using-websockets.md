Here is a working configuration template for using Apache reverse proxy with SSL over websockets.
Just replace the hostname with your own, and update the pointer to the SSL cert.
Testet on Linux debian 8.7 with Ombi.

<IfModule mod_ssl.c>
  <VirtualHost *:80>
      #enable connections and load websocket content
  
      RewriteEngine on`
      ReWriteCond %{SERVER_PORT} !^443$
      RewriteRule ^/websocket wss://%{HTTP_HOST}/websocket [NC,R,L]
      RewriteRule ^/sockjs/(.*)/websocket wss://%{HTTP_HOST}/sockjs//websocket [NC,R,L]
      RewriteRule ^/(.*) https://%{HTTP_HOST}/ [NC,R,L]
	  
<Proxy *>
      Order deny,allow
      Allow from all
</Proxy>
	  
  </VirtualHost>

  <VirtualHost _default_:443>
	  
      ServerName yourHostname
      ServerAlias *yourHostname
      ## SSL Engine Switch:
      # Enable/Disable SSL for this virtual host.
      SSLEngine on

      ## Proxy to port 3579
      #Replace xxx.xxx.xxx.xxx with your servers IP adress or hostname
      #Replace yourCertname with your servers SSL certificate name
      SSLProxyEngine On
      ProxyRequests Off # Disable forward proxying
      ProxyPass /websocket ws://xxx.xxx.xxx.xxx:3579/websocket 
      ProxyPassMatch ^/sockjs/(.*)/websocket ws://xxx.xxx.xxx.xxx:3579/sockjs//websocket
      ProxyPass / http://xxx.xxx.xxx.xxx:3579/
      ProxyPassReverse / http://xxx.xxx.xxx.xxx:3579/
      SSLCertificateFile /opt/SSL/Bundle/yourCertname.crt
      SSLCertificateKeyFile /opt/SSL/yourCertname.key
      SSLCertificateChainFile /opt/SSL/Bundle/yourCertname.ca-bundle

      BrowserMatch "MSIE [2-6]" \
      nokeepalive ssl-unclean-shutdown \
      downgrade-1.0 force-response-1.0
      #MSIE 7 and newer should be able to use keepalive
      BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown

  </VirtualHost>
  </IfModule>