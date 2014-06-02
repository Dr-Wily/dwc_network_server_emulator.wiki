**Other languages:**  [[中文|Home (中文)]]
  
Public test server available at **75.127.5.215**. This server is being actively developed, so it may go down or be restarted at times.  

Be sure to delete your WFC profile or save file before connecting to the server or else it will give you an error when you connect. For DS, an Action Replay DS(i), flashcard or emulator is required. For Wii/Wii U, your console must be able to run homebrew.

### Troubleshooting
If you have any issues connecting to the server and get an error code, take a look at the [[Troubleshooting]] page to see what they mean.

### Nintendo DS/DSi/3DS/2DS Configuration
1. Make sure you are using the right Action Replay DS(i) code (see below) or you have patched your ROM with the WfcPatcher (see below).  
2. Go to Nintendo Wi-Fi Connection Setup. Do not use the System Settings but start up an online-enabled game.  
3. Choose "Options".  
4. Choose "Erase Nintendo WFC Configuration". (See picture 1.) This will allow you to make a new Friend Code on the new server for all games. This only has to be done once per console, not per game. 
5. Set up a new wireless access point connection.  
6. Set "Auto-obtain DNS" to "No" and insert **75.127.5.215** into both Primary DNS and Secondary DNS. Leave "Auto-obtain IP" on "Yes". (See picture 2.)  
7. Save your settings and exit the menu.  
![](http://i.imgur.com/DurhBxs.png)![](http://i.imgur.com/wQSKR0U.png)

#### Action Replay DS(i)  
Action Replay DS(i) codes are the most reliable method to bypass server verification. These will also allow retail cards to connect to the new server. You will need an Action Replay DS(i), flashcard or emulator to use these. For now, you will also need the ROM of the game you want to use. Almost every game, if not all, should be compatible at this point.  

1. Download Prof. 9's WfcReplay v0.5 (requires .NET 4.0): https://github.com/Prof9/wfcreplay/releases  
2. Drag and drop the ROM file onto WfcReplay.exe.
3. Use the code from the text file that was created in the same folder as the ROM.

#### ROM patcher
If you can't or don't want to use Action Replay cheats, you can patch your game directly.

1. Download the most recent version of WfcPatcher: https://github.com/AdmiralCurtiss/WfcPatcher/releases
2. Drag and drop the ROM file(s) onto WfcPatcher.exe.  
3. Use ROM file that now has (AltWfc) at the end of its filename.

### Nintendo Wii/Wii U Configuration  
**NOTE:** You must have a homebrew-capable Wii/Wii U to use the custom server; i.e., the Homebrew Channel must be installed (note that this voids your warranty). You must also delete any previous saves you have in a game. Ways around this might be possible in the future, so please make a full backup of your save data before deleting it if possible.

1. Go to the Wii/Wii U Internet settings and choose the connection you're using.  
2. Set "Auto-obtain DNS" to "No".  
3. Insert **75.127.5.215** into Primary DNS and Secondary DNS.  
4. Save Settings. On the Wii, a connection test will be performed and will fail. On the Wii U, you can choose "End" to skip the connection test.  
5. If you are using a Wii, you need to force-enable the connection settings. Wii U users can skip this step. To enable the connection, install the [offline network enabler](http://save-nintendo-wifi.com/net_enabler.zip) homebrew app to your SD or USB drive and run it through the Homebrew Channel. Just extract it to the root folder on the SD or USB drive.  
6. Install [brainslug](http://save-nintendo-wifi.com/brainslug.zip) to your SD card. Just extract it to the root folder of the SD card. (It doesn't seem to work from a USB drive.)  
7. Start Brainslug in the Homebrew Channel and insert the game you want to play.  

#### Ocarina Code
If you are using a USB loader, instead of the Brainslug app you can use this Ocarina code instead (thanks to FIX94 on GBAtemp for making this code): [Ocarina Code](http://save-nintendo-wifi.com/wii-nossl-ocarina.txt) | [Source](http://save-nintendo-wifi.com/wii-nossl-ocarina.7z)  

If you have questions or can't get a game working, you can join us in [#altwfc on Rizon](https://qchat.rizon.net/?channels=altwfc)  