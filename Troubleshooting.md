### Error Codes  错误代码
* **20100**: Connection to the Access Point succeeded, but connection to the Wi-Fi Connection servers couldn't be established. Either you forgot to set the DNS and are trying to connect to the now-defunct official servers, or the custom server is currently down for maintenance. May also be a result of not properly patching your game to remove the SSL checks.

连接到无线路由器上成功了，但是连接到服务器无法建立连接。你可能忘记了设置DNS或者还在连接当前的官方的服务器，或者当前的备份服务器正在维护关闭了。或者你可能没有正确移除掉SSL检测功能。

* **51300-51399**: The Wii is unable to connect to the access point. Double-check the settings and try again.  

Wii无法连接到路由器。再次检查设置并再次尝试连接。

* **52200-52203**: This error seems to appear when attempting to connect to the server multiple times without properly disconnecting first. Reboot your console and try again.

这个错误是你多次连接了服务器没有正确断开造成的。重新启动你的主机再次尝试一下。

* **60000**: Error relating to your user profile. Most likely, you're trying to connect to the custom server using save data that still has your Friend Code from the official server stored in it. On the DS, you should be able to fix this by deleting your NWFC Configuration as described [[here|Home]], on the Wii you either have to delete your save file for the game you're trying to connect with or manually remove friend code information by editing your save file. This may improve in the future.

这个错误和你的配置文件相关。最可能是你连接到备份服务器仍然使用官方的服务器存储的FC码在你的主机中造成的。如果是DS，你可以删除NWFC [[here|Home]]设置文件来修复此问题。Wii删除此游戏的存档或者你通过编辑存档信息来手动删除FC码。这个将来会改进。

* **61020**: Profile Server unreachable. Probably not a problem on your end.

配置服务器无法到达。需要不是你的问题。

* **84020**: QR Server unreachable. Probably not a problem on your end.

QR服务器无法达到。也不不是你的问题。

* **86420**: A direct connection was attempted with another player but the connection failed. Possible reasons could be firewall, ports or latency.  

直接俩接到另外的玩家失败。可能因为防火墙、端口或者延迟造成的。

### Port Forwarding 端口映射
The following ports are required for the server to connect to the servers:  

下面是需要连接到服务器的端口

**TCP**  
Allow traffic to all destinations on ports: 28910, 29900, 29901, 29920, 80, and 443.  

允许跟踪到目的端口是：28910, 29900, 29901, 29920, 80, 和 443

**UDP**  
Allow all traffic to all destinations. (Necessary for peer-to-peer connections and game play).  

允许所有到目的端口。（主要是针对点对点的游戏玩家）