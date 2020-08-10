## IntelliCenter Gateway wiki

This application can be used on any computer running Linux, macOS or Windows with [.NET Core Runtime](https://dotnet.microsoft.com/download/dotnet-core/current/runtime) installed.  As an alternative to compiling and installing the runtime you can also use a prebuilt Docker image for the Raspberry Pi.

### Docker on Raspberry Pi

If you don't already have Docker installed, follow the guide [Installing Docker and Docker Compose on Raspberry Pi](https://danielbkr.net/installing-docker-rpi/). Once that is complete you can simply run the following command.

`docker run -it -p 5000:80 -e "Configuration__TelnetHost=192.168.1.100" -e "Users__user=pa55word" mguinness/intellicentergateway:v1.0`

What this does is pull the intellicentergateway image from Docker Hub if not already downloaded and then run it.  The `-p 5000:80` parameter means that you can open a browser at http://localhost:5000/ to access.  `-e "Configuration__TelnetHost=192.168.1.100"` is the parameter used to set the IP address of your IntelliCenter on the network.  Finally, `-e "Users__user=pa55word"` is the username and password that you will use to login to the application and should be changed accordingly.

It is recommended that you follow the guide [How to Set Up a Static IP Address](https://www.pcmag.com/how-to/how-to-set-up-a-static-ip-address) to ensure that both your IntelliCenter and Raspberry Pi have reserved IP addresses that won't change on your private network.