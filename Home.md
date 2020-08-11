## IntelliCenter Gateway wiki

This application can be used on any computer running Linux, macOS or Windows with [.NET Core Runtime](https://dotnet.microsoft.com/download/dotnet-core/current/runtime) installed.  As an alternative to compiling and installing the runtime you can also use a prebuilt Docker image for the Raspberry Pi.

### Docker on Raspberry Pi

If you don't already have Docker installed, follow the guide [Installing Docker and Docker Compose on Raspberry Pi](https://danielbkr.net/installing-docker-rpi/). Once that is complete you can simply run the following command.

`docker run -it -p 5000:80 -e "Configuration__TelnetHost=192.168.1.100" -e "Users__user=pa55word" mguinness/intellicentergateway:v1.0`

What this does is pull the intellicentergateway image from Docker Hub if not already downloaded and then run it.  The `-p 5000:80` parameter means that you can open a browser at http://localhost:5000/ to access.  `-e "Configuration__TelnetHost=192.168.1.100"` is the parameter used to set the IP address of your IntelliCenter on the network.  Finally, `-e "Users__user=pa55word"` is the username and password that you will use to login to the application and should be changed accordingly.

It is recommended that you follow the guide [How to Set Up a Static IP Address](https://www.pcmag.com/how-to/how-to-set-up-a-static-ip-address) to ensure that both your IntelliCenter and Raspberry Pi have reserved IP addresses that won't change on your private network.

### Reverse proxy using SSL and DDNS

Using the above method you use the built-in web server for ASP.NET Core to run the Gateway application.  This is a good solution if you only wish to use the application on your own network, but if you wish to expose it on the internet then a more advanced configuration is required.

A couple of prerequisites are needed for this approach.  First you will need a [Dynamic DNS](https://en.wikipedia.org/wiki/Dynamic_DNS) (DDNS) service as most Internet Service Providers charge extra for a static IP address.  Fortunately there is an excellent service called [Duck DNS](https://www.duckdns.org/) which is free, but also accepts voluntary donations if you find it useful.  [Why do I need DuckDNS](https://www.duckdns.org/why.jsp) explains the gap it fills.  Simply sign in using one of the external authentication providers like Google.  Once you have signed in, you simply create a sub domain of your choosing (if it's not already taken) and enter your current IP address.  Since your IP address can change you need to update it on a regular basis and this is achieved by using a Docker image named [linuxserver/duckdns](https://hub.docker.com/r/linuxserver/duckdns/) which takes care of this for you (more on this later).

Once you have your own personal domain name you will then need to create an SSL certificate to encrypt communications between a device (like your cell phone) and the Gateway application (running on your Raspberry Pi).  Again there is another excellent service called [Let's Encrypt](https://letsencrypt.org/about/) that provides SSL certificates at no charge.  Instead of signing into their website to obtain a certificate you can use a Docker image named [linuxserver/letsencrypt](https://hub.docker.com/r/linuxserver/letsencrypt/) to automate this process for you and also setup the [NGINX](https://en.wikipedia.org/wiki/Nginx) reverse proxy that will use this certificate.  So how is all this put together?