![Ingame Map Download](http://dordnung.de/sourcemod/mapdl/stats/)  



***

#### Bored of going always out of game to add a new map to your server?  
#### With this plugin you can download maps directly ingame from the huge database of gamebanana.  

#### **Supported Games and Pictures:** 
* [**Counter-Strike:Source**](wiki/CSS-Pictures)  
* [**Counter-Strike:Global Offensive**](wiki/CSGO-Pictures)  
* [**Team Fortress 2**](wiki/TF2-Pictures)  
* [**Day of Defeat:Source**](wiki/DODS-Pictures)  
* [**Half-Life 2:Deathmatch**](wiki/HL2DM-Pictures)  
    
####  [**Pictures of new version**](wiki/NEW-Pictures)  
    

## Features
***
* Accessibility to all maps of the huge database of gamebanana.  
* Automatic downloading and updating of the database.  
    * Will be updated every 12 hours and downloaded at server start.  
* Automatic plugin updater.  
* Information about a map: Views, Downloads, Votes, Rating, Creation Date, last Modification Date.   
* Sort maps by information   
* Show the best downloaded, voted, ... maps.
* Pictures and information about a map in MOTD window.  
* Upload to your fastdownload server.  
* Queue with up to 20 downloads.  
* Custom URL's with maps.  
* Download a map directly from an URL.   
* Ingame FTP Login  
* Black and Whitelist for categories and maps.  
* Mapsearch with a specific searchmask.  
* Intern downloadlist for custom map files.  

## Installation
***
  
1. You need the [**System2 Extension**](https://forums.alliedmods.net/showthread.php?t=146019)
    * Be sure to give `sourcemod/data/system2/linux/i386/7z` (32-Bit linux server) or `sourcemod/data/system2/linux/amd64/7z` (64-Bit linux server)
or `sourcemod/data/system2/win/7z.exe` execution rights (Linux: 744), so file compression will work

1. *(Optional)* Download GoD-Tony's [**Automatic Plugin Updater**](http://forums.alliedmods.net/showthread.php?t=169095) if you want to update Map Download automatically.  

1. *(Optional)* If you want your own maplist, download the [**Maplister Binarys**](https://forums.alliedmods.net/attachment.php?attachmentid=138453) and create a maplist.
    * You also can run the programm with the game number as parameter, to start collecting instantly.   
    * When finished, copy the created `gamebanana.sq3` to the `sourcemod/data/sqlite/` folder  
    * If you enabled `mapdownload_update_database`, you don't have to care about creating the database by yourself.

1. Download the [**Ingame Map Download**](https://forums.alliedmods.net/attachment.php?attachmentid=119497&d=1368048134) plugin.

1. Open the file `cfg/sourcemod/plugin.mapdownload.cfg` and configurate your settings.

1. If you like to use a black or whitelist, open `sourcemod/configs/mapdownload_lists.cfg` and configurate the lists.
    * How to set up the lists you can take out of the file.

1. Now upload everything to your server.

1. Restart your server, change the map or load mapdownload via console.  

## Issues
***

* **Couldn't find a valid Map file**
    1. Forgot to give `7z` or `7z.exe` execute rights.
    1. The downloaded file is corrupt or invalid (retry).
    1. The mapper forgot to upload a .bsp file (really? :D).
    1. The archive is compressed more than once.
    1. Take a look at the `sourcemod/data/mapdownload/temp` folder and search for the error.  
  
* **Database disk image is malformed**
    1. This error can appear after server start when the database got updated.
    1. Just restart your server again and it should work again. 
        * Or update the number of reconnects in your config

* **After downloading the file, it will not be extracted**
    1. This error can appear because 7z isn't uploaded as a binary file.
    1. Change the FTP transfer type from automatic to binary.