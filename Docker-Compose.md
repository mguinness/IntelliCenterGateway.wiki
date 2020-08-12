## YAML Configuration File

The following is a Docker Compose configuration file (docker-compose.yml) that will run the Gateway application behind a [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) using SSL.

```yaml
version: "3.8"
services:
  gateway:
    image: mguinness/intellicentergateway:v1.0
    container_name: gateway
    restart: unless-stopped 
    environment:
      Configuration__TelnetHost: <ipaddr>
      Users__user: <password>
      ASPNETCORE_FORWARDEDHEADERS_ENABLED: "true"
    ports:
      - 5000:80
  duckdns:
    image: linuxserver/duckdns
    container_name: duckdns
    restart: unless-stopped 
    environment:
      - SUBDOMAINS=<domain>
      - TOKEN=<token>
  letsencrypt:
    image: linuxserver/letsencrypt
    container_name: letsencrypt
    restart: unless-stopped
    environment:
      - URL=<domain>.duckdns.org
      - SUBDOMAINS=wildcard
      - VALIDATION=duckdns
      - DUCKDNSTOKEN=<token>
      - EMAIL=<email>
      - STAGING=false
    ports:
      - 443:443
    cap_add:
      - NET_ADMIN
    volumes:
      - /opt/appdata/letsencrypt/config:/config
    depends_on:
      - gateway
```

The following placeholders need to be substituted in the file before running.

| Placeholder | Description |
|---|---|
| \<ipaddr> | IP address of the IntelliCenter |
| \<password> | Password used to login to Gateway application |
| \<token> | Duck DNS token |
| \<email> | Email used for Let's Encrypt |
| \<domain> | Subdomain in Duck DNS |

Then run using `docker-compose up` to start the services contained in the file.

Below is a brief description of what each service section does:

```yaml
gateway:
  image: mguinness/intellicentergateway:v1.0
  container_name: gateway
  restart: unless-stopped 
  environment:
    Configuration__TelnetHost: <ipaddr>
    Users__user: <password>
    ASPNETCORE_FORWARDEDHEADERS_ENABLED: "true"
  ports:
    - 5000:80
```

The above section creates the gateway application container from the Docker image.  The [restart policy](https://docs.docker.com/config/containers/start-containers-automatically/#use-a-restart-policy) is set and several environment variables are passed (described below).  The `ports` setting maps the exposed TCP port 80 from the container to TCP port 5000 on the host system.

| Variable | Meaning |
|---|---|
| Configuration__TelnetHost | Replace \<ipaddr> with the IP address of your IntelliCenter |
| Users__user | Replace \<password> with a password of your choosing to allow access to the Gateway application |
| ASPNETCORE_FORWARDEDHEADERS_ENABLED | When set to true the forwarded headers middleware is enabled in ASP.NET Core |

```yaml
duckdns:
  image: linuxserver/duckdns
  container_name: duckdns
  restart: unless-stopped 
  environment:
    - SUBDOMAINS=<domain>
    - TOKEN=<token>
```

The above section creates the Duck DNS updater container from the Docker image.  The [restart policy](https://docs.docker.com/config/containers/start-containers-automatically/#use-a-restart-policy) is set and several environment variables are passed (described below).

| Variable | Meaning |
|---|---|
| SUBDOMAINS | Replace \<domain> with your subdomain from Duck DNS |
| TOKEN | Replace \<token> with the secret token provided to you on the Duck DNS website |

```yaml
letsencrypt:
  image: linuxserver/letsencrypt
  container_name: letsencrypt
  restart: unless-stopped
  environment:
    - URL=<domain>.duckdns.org
    - SUBDOMAINS=wildcard
    - VALIDATION=duckdns
    - DUCKDNSTOKEN=<token>
    - EMAIL=<email>
    - STAGING=false
  ports:
    - 443:443
  cap_add:
    - NET_ADMIN
  volumes:
    - /opt/appdata/letsencrypt/config:/config
  depends_on:
    - gateway
```

The above section creates the Let's Encrypt integrated w/ NGINX container from the Docker image.  The [restart policy](https://docs.docker.com/config/containers/start-containers-automatically/#use-a-restart-policy) is set and several environment variables are passed (described below).  The `ports` setting maps the exposed TCP port 443 from the container to TCP port 443 on the host system.

| Variable | Meaning |
|---|---|
| URL | Replace \<domain> with your subdomain from Duck DNS |
| SUBDOMAINS | Set to wildcard to produce a [wildcard certificate](https://en.wikipedia.org/wiki/Wildcard_certificate) |
| VALIDATION | Set to duckdns to validate the domain by using a [DNS challenge](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge) to Duck DNS |
| DUCKDNSTOKEN | Replace \<token> with the secret token provided to you on the Duck DNS website |
| EMAIL | Replace \<email> with your email address to receive an [expiration email](https://letsencrypt.org/docs/expiration-emails/#when-you-get-an-expiration-email) |
| STAGING | When set to true the [staging environment](https://letsencrypt.org/docs/staging-environment/) is used instead of the production environment |

The `cap-add` setting grants the container the capability to perform various network-related operations needed by NGINX.  The `volumes` setting mounts a host path into /config/ in the container, in this case /opt/appdata/letsencrypt/config.  This is where various files are stored including the Let's Encrypt certificate files and configuration files for NGINX.  Finally the `depends_on` setting makes this container dependent upon the gateway container starting.