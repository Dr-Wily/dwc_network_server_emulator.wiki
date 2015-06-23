### Error Codes  
* **20100**: La connexion au point d’accès fonctionne, mais la connexion au serveur WFC ne peut pas être effectuée. Soit vos DNS ne sont pas bien configurés sur la Wi, soit la Wii tente de se connecter aux anciens serveurs de Nintendo (lorsque vous changez les DNS sur la Wii, il faut la redémarrer. Sinon elle reste sur les anciens DNS, même si vous en avez réglé de nouveaux). Enfin, bien vérifier que le cryptage SSL est désactivé via Brainslug (avec un jeu original, ou la patch "_NoSSL_" d'USB Loader GX.

* **20102**: Accès refusé.

* **20103**: Création d'UserID/console refusé.

* **23404**: Erreur interne au serveur - pour les admin du serveur : cela signifie généralement que les _virtual hosts_ d'Apache n'ont pas été trouvés sur le serveur. (ou que le script _nas_server.py_ utilise le port 80 alors qu'Apache l'utilise également)

* **23503**: Le serveur de création de jeu est offline mais le serveur de connexion joignable (le _web server_ reste actif)

* **51300-51399**: La Wii n'arrive pas à se connecter au point d’accès. Vérifiez les parametre réseau du point d’accès ET de la Wii.  

* **52200-52203**: Cette erreur survient lorsque vous avez tenté de vous connecté plusieur fois au serveur sans vous déconnecté correctement. Redémarrez la console et réessayez.

* **60000**: Erreur en rapport avec votre profile (sauvegarde). Le plupart du temps c'est parce que vous tentez de vous connecté avec un profile comportant des codes amis provenant des serveurs de Nintendo et non pas de serveur alternatifs. Pour remédier à cela, il faut effacer votre sauvegarde ou effacer les codes amis provenant des serveurs de Nintendo.

* **61020**: Les profiles sont absents ou corrompus sur le serveur. Probablement pas un problème qui peu être résolut facilement.

* **61070**: Les profiles n’existent pas sur le serveur

* **81010**: Le serveur a été étient pour maintenance. Ce code peu également vouloir dire que vous avez été banni.

* **84020**: QR Serveur injoignable. Probablement pas un problème qui peut être résolut facilement.

* **86420**: Un autre joueur tente de rejoindre une partie créé localement (par une autre Wii). Les raison sont diverses, une latence réseau trop importante, un soucis de pare-feu, des interférence sur le réseau wifi, le serveur surchargé...  

* **98020**: Le serveur _gamestats_ n'est pas implémenté. Ce serveur s'occupe des scores et autres statistiques lié a un profil de joueur. Si vous êtes en mesure d'eefectuer une capture paquets et/ou que vous avez déjà des captures provenant des serveurs WFC officiels de Nintendo, vous pouvez [les déposer içi](https://github.com/polaris-/dwc_network_server_emulator/issues) pour qu'un jour l'âme charitable d'un développeur se penche dessus. Mais pour l'instant ce serveur n'est pas encore disponible.

### Redirection de port
Le serveur et la Box de votre FAI (dans le cas d'une configuration online) a besoin de communiquer au travers des ports suivants pour que tout fonctionne correctement :  
**en TCP**  
Accepté le trafique entrant et sortant sur les port suivants : 28910, 29900, 29901, 29920, 80, et 443. 

Si vous le voulez vous pouvez également ouvrir les port 9001 pour la page Web des statistique -http://ip_de_votre_serveur:9001) et 9009 pour la page des utilisateurs / consoles connectés et éventuellement les bannir.  
**en UDP**  

C'est très simple, il faut accepter le trafique entrant et sortant pour tout. Ceci est nécessaire pour que les Wii puissent se connecter entre elle. Une fois la connexion effectuée elles agissent en P2P.