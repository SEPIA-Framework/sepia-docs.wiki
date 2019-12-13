# openHAB

## Setting up openHAB to work with SEPIA-Home installation
  
### Quick setup
* [Install](https://www.openhab.org/docs/installation/) openHAB smart home system
* Add the openHAB server URL and HUB-name to your SEPIA-Assist server config (`smarthome_hub_host=http://...`, `smarthome_hub_name=openhab`)
* Give your (or any) SEPIA user the `smarthomeguest` role to get access to the service
* Use the SEPIA Control-HUB to check your openHAB connection and optionally tweak devices

## Long story
This is still a bit more complicated than it should be, but if you've done it 2-3 times you'll notice it is not as hard as it looks ;-) A simplified setup is on the roadmap.  

### Installation
SEPIA can use a [openHAB](https://www.openhab.org/) server to control numerous smart home devices if the [SEPIA-Assist](https://github.com/SEPIA-Framework/sepia-assist-server) server and openHAB are in the same network (or you've decided to expose your openHAB server to the public).  
Please see the openHAB [documentation](https://www.openhab.org/docs/#getting-started) for instructions on how to set up your openHAB server (is open-source and works nicely on a Raspberry Pi ^_^).  

### Configuration and access rights
To communicate with openHAB the SEPIA-Framework uses the REST interface, so the first thing you need to do is to tell SEPIA where to find the server. To do this go to the 'Core Settings' page in the [SEPIA Control-HUB (admin tools)](https://github.com/SEPIA-Framework/sepia-admin-tools/tree/master/admin-web-tools) or open your SEPIA-Assist folder and look for the configuration file. In the official SEPIA-Home installation the path is: `~/SEPIA/sepia-assist-server/Xtensions/assist.custom.properties`. Look for the entrys: `smarthome_hub_host` and `smarthome_hub_name` and fill in the openHAB sever URL (including the port) and smart home HUB brand ("openhab" written in lower case), e.g.:  
```
smarthome_hub_host=http://192.168.0.10:8080
smarthome_hub_name=openhab
```  
Remember to restart the server afterwards.
  
The next thing you have to do is to **assign your SEPIA user the right role to access the smart home** service called: _smarthomeguest_. This can be done via the 'User Management' page in the SEPIA Control-HUB. Please see the ['Create and Edit Users'](https://github.com/SEPIA-Framework/sepia-docs/wiki/Create-and-Edit-Users) Wiki entry for more info.
  
### Tweaking devices
SEPIA will recognize some items automatically depending on their "category" field in openHAB (currently in v2.3.0 "light" and "heater" are supported). If you have multiple devices of the same category SEPIA can distinguish them via additional info like the location/room (support for device name is under construction). Depending on the way you manage your items in openHAB select one of the following ways to go forward:
  
#### Option A: If you create Items via Paper UI
To assign devices a location go to the 'Smart Home' page inside the Control-HUB and press 'Load Hub Info' to get your HUB system and server address previously stored in the configuration file or enter system and URL manually. After that press 'Get Devices' to see a list of all items SEPIA was able to load from the openHAB server. Modify the entries as required. Changes are stored automatically and written from the Control-HUB directly to the openHAB server. To check if it worked press the 'Get Devices' button again and you should see the same list including your changes.

#### Option B: If you create Items via .items File (credits to [MtotheKay](https://github.com/MtotheKay))
SEPIA uses the "tags" field of each openHAB item to store the assigned type (e.g. `sepia-type=light`) and room (e.g. `sepia-room=livingroom`), but it seems that items directly assigned to a channel do not accept these "tags" modification. So either create a second item for each device and write a rule to set the value or create a group to control them. Since you usually don't want to control each type of device (e.g. each lamp) individually it is good practice to create groups per room.  
If you don't know, go with the groups. For example: Create a lamp group for each room, assign it to the light items and add the tags for SEPIA in your .items file like this:
```
Group gLR_Light	"Dimmable Light Living Room [%s]"	<light>	["sepia-type=light", "sepia-room=livingroom"]
```
Possible values (SEPIA-Home v2.3.0 (bold) and upcoming in v2.4.0 (normal)):  
  
sepia-type
* **light**
* **heater**
* tv
* music_player
* fridge
* oven
* coffee_maker
* roller_shutter
* power_outlet
* sensor
* **device**
* other
* hidden

sepia-room
* **livingroom**
* diningroom
* **kitchen**
* **bedroom**
* **bath**
* **study**
* office
* childsroom
* **garage**
* basement
* garden
* **shack**
* hallway
* other
* unassigned

The SEPIA Control-HUB should show the correct values now if you press 'Get Devices'.  
  
### Testing
If everything worked out fine open your SEPIA client, log-in with your new _smarthomeguest_ user and tell SEPIA something like `Turn on the lights` ... hopefully you will see some action :-)  
  
To manually test your openHAB items configuration you can enter the URL `http://<openHAB Server Address>:8080/rest/items/<item name>` into your browser address field and check if the tags field lists `sepia-type` and/or `sepia-room`.