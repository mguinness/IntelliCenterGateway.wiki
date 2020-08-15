## NGINX Configuration File

The following is a NGINX configuration file (located at /config/nginx/site-confs/default) that will configure the reverse proxy for the gateway application over SSL.

```NGINX
server {
    listen 443 ssl http2 default_server;
    server_name _;
    ssl_certificate /config/keys/letsencrypt/fullchain.pem;
    ssl_certificate_key /config/keys/letsencrypt/privkey.pem;
    return 301 https://www.$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name *.<domain>.duckdns.org;
    ssl_certificate /config/keys/letsencrypt/fullchain.pem;
    ssl_certificate_key /config/keys/letsencrypt/privkey.pem;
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

Below is a brief description of what each server block does:

```NGINX
server {
    listen 443 ssl http2 default_server;
    server_name _;
    ssl_certificate /config/keys/letsencrypt/fullchain.pem;
    ssl_certificate_key /config/keys/letsencrypt/privkey.pem;
    return 301 https://www.$host$request_uri;
}
```

The above block listens on port 443 (https) and the default_server parameter on the [listen](http://nginx.org/en/docs/http/ngx_http_core_module.html#listen) directive makes this the default server for the specified address:port pair.  When no other server blocks match it returns a permanent redirect to the original url but www is prepended to the request.

```NGINX
server {
    listen 443 ssl http2;
    server_name *.<domain>.duckdns.org;
    ssl_certificate /config/keys/letsencrypt/fullchain.pem;
    ssl_certificate_key /config/keys/letsencrypt/privkey.pem;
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

The above block listens on port 443 (https) and matches any host that ends with your custom domain (replace <domain> with your subdomain from Duck DNS).  When the match occurs, the [proxy_pass](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass) directive proxies the request onto the gateway application using HTTP 1.1 and sets various HTTP headers.  One notable header is the [X-Forwarded-For](https://www.nginx.com/resources/wiki/start/topics/examples/forwarded/) header as it passes the IP address of the remote user onto the gateway website.