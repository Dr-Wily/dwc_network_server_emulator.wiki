**Other languages:** [[中文|Troubleshooting (中文)]], [[Русский|Troubleshooting (Русский)]] 
  
### Error Codes  
* **20100**: Connection to the Access Point succeeded, but connection to the Wi-Fi Connection servers couldn't be established. Either you forgot to set the DNS and are trying to connect to the now-defunct official servers, or the custom server is currently down for maintenance. May also be a result of not properly patching your game to remove the SSL checks.
* **20102**: ALTWFC access denied for banned user
* **23404**: Internal server error - To server admins: This usually means that Apache's virtual hosts aren't found on the server (or if nas_server.py is using port 80 when Apache is also using it)
* **23503**: Game server offline but reachable outside of game (i.e web server is up)
* **23913**: UserID/console creation denied for banned user.
* **51300-51399**: The Wii is unable to connect to the access point. Double-check the settings and try again.  
* **52100-52103**: Your DS can't contact the server. It could be a problem with your internet or the server could be temporarily offline.
* **52200-52203**: This error seems to appear when attempting to connect to the server multiple times without properly disconnecting first. Reboot your console and try again.
* **60000**: Error relating to your user profile. Most likely, you're trying to connect to the custom server using save data that still has your Friend Code from the official server stored in it. On the DS, you should be able to fix this by deleting your NWFC Configuration as described [[here|Home]], on the Wii you either have to delete your save file for the game you're trying to connect with or manually remove friend code information by editing your save file. This may improve in the future.
* **61020**: Profile Server unreachable. Probably not a problem on your end.
* **61070**: Profile Server unreachable
* **81010**: The server has been shut down or restarted for maintenance. This error can also mean you were kicked from the server
* **84020**: QR Server unreachable. Probably not a problem on your end.
* **86420**: A direct connection was attempted with another player but the connection failed. Possible reasons could be firewall, ports or latency.  
* **98020**: The gamestats server is not implemented. If you have well-documented packet captures from the official WFC, you should [file an issue](https://github.com/polaris-/dwc_network_server_emulator/issues) with them and perhaps a volunteer programmer can implement it. For the time being, the game is unsupported.

### Port Forwarding
The following ports are required for the server to connect to the servers or to make your own server reachable from the outside:  
**TCP**  
Allow traffic to all destinations on ports: 28910, 29900, 29901, 29920, 80, and 443. Additionally open ports 9001 for internal stats page and 9009 for admin page for viewing list of registered consoles/profiles and for banning users.  
**UDP**  
Allow all traffic to all destinations. (Necessary for peer-to-peer connections and game play).  