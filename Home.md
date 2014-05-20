Public test server available at **75.127.5.215**.  

Be sure to delete your WFC profile or save file before connecting to the server or else it will give you an error when you connect.  

### DS Configuration   
1) Go to Nintendo Wi-Fi Connection Setup  
2) If you haven't already, delete your WFC profile. This will allow you to make a new profile on the new server for all games. This only has to be done once per console, not per game  
3) Choose connection of choice  
4) Set "Auto-obtain DNS" to "No"  
5) Insert **75.127.5.215** into Primary DNS and Secondary DNS  
6) Save Settings

![](http://i.imgur.com/wQSKR0U.png)

### Patch NDS ROM  
**NOTE:** Some games (Mario Kart DS being one of them) do not work with this method yet. For those games you will need manual patches. Some can be found [here](http://save-nintendo-wifi.com/).

1) Download pleonex's SslPatcher v1.4: http://www.mediafire.com/download/s5ucc79m6xzrtis/SslPatcher_v1.4.zip  
2) Drag and drop ROM file onto SslPatcher.exe  
3) Use ROM file that now has [NOSSL] at the end of its filename  

  
  
  
### Wii Configuration  
**NOTE:** You must have a homebrew-capable Wii to use the custom server. You must also delete any previous saves you have in a game. Ways around this might be possible in the future.

1) Go to your Internet settings and choose the connection you're using.  
2) Set "Auto-obtain DNS" to "No"  
3) Insert **75.127.5.215** into Primary DNS and Secondary DNS  
4) Save Settings. It will say the connection failed  
5) To enable the connection, install the [offline network enabler](http://save-nintendo-wifi.com/net_enabler.zip) homebrew app to your SD or USB drive and run it through the Homebrew Channel. Just extract it to the top folder on the SD or USB drive  
6) Install [brainslug](http://save-nintendo-wifi.com/brainslug.zip) to your SD card. Just extract it to the top folder of the SD card. (It doesn't seem to work from a USB drive.)  
7) Start Brainslug in the Homebrew Channel and insert the game you want to play

If you are using a USB loader, instead of the Brainslug app you can use this Ocarina code instead (Thanks to FIX94 on GBAtemp for making this code) [Ocarina Code](http://save-nintendo-wifi.com/wii-nossl-ocarina.txt) | [Source](http://save-nintendo-wifi.com/wii-nossl-ocarina.7z)

If you have questions or can't get a game working, you can join us in [#altwfc on Rizon](https://qchat.rizon.net/?channels=altwfc)