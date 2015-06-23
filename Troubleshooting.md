### Error Codes  
* **20100**: La connexion au point d’accès fonctionne, mais la connexion au serveur WFC ne peut pas être effectuée. Soit vos DNS ne sont pas bien configurés sur la Wi, soit la Wii tente de se connecter aux anciens serveurs de Nintendo (lorsque vous changez les DNS sur la Wii, il faut la redémarrer. Sinon elle reste sur les anciens DNS, même si vous en avez réglé de nouveaux). Enfin, bien vérifié que le scryptage SSL est désactivé via Brainslug (avec un jeu orriginal, ou la patch "_NoSSL_" d'USB Loader GX.
* **20102**: Accès refusé.
* **20103**: Création d'UserID/console refusé.
* **23404**: Erreur interne au serveur - pour les admin du serveur : cela signifie généralement que les _virtual hosts_ d'Apache n'ont pas été trouvés sur le serveur. (ou que le script _nas_server.py_ utilise le port 80 alors qu'Apache l'utilise également)
* **23503**: Le serveur de création de jeu est offline mais le serveur de connexion joignable (le _web server_ reste actif)
* **51300-51399**: La Wii n'arrive pas à se connecter au point d’accès. Vérifiez les parametre réseau du point d’accès ET de la Wii.  
* **52200-52203**: Cette erreur survient lorsque vous avez tenté de vous connecté plusieur fois au serveur sans vous déconnecté correctement. Redémarrez la console et réessayez.
* **60000**: Erreur en rapport avec votre profile (sauvegarde). Le plupart du temps c'est parce que vous tentez de vous connecté avec un profile comportant des codes amis provenant des serveurs de Nintendo et non pas de serveur alternatifs. Pour remédier à cela, il faut effacer votre sauvegarde ou effacer les codes amis provenant des serveurs de Nintendo.
* **61020**: Les profiles sont absents ou corrompus sur le serveur. Probablement pas un problème qui peu être résolut facilement.
* **61070**: Les profiles n’existent pas sur le serveur
* **81010**: Le sereur a été étient pour maintenance. Ce code peu également vouloir dire que vous avez été banni.
* **84020**: QR Server injoignable. Probablement pas un problème qui peu être résolut facilement.
* **86420**: A direct connection was attempted with another player but the connection failed. Possible reasons could be firewall, ports or latency.  
* **98020**: The gamestats server is not implemented. If you have well-documented packet captures from the official WFC, you should [file an issue](https://github.com/polaris-/dwc_network_server_emulator/issues) with them and perhaps a volunteer programmer can implement it. For the time being, the game is unsupported.

### Port Forwarding
The following ports are required for the server to connect to the servers or to make your own server reachable from the outside:  
**TCP**  
Allow traffic to all destinations on ports: 28910, 29900, 29901, 29920, 80, and 443. Additionally open ports 9001 for internal stats page and 9009 for admin page for viewing list of registered consoles/profiles and for banning users.  
**UDP**  
Allow all traffic to all destinations. (Necessary for peer-to-peer connections and game play).  