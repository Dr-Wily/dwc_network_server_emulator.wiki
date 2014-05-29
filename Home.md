Public test server available at **75.127.5.215**. This server is being actively developed, so it may go down or be restarted at times.  

公众测试服务器可用地址为： **75.127.5.215**。此服务器的一些功能正在开发中，因此可能有时候会关机或者重新启动。

Be sure to delete your WFC profile or save file before connecting to the server or else it will give you an error when you connect. For DS, an Action Replay DS(i), flashcard or emulator is required. For Wii, your console must be able to run homebrew.

请务必删除您的WFC配置文件或连接到服务器之前保存的文件，否则当您连接会显示一个错误。对于DS掌机来说，金手指DS（I），烧录卡或模拟器是必需的。对于Wii来说，您的主机必须能够运行自制软件。

### Troubleshooting （故障排除）
If you have any issues connecting to the server and get an error code, take a look at the [[Troubleshooting]] page to see what they mean.

如果您得到错误并无法连接到服务器上，同时你会得到一个错误代码，则需要看一下[[Troubleshooting]]页面，看看他们是什么意思。

### Nintendo DS/DSi/3DS/2DS Configuration  （任天堂DS系列和xDS的设置)
1. Make sure you are using the right Action Replay DS(i) code (see below) or you have patched your ROM with 确保你使用的正确的Action Replay DS(i)码（见下面）或者你已经对你的Rom已经用NoSSL打过补丁（见下面），在此情况下AR码是不工作的。
2. Go to Nintendo Wi-Fi Connection Setup. Do not use the System Settings but start up an online-enabled game.  
进入任天堂Wi-Fi连接设置。不使用系统设置而是开始一个能够在线的游戏。
3. Choose "Options".  
进入选项
4. Choose "Erase Nintendo WFC Configuration". (See picture 1.) This will allow you to make a new Friend Code on the new server for all games. This only has to be done once per console, not per game. 
选择"Erase Nintendo WFC Configuration"（清除任天堂WFC设置）。（见图一）。跟随操作制作一个新的FC码在新的服务器上为所有的游戏。这个操作是针对每台主机的而不是每个游戏有效。
5. Set up a new wireless access point connection.  
建立一个新的无线接入点连接。
6. Set "Auto-obtain DNS" to "No" and insert **75.127.5.215** into both Primary DNS and Secondary DNS. Leave "Auto-obtain IP" on "Yes". (See picture 2.)  
设置"Auto-obtain DNS"为”no”同时插入**75.127.5.215**作为主DSN（Primary DNS ）和从DNS（Secondary DNS）。留下"Auto-obtain IP" 自动获取IP为“Yes”见图2.
7. Save your settings and exit the menu.
保存设置并退出菜单。
![](http://i.imgur.com/DurhBxs.png)![](http://i.imgur.com/wQSKR0U.png)

### Action Replay DS(i)金手指工具
Action Replay DS(i) codes are the most reliable method to bypass server verification. These will also allow retail cards to connect to the new server. You will need an Action Replay DS(i), flashcard or emulator to use these. For now, you will also need the ROM of the game you want to use. Almost every game, if not all, should be compatible at this point.

Action Replay DS（i）码是最可靠的方法忽视服务器验证的方法。你可以使用正版卡连接到新的服务器。所以你需要AR DSi、闪存卡或者模拟器来使用个人服务器。现在你也可以找到你想要玩的游戏Rom，当然不是每个游戏都是兼容的。

1. Download Prof. 9's WfcReplay v0.5 (requires .NET 4.0): https://github.com/Prof9/wfcreplay/releases
下载 Prof. 9编写的 WfcReplay v0.5工具，需要。net 4.0：网址见上面。
1. Drag and drop the ROM file onto WfcReplay.exe.
拖拽Rom文件到到WfcReplay.exe之上。
1. Use the code from the text file that was created in the same folder as the ROM.
在同一个rom的文件夹建立文本文件的代码。

### NDS NoSSL ROM patcher  免SSl工具
**NOTE:** Some games (Mario Kart DS being one of them) do not work with this method yet. For those games you will need manual patches. Some can be found [here](http://save-nintendo-wifi.com/). You can also use Action Replay DS(i) codes (see above).

**注意:** 有些游戏（马里奥赛车DS其中一个）还不支持此方法。对这样的游戏需要手动操作补丁。详情见[here](http://save-nintendo-wifi.com/)。你也可以使用AR dsi码，见上面。

1. Download pleonex's SslPatcher v1.4: http://www.mediafire.com/download/s5ucc79m6xzrtis/SslPatcher_v1.4.zip  
下载:pleonex编写的SslPatcher v1.4：网址见上面
2. Drag and drop the ROM file onto SslPatcher.exe.  
拖拽Rom文件到SslPatcher.exe上面。
3. Use ROM file that now has [NOSSL] at the end of its filename.

现在就可以使用结尾带NOSSL字样的文件名的文件了。  

### Nintendo Wii Configuration (任天堂Wii设置）
**NOTE:** **NOTE:** You must have a homebrew-capable Wii to use the custom server. You must also delete any previous saves you have in a game. Ways around this might be possible in the future, so please make a full backup of your save data before deleting it if possible.

**注意:** **注意:**为了能够使用自备服务器你的Wii必须经过破解才行能运行自制程序。你也必须删除之前的游戏存档。将来可能不需要此步骤了，所以请你在删除之前尽可能做好备份存档。

1) Go to your Internet settings and choose the connection you're using.  
进入网络设置选择你使用的网络连接。

2) Set "Auto-obtain DNS" to "No".  
设置自动获取DNS（"Auto-obtain DNS"）为NO

3) Insert **75.127.5.215** into Primary DNS and Secondary DNS.  
插入**75.127.5.215**为主DNS和从DNS

4) Save Settings. A connection test will be performed and will fail. 
保存设置，连接测试会立刻执行并提示失败。

5) To enable the connection, install the [offline network enabler](http://save-nintendo-wifi.com/net_enabler.zip) homebrew app to your SD or USB drive and run it through the Homebrew Channel. Just extract it to the root folder on the SD or USB drive.  
为了开启网络连接，需要安装此工具[offline network enabler](http://save-nintendo-wifi.com/net_enabler.zip) 到你的sd卡或者usb设备并且通过Homebrew Channel 运行。只需要把解压的文件放到你的sd卡或者usb设备根目录上就行。

6) Install [brainslug](http://save-nintendo-wifi.com/brainslug.zip) to your SD card. Just extract it to the root folder of the SD card. (It doesn't seem to work from a USB drive.)  
安装到你的sd工具[brainslug](http://save-nintendo-wifi.com/brainslug.zip)到你的sd卡。只需要解压缩到你的sd卡上。（此工具在usb设备上似乎工作）

7) Start Brainslug in the Homebrew Channel and insert the game you want to play.  
通过homebrew channel 运行 Brainslug并插入运行游戏。

### Ocarina Code 金手指
If you are using a USB loader, instead of the Brainslug app you can use this Ocarina code instead (thanks to FIX94 on GBAtemp for making this code): [Ocarina Code](http://save-nintendo-wifi.com/wii-nossl-ocarina.txt) | [Source](http://save-nintendo-wifi.com/wii-nossl-ocarina.7z)

如果你使用USB loader，只需要替换Brainsug的程序使用金手指代码来。（感谢Fix94在Gbatemp上制作的代码）：[Ocarina Code](http://save-nintendo-wifi.com/wii-nossl-ocarina.txt)[Source](http://save-nintendo-wifi.com/wii-nossl-ocarina.7z)

If you have questions or can't get a game working, you can join us in [#altwfc on Rizon](https://qchat.rizon.net/?channels=altwfc)

如果你的游戏不能正常工作，你可以加入到IRC聊天室中。[#altwfc on Rizon](https://qchat.rizon.net/?channels=altwfc)