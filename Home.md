## IntelliCenter Gateway wiki

This application can be used on any computer running Linux, macOS or Windows with [.NET Core Runtime](https://dotnet.microsoft.com/download/dotnet-core/current/runtime) installed.  As an alternative to compiling and installing the runtime you can also use a prebuilt Docker image for the Raspberry Pi.

### Docker on Raspberry Pi

If you don't already have Docker installed, follow the guide ~~[Installing Docker and Docker Compose on Raspberry Pi](https://danielbkr.net/installing-docker-rpi/)~~ ([archived](https://archive.is/SkD1B)). Once that is complete you can simply run the following command.

`docker run -it -p 5000:80 -e "Configuration__TelnetHost=192.168.1.100" -e "Users__user=pa55word" mguinness/intellicentergateway`

What this does is pull the intellicentergateway image from Docker Hub if not already downloaded and then run it.  The `-p 5000:80` parameter means that you can open a browser at http://localhost:5000/ to access.  `-e "Configuration__TelnetHost=192.168.1.100"` is the parameter used to set the IP address of your IntelliCenter on the network.  Finally, `-e "Users__user=pa55word"` is the username and password that you will use to login to the application and should be changed accordingly.

It is recommended that you follow the guide [How to Set Up a Static IP Address](https://www.pcmag.com/how-to/how-to-set-up-a-static-ip-address) to ensure that both your IntelliCenter and Raspberry Pi have reserved IP addresses that won't change on your private network.

### Reverse proxy using SSL and DDNS

Using the above method you use the built-in web server for ASP.NET Core to run the Gateway application.  This is a good solution if you only wish to use the application on your own network, but if you wish to expose it on the internet then a more advanced configuration is required.

A couple of prerequisites are needed for this approach.  First you will need a [Dynamic DNS](https://en.wikipedia.org/wiki/Dynamic_DNS) (DDNS) service as most Internet Service Providers charge extra for a static IP address.  Fortunately there is an excellent service called [Duck DNS](https://www.duckdns.org/) which is free, but also accepts voluntary donations if you find it useful.  [Why do I need DuckDNS](https://www.duckdns.org/why.jsp) explains the gap it fills.  Simply sign in using one of the external authentication providers like Google.  Once you have signed in, you simply create a sub domain of your choosing (if it's not already taken) and enter your current IP address.  Since your IP address can change you need to update it on a regular basis and this is achieved by using a Docker image named [linuxserver/duckdns](https://hub.docker.com/r/linuxserver/duckdns/) which takes care of this for you (more on this later).

Once you have your own personal domain name you will then need to create an SSL certificate to encrypt communications between a device (like your cell phone) and the Gateway application (running on your Raspberry Pi).  Again there is another excellent service called [Let's Encrypt](https://letsencrypt.org/about/) that provides SSL certificates at no charge.  Instead of signing into their website to obtain a certificate you can use a Docker image named [linuxserver/letsencrypt](https://hub.docker.com/r/linuxserver/letsencrypt/) to automate this process for you and also setup the [NGINX](https://en.wikipedia.org/wiki/Nginx) reverse proxy that will use this certificate.  So how is all this put together?

### Docker Compose

The answer to the question is Docker Compose which allows you to run several Docker images that work in concert with each other.  All you need is a configuration and the rest is taken care of for you.  Fortunately we've put this together for you, but there are some parameters that you need to fill in that's explained in the [Docker Compose](/mguinness/IntelliCenterGateway/wiki/Docker-Compose) section of this wiki.  Save your modifications into a file named `docker-compose.yml` and then you can run it using the `docker-compose up` command.  On the initial run it may take a little while to obtain a certificate from Let's Encrypt, but once complete the reverse proxy will start and be accessible by a browser.

To access the reverse proxy when you're away from home you need to setup your router to port forward HTTPS requests. [Understanding Port Forwarding](https://stevessmarthomeguide.com/understanding-port-forwarding/) explains the process where you allow port 443 to be accessible and forwarded to your Raspberry Pi.  After you have done this you can open a browser and enter the address https://\<domain>.duckdns.org/ where domain is the sub domain that you previously acquired through the Duck DNS website.  Upon loading you will likely be disappointed to see an example web page instead of the Gateway application.  The reason for this is that although the reverse proxy is running it hasn't been setup to proxy the Gateway website - that is until now.

### NGINX Configuration

For the reverse proxy to work, you need to tell it how to proxy websites.  As you've probably already guessed, you need to use another configuration file to define these rules.  Since you have already started Docker Compose you can press `CTRL + C` to stop it.  There should now be a configuration file called `default` in the directory `/opt/appdata/letsencrypt/config/nginx/site-confs` on your Raspberry Pi.  You can basically overwrite it's contents with the configuration shown in the [NGINX Reverse Proxy](/mguinness/IntelliCenterGateway/wiki/NGINX-Reverse-Proxy) section of this wiki.  Once complete, use the `docker-compose up` command again to restart the reverse proxy.  When you enter the same address you used last time in your browser, you should now see the Gateway website.

### Conclusion

We've shown you how you can access the Gateway website using Docker with insecure HTTP on your private network, and also by using Docker Compose with secure HTTPS on the internet. We've also shown how you can use DDNS to create your own private subdomain so you don't need to enter the assigned IP address from your Internet Service Provider (ISP).  We hope that you've learnt some new things along the way and can now use the Gateway website securely when you're away from home.