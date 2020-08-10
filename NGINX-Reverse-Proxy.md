## NGINX Configuration File

The following is a NGINX configuration file (located at /config/nginx/site-confs/default) that will configure the reverse proxy for the gateway application over SSL.

```NGINX
server {
    listen 443 ssl http2 default_server;
    server_name _;
    include /config/nginx/ssl.conf;
    return 301 https://www.$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name *.<domain>.duckdns.org;
    include /config/nginx/ssl.conf;
    location / {
        proxy_pass http://gateway;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $http_connection;
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The following placeholders need to be substituted in the file before running.

| Placeholder | Description |
|---|---|
| \<domain> | Subdomain in Duck DNS |
