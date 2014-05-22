### Error Codes  
* **20100**: Connection to the Access Point succeeded, but connection to the Wi-Fi Connection servers couldn't be established. Either you forgot to set the DNS and are trying to connect to the now-defunct official servers, or the custom server is currently down for maintenance. May also be a result of not properly patching your game to remove the SSL checks.
* **51300-51399**: The Wii is unable to connect to the access point. Double-check the settings and try again.  
* **86420**: A direct connection was attempted with another player but the connection failed. Possible reasons could be firewall, ports or latency.  

### Port Forwarding
The following ports are required for the server to connect to the servers:  
**TCP**  
Allow traffic to all destinations on ports: 28910, 29900, 29901, 29920, 80, and 443.  
**UDP**  
Allow all traffic to all destinations. (Necessary for peer-to-peer connections and game play).  