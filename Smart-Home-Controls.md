# openHAB

## Setting up openHAB to work with SEPIA-Home installation
  
### Quick setup
* [Install](https://www.openhab.org/docs/installation/) openHAB smart home system
* Add openHAB access URL to your SEPIA-Assist server config
* Give your (or any) SEPIA user the `smarthomeguest` role to get access to the service
* Use the SEPIA admin web-tools to check your openHAB connection and optionally tweak devices

### Long story
This is still a bit more complicated than it should be, but if you've done it 2-3 times you'll notice it is not as hard as it looks ;-) A simplified setup is on the roadmap.  

SEPIA can use a [openHAB](https://www.openhab.org/) server to control numerous smart home devices if the [SEPIA-Assist](https://github.com/SEPIA-Framework/sepia-assist-server) server and openHAB are in the same network (or you've decided to expose your openHAB server to the public).  
Please see the openHAB [documentation](https://www.openhab.org/docs/#getting-started) for instructions on how to set up your openHAB server (is open-source and works nicely on a Raspberry Pi ^_^).  
  
To communicate with openHAB the SEPIA-Framework uses the REST interface, so the first thing you need to do is to tell SEPIA where to find the server. To do this go to your SEPIA-Assist folder and look for the configuration file. In the official SEPIA-Home installation this is: `~/SEPIA/sepia-assist-server/Xtensions/assist.custom.properties`. Look for an entry called `openhab_host` and enter your openHAB server, e.g.:  
`openhab_host=http://192.168.0.10:8080`  
  
The next thing you have to do is to assign your SEPIA user the right role to access the smart home service called: _smarthomeguest_. This can be done via the [admin web-tools](https://github.com/SEPIA-Framework/sepia-admin-tools) for example. Please see the ['Create and Edit Users'](https://github.com/SEPIA-Framework/sepia-docs/wiki/Create-and-Edit-Users) Wiki entry for more info.
  
If you want to assign your smart devices some extra info like the location (room) go to the 'Smart Home' page inside the admin web-tools and enter the address of your openHAB server in the 'Server' field. Press 'get devices' and modify the entries as required.  
  
If everything worked out fine open your SEPIA client, log-in with your new _smarthomeguest_ user and tell SEPIA something like `Turn on the lights` ... hopefully you will see some action :-)