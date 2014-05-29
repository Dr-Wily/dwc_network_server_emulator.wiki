公众测试服务器可用地址为： **75.127.5.215**。此服务器的一些功能正在开发中，因此可能有时候会关机或者重新启动。

请务必删除您的WFC配置文件或连接到服务器之前保存的文件，否则当您连接会显示一个错误。对于DS掌机来说，金手指DS（I），烧录卡或模拟器是必需的。对于Wii来说，您的主机必须能够运行自制软件。

### 故障排除
如果您得到错误并无法连接到服务器上，同时你会得到一个错误代码，则需要看一下[[Troubleshooting (中文)]]页面，看看他们是什么意思。

### 任天堂DS系列和xDS的设置  
1. 确保你使用的正确的Action Replay DS(i)码（见下面）或者你已经对你的Rom已经用NoSSL打过补丁（见下面），在此情况下AR码是不工作的。  
2. 进入任天堂Wi-Fi连接设置。不使用系统设置而是开始一个能够在线的游戏。  
3. 进入选项  
4. 选择"Erase Nintendo WFC Configuration"（清除任天堂WFC设置）。（见图一）。跟随操作制作一个新的FC码在新的服务器上为所有的游戏。这个操作是针对每台主机的而不是每个游戏有效。  
5. 建立一个新的无线接入点连接。  
6. 设置"Auto-obtain DNS"为”no”同时插入**75.127.5.215**作为主DSN（Primary DNS ）和从DNS（Secondary DNS）。留下"Auto-obtain IP" 自动获取IP为“Yes”见图2.  
7. 保存设置并退出菜单。  
![](http://i.imgur.com/DurhBxs.png)![](http://i.imgur.com/wQSKR0U.png)  

### Action Replay DS(i)金手指工具  
Action Replay DS（i）码是最可靠的方法忽视服务器验证的方法。你可以使用正版卡连接到新的服务器。所以你需要AR DSi、闪存卡或者模拟器来使用个人服务器。现在你也可以找到你想要玩的游戏Rom，当然不是每个游戏都是兼容的。  
1. https://github.com/Prof9/wfcreplay/releases  
下载 Prof. 9编写的 WfcReplay v0.5工具，需要。net 4.0：网址见上面。    
2. 拖拽Rom文件到到WfcReplay.exe之上。  
3. 在同一个rom的文件夹建立文本文件的代码。  

### 免SSl工具  
**注意:** 有些游戏（马里奥赛车DS其中一个）还不支持此方法。对这样的游戏需要手动操作补丁。详情见[here](http://save-nintendo-wifi.com/)。你也可以使用AR dsi码，见上面。  
  
1. http://www.mediafire.com/download/s5ucc79m6xzrtis/SslPatcher_v1.4.zip  
下载:pleonex编写的SslPatcher v1.4：网址见上面  
2. 拖拽Rom文件到SslPatcher.exe上面。  
3. 现在就可以使用结尾带NOSSL字样的文件名的文件了。  
  
### N任天堂Wii设置
**注意:** **注意:**为了能够使用自备服务器你的Wii必须经过破解才行能运行自制程序。你也必须删除之前的游戏存档。将来可能不需要此步骤了，所以请你在删除之前尽可能做好备份存档。  

1. 进入网络设置选择你使用的网络连接。  
2. 设置自动获取DNS（"Auto-obtain DNS"）为NO  
3. 插入**75.127.5.215**为主DNS和从DNS  
4. 保存设置，连接测试会立刻执行并提示失败。  
5. 为了开启网络连接，需要安装此工具[offline network enabler](http://save-nintendo-wifi.com/net_enabler.zip) 到你的sd卡或者usb设备并且通过Homebrew Channel 运行。只需要把解压的文件放到你的sd卡或者usb设备根目录上就行。  
6. 安装到你的sd工具[brainslug](http://save-nintendo-wifi.com/brainslug.zip)到你的sd卡。只需要解压缩到你的sd卡上。（此工具在usb设备上似乎工作）  
7. 通过homebrew channel 运行 Brainslug并插入运行游戏。

### Ocarina Code 金手指
如果你使用USB loader，只需要替换Brainsug的程序使用金手指代码来。（感谢Fix94在Gbatemp上制作的代码）：[Ocarina Code](http://save-nintendo-wifi.com/wii-nossl-ocarina.txt)[Source](http://save-nintendo-wifi.com/wii-nossl-ocarina.7z)  

如果你的游戏不能正常工作，你可以加入到IRC聊天室中。[#altwfc on Rizon](https://qchat.rizon.net/?channels=altwfc)