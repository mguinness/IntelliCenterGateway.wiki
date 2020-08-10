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

