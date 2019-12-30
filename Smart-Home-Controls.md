SEPIA can use different smart home systems (often called HUBs in this document) to access and control smart home devices. Here you will find all the necessary info to connect SEPIA to one of these HUBs.

# Quick setup

The quick setup roughly looks like this: 
* Install your favorite smart home HUB software (e.g. openHAB or FHEM)
* Open the SEPIA Control-HUB and add the HUB server URL and name to your SEPIA-Assist server config (e.g.: `smarthome_hub_host=http://localhost:8080/test`, `smarthome_hub_name=test`)
* Give your (or any) SEPIA user the `smarthomeguest` role to control devices and optionally the `smarthomeadmin` role to get access to the smart home configuration via SEPIA Control-HUB
* Use the SEPIA Control-HUB to check your smart home HUB connection and tweak device settings as necessary
* Use your SEPIA client to control your smart home via voice :sunglasses: 

# Setting up access and users rights

## Access to a Smart Home HUB

To communicate with a smart home system (HUB) the SEPIA-Framework usually uses the REST interface of the HUB, so the first thing you need to do is to tell SEPIA where to find it. To do this go to the 'Core Settings' page in the [SEPIA Control-HUB (admin tools)](https://github.com/SEPIA-Framework/sepia-admin-tools/tree/master/admin-web-tools) and load the persistent Assist-Server settings by pressing the "get" button at the top (the same settings can be found in your installation folder, usually: `~/SEPIA/sepia-assist-server/Xtensions/assist.custom.properties`). Look for the entrys: `smarthome_hub_host` and `smarthome_hub_name` and fill in the sever URL (including the port) and smart home HUB brand ('openhab', 'fhem', 'test', ...), e.g.:  
```
smarthome_hub_host=http://192.168.0.10:8080
smarthome_hub_name=openhab
```  
If your smart home HUB is secured by a user-name and password via HTTP basic authentication or an access token delivered via the HTTP request header you can add this information via the fields `smarthome_hub_auth_type` (e.g. 'Basic' or 'Bearer') and `smarthome_hub_auth_data` (e.g. base64 encoded username:password or access token), e.g.:
```
smarthome_hub_auth_type=Basic
smarthome_hub_auth_data=bXl1c2VyOjEyMzQ1
```  
I this example the auth. data represents the base64 encoded username:password combination for 'myuser:12345'. There are online tools that can encode your data if you don't know how to generate the string.
  
Remember to restart the server afterwards to activate your changes!

## User rights

To keep access to your smart home system secure the SEPIA administrator has to **allow a user access by giving him specific user-roles**. This step is required no matter what smart home HUB you will use later.
The required roles are:
* **smarthomeguest** - to control smart home devices via the client (e.g. "Switch on the light in the bathroom")
* **smarthomeadmin** - to be able to load devices via the SEPIA Control-HUB and change device properties like 'type' (light, heater, ...) or 'room' (living-room, office, bath, ...).

This can be done via the 'User Management' page in the SEPIA Control-HUB. Please see the ['Create and Edit Users'](https://github.com/SEPIA-Framework/sepia-docs/wiki/Create-and-Edit-Users) Wiki entry for more info.

## Configuration of devices

The SEPIA admin and users with the _smarthomeadmin_ role can configure smart devices for the use with SEPIA on the SEPIA Control-HUB Smart Home page. If the previous steps were successful you will be able to load devices from your smart home HUB and they will be shown as "cards" on the page. The device-cards can be used to change things like the device-type (light, roller shutter, tv, etc.), room (living-room, bath, etc.), room number (1, 212, 300, ...) and more complex settings like the state-type or even custom set commands. The latter is especially useful if SEPIA cannot identify the correct device and state type automatically or set commands are unknown to the HUB interface. You can read a bit more about this further down in the openHAB example. Feel free to [post your questions in the issues section](https://github.com/SEPIA-Framework/sepia-docs/issues).

## Additional features of the SEPIA Client

From v0.20.0 on the SEPIA client (app) has a setting for the **'local device site'**. This setting can be used to assign a client device to a certain room in your smart home enabling SEPIA to understand commands like "Light" without saying "Light in the living-room". To use this feature check settings page 1 in your app and look for 'device site' below 'device ID'. If you choose 'home' as location and 'room' as type you can use the name field to select a specific room and the index if you have multiple rooms with the same name.  

Another feature that can be configured from the account page of the client settings is the **default temperature unit** (C for Celsius, F for Fahrenheit). If the device unit and user request do not fit SEPIA will try to automatically convert the units (e.g. "set temperature to 80 degrees Fahrenheit" will be converted to Celsius if required). Compared to the 'device site' this setting is part of the user account and will be applied to the client during log-in.

# Example HUB: openHAB

## Setting up openHAB to work with SEPIA-Home installation
  
### Installation
SEPIA can use the [openHAB](https://www.openhab.org/) server to control numerous smart home devices if the [SEPIA-Assist](https://github.com/SEPIA-Framework/sepia-assist-server) server and openHAB are in the same network (or you've decided to expose your openHAB server to the public).  
Please see the openHAB [installation guide](https://www.openhab.org/docs/installation/) and [documentation](https://www.openhab.org/docs/#getting-started) to learn how to set up and use your openHAB server (it is open-source and works nicely on a Raspberry Pi ^_^).  
  
### Tweaking devices
SEPIA will recognize some items automatically depending on their "category" field in openHAB (currently in v2.4.0 about 12 device types are supported, e.g. "light" and "heater"). If you have multiple devices of the same category SEPIA can distinguish them via additional info like the location/room (support for device name is under construction) or an index number. Depending on the way you manage your items in openHAB select one of the following ways to proceed:
  
#### Option A: If you create Items via Paper UI
To assign devices a location go to the 'Smart Home' page inside the SEPIA Control-HUB and press 'Load Hub Info' to get your HUB system and server address previously stored in your SEPIA server (see instructions above). After that press 'Get Devices' to see a list of all items SEPIA was able to load from the openHAB server. Modify the entries as required. Changes are stored automatically and written directly to the openHAB server. To check if an item is configured correctly and responses to the SEPIA interface you can use the 'toggle' button on the top right of each device-card.

#### Option B: If you create Items via .items File (credits to [MtotheKay](https://github.com/MtotheKay))
SEPIA uses the "tags" field of each openHAB item to store for example the assigned type (e.g. `sepia-type=light`) and room (e.g. `sepia-room=livingroom`), but it seems that items directly assigned to a channel do not accept these "tags" modification. So either create a second item for each device and write a rule to set the value or create a group to control them. Since you usually don't want to control each type of device (e.g. each lamp) individually it is good practice to create groups per room.  
If you don't know, go with the groups. For example: Create a lamp group for each room, assign it to the light items and add the tags for SEPIA in your .items file like this:
```
Group gLR_Light	"Dimmable Light Living Room [%s]"	<light>	["sepia-type=light", "sepia-room=livingroom"]
```
Tags and possible values (SEPIA-Home v2.3.0 (bold) and in v2.4.0 (normal)):  
  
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

sepia-room-index
* 1, 20, 303, ...

sepia-state-type
* number_plain
* number_percent
* number_temperature_c
* number_temperature_f
* text_binary (e.g. ON/OFF or OPEN/CLOSED)
* text_raw

sepia-set-cmds (expert setting)
* JSON as string, e.g.: {"enable":"on", "disable":"off", "number":"pct <val>"}"

The SEPIA Control-HUB should show the correct values now if you press 'Get Devices'.  
  
To manually test your openHAB items configuration you can enter the URL `http://<openHAB Server Address>:8080/rest/items/<item name>` into your browser address field and check if the tags field lists `sepia-type` or `sepia-room` etc..

# Example HUB: FHEM

Documentation will be added soon :-) In the meantime you can check out the [official FHEM Forum topic](https://forum.fhem.de/index.php?topic=102000.msg955249#msg955249) and post questions/comments there.
  
# Testing

If everything worked out fine open your SEPIA client, log-in with your new _smarthomeguest_ user and tell SEPIA something like `Turn on the lights` ... hopefully you will see some action :-)  